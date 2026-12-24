# Configuration reference

## Attributes and runtime enforcement

`DagInstanceManager::createDagInstance()` reflects on the DAG class with `$reflectionClass->getAttributes()` and maps three attributes onto a newly created `DagInstance`. Existing `DagInstance` rows are returned unchanged; attributes are not re-read on later calls.

| Attribute | Target | Constructor defaults | `DagInstance` fields |
|---|---|---|---|
| `#[Scheduled]` | `TARGET_CLASS` | `for: string = ""`, `catchup: bool = false` | `scheduledFor`, `scheduledCatchup` |
| `#[Retry]` | `TARGET_CLASS` | `onFail: bool = false`, `times: int = 0`, `preRetryCallback = null` | `retryOnFail`, `retryTimes`, `retryPreRetryCallback` |
| `#[RunTime]` | `TARGET_METHOD` | `debug: bool = false`, `maxTimeOut: int = -1` | `runtimeDebug`, `runtimeMaxTimeout` |

Example from `tests/Dags/`:

```php
#[Scheduled(for: '@daily', catchup: true)]
class ScheduledEtl extends Etl {}

#[Retry(onFail: true, times: 3)]
class RetryEtl extends Etl {}
```

`tests/Functional/DagInstanceProviderTest.php` verifies that `ScheduledEtl` produces `scheduledFor = '@daily'`, `scheduledCatchup = true`, `RetryEtl` produces `retryTimes = 3`, `retryOnFail = true`, and plain `Etl` keeps the defaults.

**Important limitations (as implemented in `src/`):**

- These attributes are metadata persisted on `DagInstance` only. No code in `src/` schedules runs, evaluates the cron expression (`dragonmantank/cron-expression` is unused), performs catch-up, retries failed tasks, or enforces timeouts/debug mode.
- `#[RunTime]` is declared `TARGET_METHOD`, but `DagInstanceManager::createDagInstance()` only iterates class-level attributes, so it can never be applied via that path. Its handler also reads `$attr->maxTimeout` while `RunTime` declares `$maxTimeOut` (capital `O`), and `DagInstance::setRuntimeMaxTimeout(bool)` / `isRuntimeMaxTimeout(): bool` are typed as `bool` while the property defaults to integer `-1`. Do not rely on `#[RunTime]` without first resolving these inconsistencies in application code.

## State constants

Defined in `src/Manager/TaskManager.php`:

| Constant | Value | Used by |
|---|---|---|
| `TaskManager::Queued` | `-1` | `isRunnable()` on `TaskRun`; `push()` / `enQueueTasks()`; `updateState()` sets `startAt`; `RunDagRunEventSubscriber` query |
| `TaskManager::STATE_SUCCESS` | `0` | `TaskSuccessHandler` via `updateState()` (sets `endAt`) |

`state` is `null` on newly created `DagRun` and `TaskRun` rows (`WorkflowTrait`). `DagManager::isRunnable(DagRun)` returns `true` only when the run's state is `null`; `push()` moves it to `Queued (-1)` on first start.

## Doctrine schema

Mapped from `src/Entity` via attributes (`doctrine/orm`). The test database is SQLite at `tests/Functional/extra/app.db` (`tests/Functional/config/doctrine.yaml`), using `underscore_number_aware` naming, `auto_mapping: true`, and mapping prefix `Proxima\JobQueue\Entity` (alias `Proxima\Framework`).

### `DagInstance` (`#[ApiResource(collectionOperations:["get"], itemOperations:["get"])]`)

| Field | Doctrine type | Default | Notes |
|---|---|---|---|
| `id` | `integer` (`AUTO`) | — | `#[ApiProperty(identifier: true)]` from `IdentityTrait`; `setId()` exists for synthetic API IDs |
| `dagId` | `string` | — | FQCN / service ID of the DAG, required by constructor |
| `scheduledFor` | `string` | `""` | from `#[Scheduled(for: ...)]` |
| `scheduledCatchup` | `boolean` | `false` | from `#[Scheduled(catchup: ...)]` |
| `retryOnFail` | `boolean` | `false` | from `#[Retry(onFail: ...)]` |
| `retryTimes` | `integer` | `-1` | from `#[Retry(times: ...)]` |
| `retryPreRetryCallback` | `string`, nullable | `null` | from `#[Retry(preRetryCallback: ...)]` |
| `runtimeDebug` | `boolean` | `false` | from `#[RunTime(debug: ...)]` (see limitations above) |
| `runtimeMaxTimeout` | `integer` | `-1` | getters/setters are typed `bool` (see limitations above) |

### `DagRun` (implements `Dag`)

Uses `IdentityTrait`, `TimestampTrait`, `WorkflowTrait`, `RunTimeTrait`:

| Field | Doctrine type / relation | Default | Notes |
|---|---|---|---|
| `id` | `integer` (`AUTO`) | — | identifier |
| `dagId` | `string`, nullable | `null` | set from `$dag->getDagId()` by `DagManager::createDagInstance()` |
| `dagInstance` | `ManyToOne(DagInstance)` | — | required constructor argument |
| `tasks` | `OneToMany(TaskRun, mappedBy: "dagRun")` | empty `ArrayCollection` | accessible via `getTasks(): array` or `getTaskRuns()` |
| `createdAt` / `updatedAt` | `datetime`, nullable | `createdAt` set in constructor | `updatedAt` set by `setState()` |
| `startAt` / `endAt` | `datetime`, nullable | `null` | setters from `RunTimeTrait`; not set by `src/` on `DagRun` |
| `state` | `integer`, nullable | `null` | `setState()` also updates `updatedAt` |

### `TaskRun` (implements `Task`)

Uses the same four traits:

| Field | Doctrine type / relation | Default | Notes |
|---|---|---|---|
| `id` | `integer` (`AUTO`) | — | identifier |
| `dagRun` | `ManyToOne(DagRun, inversedBy: "tasks")` | — | constructor argument |
| `taskId` | `string`, nullable | `null` | from `Task::getTaskId()` |
| `serviceId` | `string`, nullable | `null` | from `Task::getServiceId()` |
| `createdAt` / `updatedAt` | `datetime`, nullable | `createdAt` set in constructor | `updatedAt` set by `setState()` |
| `startAt` / `endAt` | `datetime`, nullable | `null` | `TaskManager::updateState()` sets `startAt` when `Queued`, `endAt` when `STATE_SUCCESS` |
| `state` | `integer`, nullable | `null` | `setState()` also updates `updatedAt` |

Shared traits: `IdentityTrait` (`id`, `getId()`), `TimestampTrait` (`createdAt`, `updatedAt`), `WorkflowTrait` (`state`), `RunTimeTrait` (`startAt`, `endAt`).

## Events, messages, and Messenger routing

### Events (`src/Events`)

| Class | Dispatched by | Payload |
|---|---|---|
| `DagRunCreatedEvent` | `DagManager::createDagInstance()` | `$dagRunId` (private, no getter) |
| `RunDagRunEvent` | `DagManager::run()`, `DagManager::next()` | `getDagRunId()`, `getUpstream()` (defaults to `null`) |

`RunDagRunEventSubscriber` subscribes to `RunDagRunEvent` and dispatches a `TaskRunTrigger` for every `TaskRun` of that `DagRun` currently in `state = Queued`.

### Triggers and state messages

| Class (`src/Triggers`, `src/Message`) | Handler | Behavior |
|---|---|---|
| `DagRunTrigger` | `DagRunHandler` | `isRunnable()` check, then `DagManager::run()` |
| `TaskRunTrigger` | `TaskRunHandler` | `isRunnable()` check, invoke task service, dispatch `TaskRunningMessage` / `TaskSuccessMessage` / `TaskFailedMessage` |
| `TaskRunningMessage` | `TaskRunningHandler` | echoes `task with id %s is in Running state` |
| `TaskSuccessMessage` | `TaskSuccessHandler` | `updateState(STATE_SUCCESS)` then `DagManager::next($taskRun, $upstream)` |
| `TaskFailedMessage` | `TaskFailedHandler` | echoes `$exception->getMessage()` |

`TaskStateMessage` is the base class holding `getTaskRunId()`. `TaskSuccessMessage` adds `getUpstream()`, `TaskFailedMessage` adds `getException(): \Exception`.

Test routing (`tests/Functional/config/framework.yaml`):

```yaml
framework:
    messenger:
        transports:
            state: 'in-memory://'
            trigger: 'in-memory://'
        routing:
            '\Proxima\JobQueue\Triggers\DagRunTrigger': trigger
            '\Proxima\JobQueue\Triggers\TaskRunTrigger': trigger
            '\Proxima\JobQueue\Message\TaskFailedMessage': state
            '\Proxima\JobQueue\Message\TaskRunningMessage': state
            '\Proxima\JobQueue\Message\TaskSuccessMessage': state
```

Public aliases in the test container: `test.entity_manager` → `Doctrine\ORM\EntityManagerInterface`, `test.message_bus` → `Symfony\Component\Messenger\MessageBusInterface`, and `Symfony\Component\DependencyInjection\ContainerInterface` → `service_container`.

## Environment and external dependencies

No `.env` files or environment variables are read by `src/`. Configuration is supplied by the host Symfony application's container and Doctrine configuration.

| Setting | Location in this repo | Value |
|---|---|---|
| Database URL | `tests/Functional/config/doctrine.yaml` | `sqlite:///%kernel.project_dir%/tests/Functional/extra/app.db` |
| API Platform title / version | `tests/Functional/config/api_platform.yaml` | `Hello API Platform` / `1.0.0` |
| DAG discovery directory / namespace | `tests/Functional/config/framework.yaml` (`DagInstanceProvider` args) | `%kernel.project_dir%/tests/Dags` / `Proxima\JobQueue\Tests\Dags` |
| Messenger transports | `tests/Functional/config/framework.yaml` | `state`, `trigger` → `in-memory://` |
| Framework secret | `tests/Functional/config/framework.yaml` | `test` (test kernel only) |
| Docker image | `docker-compose.yaml` | `stardust_api_fpm:latest`, repo mounted at `/var/www/default/htdocs` |

`phpunit.config.php` contains leftover Symfony skeleton environment placeholders (`CORS_ALLOW_ORIGIN`, `GITHUB_*`, `MERCURE_*`, `MESSENGER_TRANSPORT_DSN` commented, `DATABASE_URL=""`); these are used only when CI generates `phpunit.xml` for coverage and are not read by `src/`.
