# Defining and running a DAG

## 1. Define a DAG class

A DAG definition must implement `Proxima\JobQueue\Manager\DagInterface` (`src/Manager/DagInterface.php`):

```php
namespace App\Dags;

use Proxima\JobQueue\Manager\DagInterface;

class Etl implements DagInterface
{
    public function __construct(
        private ExtractTask $extract,
        private TransformTask $transform,
        private LoadTask $load,
    ) {}

    public function getDagId()
    {
        return static::class; // used as the Symfony service ID
    }

    public function getTasks(): array
    {
        return [$this->extract, $this->transform, $this->load];
    }

    public function firstTasks()
    {
        return [$this->extract];
    }

    public function next($taskId)
    {
        return match ($taskId) {
            'extract' => [$this->transform],
            'transform' => [$this->load],
            default => [],
        };
    }
}
```

Requirements derived from the implementation:

- `getDagId()` must return the Symfony service ID under which this DAG is retrievable, because `DagManager::getDagAsService()` calls `$container->get($dagId)`. The examples use `static::class`.
- `getTasks()` must list **every** task in the DAG: `DagManager::createDagInstance()` creates one `TaskRun` per element.
- `firstTasks()` returns the entry tasks queued by `DagManager::run()`.
- `next($taskId)` receives the `taskId` of a succeeded `TaskRun` and returns the downstream `Task[]` to queue. Return `[]` for terminal tasks.
- `getDagId()` has no return type declaration on `DagInterface`; `DagInstance` stores it as a string (`dagId` column).

## 2. Define task descriptors and invokable services

A `Task` descriptor (`src/Task.php`) maps a DAG-local `taskId` to a Symfony service ID:

```php
use Proxima\JobQueue\Task;

class ExtractTask implements Task
{
    public function getTaskId(): string { return 'extract'; }
    public function getServiceId(): string { return ExtractService::class; }
}
```

`TaskRunHandler` resolves `$container->get($taskRun->getServiceId())`, requires `is_callable($taskService)`, and calls `$taskService()` with no arguments. The service must therefore be an invokable Symfony service (`__invoke()`):

```php
class ExtractService
{
    public function __invoke()
    {
        // perform work; return value becomes $upstream in TaskSuccessMessage
    }
}
```

If the service is missing or not callable, `TaskRunHandler` returns without dispatching any state message. Exceptions of type `\Exception` thrown by the service produce a `TaskFailedMessage`.

## 3. Optional configuration attributes

Attributes on the DAG class are read by `DagInstanceManager::createDagInstance()` when a `DagInstance` is first created (existing rows are not updated):

```php
use Proxima\JobQueue\Attributes\Retry;
use Proxima\JobQueue\Attributes\Scheduled;

#[Scheduled(for: '@daily', catchup: true)]
#[Retry(onFail: true, times: 3)]
class ScheduledEtl extends Etl {}
```

See [Configuration reference](../reference/configuration.md#attributes-and-runtime-enforcement) for all attributes and important limitations: these values are only persisted on `DagInstance`; nothing in `src/` acts on them at runtime.

## 4. Register services in Symfony

The host container needs autowiring/autoconfiguration for the library namespaces plus the DAG, task descriptor, and invokable service classes. The functional test harness does this in `tests/Functional/config/framework.yaml`:

```yaml
services:
    Symfony\Component\DependencyInjection\ContainerInterface:
        alias: "service_container"
    Proxima\JobQueue\Manager\:
        autoconfigure: true
        autowire: true
        public: true
        resource: '../../../src/Manager'
    # Same pattern for Subscriber\, Runner\, Handler\, DataPersister\, DataProvider\
    Proxima\JobQueue\Tests\Dags\:
        autoconfigure: true
        autowire: true
        public: true
        resource: '../../Dags'
    Proxima\JobQueue\Provider\DagInstanceProvider:
        public: true
        arguments:
            - "@Proxima\\JobQueue\\Manager\\DagInstanceManager"
            - "%kernel.project_dir%/tests/Dags"
            - "Proxima\\JobQueue\\Tests\\Dags"
```

Messenger transports must route the trigger and state messages, for example in `tests/Functional/config/framework.yaml`:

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

The `trigger` transport must be consumed by workers handling `DagRunHandler` and `TaskRunHandler`; the `state` transport by workers handling `TaskRunningHandler`, `TaskSuccessHandler`, and `TaskFailedHandler`. In production, replace `in-memory://` with a persistent transport that matches the installed serializer requirements (messages carry `\Exception` in `TaskFailedMessage`).

## 5. Register and trigger a run

```php
use Proxima\JobQueue\Manager\DagManager;
use Proxima\JobQueue\Triggers\DagRunTrigger;

$dag = $container->get(Etl::class);
$dagRun = $container->get(DagManager::class)->createDagInstance($dag);
$container->get(MessageBusInterface::class)->dispatch(new DagRunTrigger($dagRun->getId()));
```

Alternatively, `POST /create_dag_dtos` creates the `DagInstance` via the HTTP API ([HTTP API](../api/http-api.md)); dispatching `DagRunTrigger` still happens in application code — no HTTP endpoint or scheduler dispatches it.

`DagInstanceManager::makeDagInstance()` accepts either a class name string or an object, and looks up `DagInstance` by `dagId`, so repeated calls return the single existing instance. `DagManager::createDagInstance()` creates a **new** `DagRun` each time it is called.

## Discovery via DagInstanceProvider

To discover DAG classes automatically, inject `DagInstanceProvider` configured with the DAG directory and namespace:

```php
$provider = $container->get(DagInstanceProvider::class);
foreach ($provider as $dagInstance) {
    // DagInstance with dagId = FQCN and attribute-derived fields
}
$count = count($provider); // implements Countable
$provider->setPreFilterCb(fn (DagInstance $i) => $i->isRetryOnFail());
```

`Finder` scans `*.php` files in `$dagDir` and derives the class name as `$dagNamespace . '\\' . <filename without extension>`. Directory layout should therefore be flat with PSR-4 class names matching file names. Only classes that `class_exists()` and pass `DagInstanceManager::isDag()` are yielded; existing `DagInstance` rows are returned as-is (attribute changes to already-persisted DAG classes are not re-read).
