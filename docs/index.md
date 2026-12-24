# Documentation index

`proxima-job-queue` is a Symfony-based DAG job queue: DAG definitions are discovered and persisted as `DagInstance` records, each trigger creates a `DagRun` with `TaskRun` rows, and Symfony Messenger dispatches invokable task services in dependency order.

## Documents

| Document | Covers |
|---|---|
| [Architecture](architecture.md) | Component responsibilities, execution lifecycle, state model, data flow, diagrams |
| [Defining and running a DAG](guides/defining-a-dag.md) | `DagInterface`, `Task`, attributes, service registration, triggering runs |
| [HTTP API](api/http-api.md) | API Platform endpoints, request/response shapes, authentication status |
| [Configuration reference](reference/configuration.md) | Attributes, entity schema, state constants, Messenger routing, service wiring |
| [Development guide](development.md) | Local setup, Makefile targets, test suite, CI coverage workflow, troubleshooting |
| [Contributing](../CONTRIBUTING.md) | How to make and verify a change |

## Source layout

```text
src/
├── Attributes/       Scheduled, Retry, RunTime PHP 8 attributes
├── DataPersister/    API Platform persister for CreateDagDto
├── DataProvider/     API Platform collection provider for DagInstance
├── DTO/              CreateDagDto API resource
├── Entity/           DagInstance, DagRun, TaskRun and shared traits
├── Events/           DagRunCreatedEvent, RunDagRunEvent
├── Handler/          Messenger handlers for task state messages
├── Manager/          DagInterface, DagManager, DagInstanceManager, TaskManager
├── Message/          TaskStateMessage and its subclasses
├── Provider/         DagInstanceProvider (filesystem DAG discovery)
├── Runner/           Messenger handlers for DagRunTrigger / TaskRunTrigger
├── Subscriber/       RunDagRunEventSubscriber
├── Triggers/         DagRunTrigger, TaskRunTrigger
├── Dag.php           Dag interface
└── Task.php          Task interface
tests/
├── Dags/             Example DAGs, task descriptors, invokable services
├── DataPersister/, Manager/   Unit tests
└── Functional/       Symfony test kernel, config, console, functional tests
```

## Implementation status

Implemented and covered by tests: DAG definition discovery, `DagInstance` attributes for `Scheduled`/`Retry`, `DagRun` creation, linear DAG progression via `RunDagRunEvent`, `TaskRunTrigger` execution, and the two verified HTTP endpoints.

Declared but not enforced by `src/`: scheduling/catch-up, retries, runtime debug/timeout, cron expression evaluation, and state transitions on failure. See [Configuration reference](reference/configuration.md#attributes-and-runtime-enforcement) for exact evidence.
