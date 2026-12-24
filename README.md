# proxima-job-queue

A PHP DAG-based job queue library built on Symfony Messenger, Doctrine ORM, and API Platform. It registers directed acyclic graph (DAG) definitions, stores each execution as a `DagRun` with individual `TaskRun` rows, and dispatches invokable task services through the Messenger bus as upstream tasks succeed.

## Features

- Define DAGs as Symfony services implementing `DagInterface`, with task descriptors implementing `Task`.
- Persist DAG definitions as `DagInstance` records and execution attempts as `DagRun` / `TaskRun` records.
- Advance a DAG one wave of tasks at a time: success of a task queues its downstream tasks via `DagInterface::next()`.
- Discover DAG classes from a directory and expose them through an API Platform REST API, along with a `POST` endpoint to register a DAG instance.
- Read class-level configuration attributes (`Scheduled`, `Retry`) into `DagInstance` fields.

## Technology stack

| Layer | Technology |
|---|---|
| Language | PHP 8 (attributes and named arguments are used; `composer.json` declares `php: >7.0`) |
| Messaging | `symfony/messenger` 6.1, `symfony/event-dispatcher` |
| Persistence | `doctrine/orm` via `symfony/orm-pack` 2.2 (SQLite in the functional test setup) |
| HTTP API | `api-platform/core` 2.6 (JSON-LD / Hydra), `api-platform/schema-generator` 4.0 |
| Discovery / config | `symfony/finder`, `symfony/yaml`, `symfony/console`, `symfony/workflow`, `symfony/process` |
| Tests | `phpunit/phpunit` 9, `dama/doctrine-test-bundle`, `symfony/browser-kit`, `symfony/http-client`, `justinrainbow/json-schema`, `hautelook/alice-bundle`, `doctrine/doctrine-fixtures-bundle` |

`dragonmantank/cron-expression` 3.3 is installed but not referenced by `src/`.

## Architecture overview

```mermaid
flowchart LR
    API["API Platform / Application"] --> DM["DagManager"]
    API --> DIP["DagInstanceProvider"]
    DIP --> DIM["DagInstanceManager"]
    DM --> DIM
    DIM --> DB[("Doctrine: DagInstance, DagRun, TaskRun")]
    DM --> DB
    DM -->|"DagRunCreatedEvent / RunDagRunEvent"| ED["EventDispatcher"]
    ED --> SUB["RunDagRunEventSubscriber"]
    SUB --> BUS["Messenger Bus"]
    BUS --> DRH["DagRunHandler"]
    BUS --> TRH["TaskRunHandler"]
    DRH --> DM
    TRH --> TM["TaskManager"]
    TRH --> TASK["Invokable Task Service"]
    TRH --> BUS
    BUS --> TSH["TaskSuccessHandler"]
    TSH --> TM
    TSH --> DM
```

For the full execution lifecycle, state model, and component responsibilities, see [Architecture](docs/architecture.md).

## Installation

```bash
composer install
```

Package namespace: `Proxima\JobQueue\` (`src/`), with tests under `Proxima\JobQueue\Tests\` (`tests/`).

There is no application kernel shipped at the repository root. The runnable Symfony kernel lives in `tests/Functional/Kernel.php` and its CLI entry point is `tests/Functional/console`, configured by `tests/Functional/config/`. An integrator must wire the `src/` services into their own Symfony container (see [Configuration reference](docs/reference/configuration.md) for the service wiring used by the test harness).

## Quick start

1. Implement `DagInterface` and register the DAG as a service whose service ID equals `getDagId()` (the example uses the class FQCN):

```php
use Proxima\JobQueue\Manager\DagInterface;

class Etl implements DagInterface
{
    public function __construct(private ExtractTask $extract, private TransformTask $transform) {}

    public function getDagId() { return static::class; }
    public function getTasks(): array { return [$this->extract, $this->transform]; }
    public function firstTasks() { return [$this->extract]; }
    public function next($taskId)
    {
        return match ($taskId) { 'extract' => [$this->transform], default => [] };
    }
}
```

2. Implement `Task` descriptors pointing at invokable Symfony services:

```php
use Proxima\JobQueue\Task;

class ExtractTask implements Task
{
    public function getTaskId(): string { return 'extract'; }
    public function getServiceId(): string { return ExtractService::class; }
}
```

3. Create a run and trigger it through Messenger:

```php
$dagRun = $container->get(DagManager::class)->createDagInstance($container->get(Etl::class));
$container->get(MessageBusInterface::class)->dispatch(new DagRunTrigger($dagRun->getId()));
```

See [Defining and running a DAG](docs/guides/defining-a-dag.md) for the full requirements and contract.

## HTTP API

With the functional test kernel and schema initialized, API Platform exposes:

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/dag_instances` | List discovered `DagInstance` definitions |
| `GET` | `/dag_instances/{id}` | Fetch a `DagInstance` item (declared, not covered by tests) |
| `POST` | `/create_dag_dtos` | Register a DAG instance by `dagId` |
| `GET` | `/create_dag_dtos/{id}` | Fetch a created DTO (declared, not covered by tests) |

See [HTTP API](docs/api/http-api.md) for payloads, responses, and behavior.

## Testing

The test suite uses a dedicated Symfony kernel with SQLite and in-memory Messenger transports. Prerequisites are PHP with SQLite and Xdebug (for coverage), or the Docker image `stardust_api_fpm:latest` used by the `Makefile`.

```bash
composer install
mkdir -p tests/Functional/extra
php tests/Functional/console doctrine:database:create --env=test
php tests/Functional/console d:s:u -f --env=test
./vendor/bin/phpunit tests
```

`Makefile` equivalents when running inside the Docker service: `make init`, `make dsu`, `make test`, `make test_dox`, `make test_coverage`. GitHub Actions runs the same setup on every push and enforces a 90% line coverage threshold on changed `src/` files. See [Development guide](docs/development.md).

## Documentation

- [Documentation index](docs/index.md)
- [Architecture](docs/architecture.md)
- [Defining and running a DAG](docs/guides/defining-a-dag.md)
- [HTTP API](docs/api/http-api.md)
- [Configuration reference](docs/reference/configuration.md)
- [Development guide](docs/development.md)
- [Contributing](CONTRIBUTING.md)

## License

MIT — see `composer.json` (`"license": "MIT"`). No `LICENSE` file is present in the repository.
