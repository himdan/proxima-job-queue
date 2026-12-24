# Architecture

## System boundaries

The package is a library of Symfony services, Doctrine entities, and Messenger messages. It ships no application kernel; the host application provides:

- A Symfony DI container registering `src/` services and the DAG/task services.
- A Doctrine ORM entity manager mapping `Proxima\JobQueue\Entity`.
- Messenger transports and routing for the two trigger classes and the three state message classes.
- An API Platform installation if the HTTP endpoints are desired.
- A worker consuming the `trigger` and `state` transports.

The functional test harness (`tests/Functional/`) supplies all of these for tests using SQLite and `in-memory://` transports.

## Core abstractions

| Type | File | Responsibility |
|---|---|---|
| `Dag` | `src/Dag.php` | `getDagId()` and `getTasks(): array`; implemented by `DagRun` and extended by `DagInterface` |
| `Task` | `src/Task.php` | `getTaskId(): string` and `getServiceId(): string`; implemented by `TaskRun` and task descriptors |
| `DagInterface extends Dag` | `src/Manager/DagInterface.php` | Adds `next($taskId)` (downstream `Task[]`) and `firstTasks()` (entry `Task[]`); the contract for DAG classes |
| `DagInstance` | `src/Entity/DagInstance.php` | One persisted row per DAG class, holding attribute-derived configuration |
| `DagRun` | `src/Entity/DagRun.php` | One execution of a DAG; owns a collection of `TaskRun` |
| `TaskRun` | `src/Entity/TaskRun.php` | One task in a `DagRun`; stores `taskId`, `serviceId`, `state`, timestamps |

`DagInstanceManager::isDag()` checks `ReflectionClass::implementsInterface(DagInterface::class)`, so a class implementing only `Dag` (such as `DagRun`) is not discovered as a DAG definition.

## Component responsibilities

- **`DagInstanceManager`** (`src/Manager/DagInstanceManager.php`): normalizes a class name or object to its FQCN, finds an existing `DagInstance` by `dagId`, or creates one and copies class-level `Scheduled`, `Retry`, and `RunTime` attributes onto it. `makePersistentDagInstance()` additionally persists and flushes.
- **`DagInstanceProvider`** (`src/Provider/DagInstanceProvider.php`): uses Symfony `Finder` to scan `*.php` files in a configured directory, builds `$dagNamespace . '\\' . <filename without extension>`, keeps existing classes that satisfy `isDag()`, and yields `DagInstance` objects, optionally filtered by `setPreFilterCb(?callable)`. Implements `Countable` and `IteratorAggregate`.
- **`DagManager`** (`src/Manager/DagManager.php`): creates `DagRun` + `TaskRun` records, resolves the DAG service from the container by `dagId`, queues first or next tasks, and dispatches `DagRunCreatedEvent` / `RunDagRunEvent`.
- **`TaskManager`** (`src/Manager/TaskManager.php`): owns the state constants, looks up `TaskRun` by ID or `DagRun` ID, checks runnability, updates state and `startAt`/`endAt`, and marks selected `TaskRun` rows as `Queued`.
- **`RunDagRunEventSubscriber`** (`src/Subscriber/RunDagRunEventSubscriber.php`): on `RunDagRunEvent`, loads every `TaskRun` for that `DagRun` with `state = Queued` and dispatches a `TaskRunTrigger` per row.
- **`DagRunHandler`** (`src/Runner/DagRunHandler.php`): Messenger handler for `DagRunTrigger`; loads the `DagRun`, checks `DagManager::isRunnable()`, then calls `DagManager::run()`.
- **`TaskRunHandler`** (`src/Runner/TaskRunHandler.php`): Messenger handler for `TaskRunTrigger`; loads the `TaskRun`, checks `TaskManager::isRunnable()`, resolves the invokable task service from the container, and dispatches `TaskRunningMessage`, then `TaskSuccessMessage($id, $upstream)` on success or `TaskFailedMessage($id, $exception)` on `\Exception`.
- **`TaskSuccessHandler`** (`src/Handler/TaskSuccessHandler.php`): sets `STATE_SUCCESS` via `TaskManager::updateState()` and calls `DagManager::next($taskRun, $upstream)`.
- **`TaskRunningHandler` / `TaskFailedHandler`** (`src/Handler/`): echo the running task ID or exception message to stdout; they do not change persisted state.
- **API Platform bridge**: `DagInstanceDataProvider` serves `GET` collections of discovered instances (assigning a synthetic sequential `id` to unsaved instances), `DagInstanceDataPersister` handles `CreateDagDto` POSTs by creating a persistent `DagInstance`.

## Execution lifecycle

```mermaid
sequenceDiagram
    participant App as Application / API
    participant DM as DagManager
    participant DIM as DagInstanceManager
    participant DB as Doctrine
    participant Bus as Messenger Bus
    participant DRH as DagRunHandler
    participant SUB as RunDagRunEventSubscriber
    participant TRH as TaskRunHandler
    participant Svc as Invokable Task Service
    participant TSH as TaskSuccessHandler

    App->>DM: createDagInstance(DagInterface)
    DM->>DIM: makeDagInstance($dag)
    DIM->>DB: find DagInstance by dagId / read attributes
    DM->>DB: persist DagRun + one TaskRun per dag task
    DM-->>App: DagRun (DagRunCreatedEvent dispatched)

    App->>Bus: dispatch DagRunTrigger(dagRunId)
    Bus->>DRH: __invoke()
    DRH->>DM: isRunnable() then run()
    DM->>DB: TaskManager::push(firstTasks) sets Queued (-1)
    DM->>SUB: RunDagRunEvent(dagRunId)
    loop each Queued TaskRun
        SUB->>Bus: dispatch TaskRunTrigger(taskRunId)
        Bus->>TRH: __invoke()
        TRH->>DB: findTaskRun + isRunnable()
        TRH->>Bus: dispatch TaskRunningMessage
        TRH->>Svc: $taskService()
        TRH->>Bus: dispatch TaskSuccessMessage(id, upstream)
        Bus->>TSH: __invoke()
        TSH->>DB: updateState(STATE_SUCCESS)
        TSH->>DM: next($taskRun, $upstream)
        DM->>DB: push(downstream tasks) sets Queued (-1)
        DM->>SUB: RunDagRunEvent(dagRunId, upstream)
    end
```

Step-by-step:

1. `DagManager::createDagInstance($dag)` obtains or builds the `DagInstance` via `DagInstanceManager::makeDagInstance()`, persists it, then creates and persists a `DagRun` (with `dagId = $dag->getDagId()`) and one `TaskRun` per `$dag->getTasks()`. After `flush()` it dispatches `DagRunCreatedEvent($dagRun->getId())` and returns the `DagRun`.
2. The caller dispatches `DagRunTrigger($dagRun->getId())` to Messenger. `DagRunHandler` loads the run and, if `DagManager::isRunnable()` is true, calls `DagManager::run()`.
3. `DagManager::run()` resolves the DAG service from the container using `$dagRun->getDagId()`, takes `$dagService->firstTasks()`, calls `TaskManager::push()`, and dispatches `RunDagRunEvent($dagRun->getId())`.
4. `TaskManager::push()` sets each matching `TaskRun` state to `Queued (-1)` and, if the `DagRun` state is `null`, sets it to `Queued (-1)`, then flushes.
5. `RunDagRunEventSubscriber::dispatch()` finds all `TaskRun` rows with `dagRun = <id>` and `state = Queued` and dispatches `TaskRunTrigger($taskRun->getId())` for each. It does not restrict itself to the tasks passed to `push()`; `TaskRunHandler::isRunnable()` prevents a task that is no longer queued from executing twice.
6. `TaskRunHandler` resolves `$taskService = container->get($taskRun->getServiceId())`, verifies `is_callable()`, dispatches `TaskRunningMessage`, calls `$taskService()` with no arguments, and dispatches `TaskSuccessMessage($taskRun->getId(), $upstream)`, where `$upstream` is the return value of the service. An `\Exception` results in `TaskFailedMessage($taskRun->getId(), $exception)`.
7. `TaskSuccessHandler` marks the task `STATE_SUCCESS (0)` (setting `endAt`) and calls `DagManager::next($taskRun, $upstream)`, which asks the DAG service for `next($taskRun->getTaskId())`, queues those tasks, and dispatches `RunDagRunEvent($dagRun->getId(), $upstream)` — restarting step 5.

`$upstream` is carried through `TaskSuccessMessage` and `RunDagRunEvent`, but no class in `src/` reads it to make a scheduling decision.

## State model

`state` is a nullable integer on both `DagRun` and `TaskRun` (`WorkflowTrait`). The only defined constants are on `TaskManager`:

| Value | Name | Meaning on `TaskRun` | Meaning on `DagRun` |
|---|---|---|---|
| `null` | (implicit initial) | Not queued; `TaskRunHandler` ignores it | Not started; `DagManager::isRunnable()` returns `true` |
| `-1` | `TaskManager::Queued` | Eligible for execution; `updateState()` sets `startAt` when entering this state | Started; `DagManager::isRunnable()` now returns `false` |
| `0` | `TaskManager::STATE_SUCCESS` | Completed; `updateState()` sets `endAt` | Not set by the code in `src/` |

```mermaid
stateDiagram-v2
    [*] --> Pending: createDagInstance()
    Pending --> Queued: push(firstTasks / next tasks)
    Queued --> Queued: TaskSuccessHandler calls next() which queues downstream
    Queued --> Success: updateState(STATE_SUCCESS)
    Pending --> Pending: isRunnable() true only here (DagRun)
```

Notes on the state transitions:

- `TaskManager::isRunnable(TaskRun)` is `in_array($taskRun->getState(), [self::Queued])`; there is no explicit running or failed state persisted.
- `DagManager::isRunnable(DagRun)` is `in_array($dagRun->getState(), [null])`. Because `TaskManager::push()` sets the `DagRun` state to `Queued`, dispatching a second `DagRunTrigger` for an already-started run returns early in `DagRunHandler`.
- `TaskRunningHandler` and `TaskFailedHandler` only echo text; a failed task keeps `state = Queued` and is therefore still eligible if another `TaskRunTrigger` is dispatched for it. No automatic retry is implemented.

## Entity relationships

```mermaid
erDiagram
    DagInstance ||--o{ DagRun : "groups"
    DagRun ||--o{ TaskRun : "contains"
    DagInstance {
        int id PK
        string dagId
        string scheduledFor
        bool scheduledCatchup
        bool retryOnFail
        int retryTimes
        string retryPreRetryCallback
        bool runtimeDebug
        int runtimeMaxTimeout
    }
    DagRun {
        int id PK
        int dagInstanceId FK
        string dagId
        int state
        datetime createdAt
        datetime updatedAt
        datetime startAt
        datetime endAt
    }
    TaskRun {
        int id PK
        int dagRunId FK
        string taskId
        string serviceId
        int state
        datetime createdAt
        datetime updatedAt
        datetime startAt
        datetime endAt
    }
```

`DagRun::$tasks` is a Doctrine `OneToMany` mapped by `dagRun` and `TaskRun::$dagRun` is the owning `ManyToOne` with `inversedBy: "tasks"`. Field names in the diagram are entity property names; actual SQL columns use Doctrine's `underscore_number_aware` naming strategy in the test config (for example `dag_instance_id`, `created_at`). Full column types and defaults are in the [Configuration reference](reference/configuration.md#doctrine-schema).

## Data flow summary

```mermaid
flowchart LR
    FS["DAG PHP files (dagDir)"] -->|"Finder + class_exists + isDag"| DIP["DagInstanceProvider"]
    DIP -->|"makeDagInstance()"| DIM["DagInstanceManager"]
    DIM --> REF["ReflectionClass::getAttributes()"]
    REF --> DI["DagInstance row"]
    DI --> DM["DagManager::createDagInstance()"]
    DM --> DR["DagRun row"]
    DR --> TR["TaskRun rows"]
    TR -->|"state = Queued"| BUS["Messenger trigger transport"]
    BUS --> TASK["Invokable service call"]
    TASK -->|"TaskSuccessMessage"| TSH["TaskSuccessHandler"]
    TSH -->|"next()"| DM
```
