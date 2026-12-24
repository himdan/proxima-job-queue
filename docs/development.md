# Development guide

## Prerequisites

- PHP 8+ (the source uses PHP 8 attributes and `str_contains()` in `phpunit.config.php`; `composer.json` declares `php: >7.0`, which is looser than the code requires).
- Composer, the SQLite PHP extension, and Xdebug for coverage.
- Docker Compose with a pre-built `stardust_api_fpm:latest` image if using the `Makefile` targets.

`vendor/` is not committed. Install dependencies with `composer install`.

## Running the tests

Initialize the SQLite database and schema used by the functional kernel:

```bash
mkdir -p tests/Functional/extra
php tests/Functional/console doctrine:database:create --env=test
php tests/Functional/console d:s:u -f --env=test
./vendor/bin/phpunit tests
```

`tests/bootstrap.php` loads `vendor/autoload.php` and removes the functional kernel's cache directory (`sys_get_temp_dir()/<Kernel::VERSION>/ProximaJobQueue`) before each test run.

The `Makefile` wraps the same workflow inside the `fpm_console` Docker service:

| Target | Command run in container |
|---|---|
| `make init` | `mkdir -p tests/Functional/extra` |
| `make dsu` | `php tests/Functional/console d:s:u --force` |
| `make cc` | `php tests/Functional/console c:c --env=test` |
| `make dr` | `php tests/Functional/console debug:router` |
| `make ssh_fpm` | interactive `bash -l` as root |
| `make xdebug` | `pecl install xdebug && docker-php-ext-enable xdebug` |
| `make test` | `./vendor/bin/phpunit tests` (depends on `cc`) |
| `make test_dox` | `./vendor/bin/phpunit --testdox tests` (depends on `cc`) |
| `make test_coverage` | `XDEBUG_MODE=coverage ./vendor/bin/phpunit --coverage-text tests` (depends on `cc`) |

`docker-compose.yaml` defines a single service `fpm_console` using the local image `stardust_api_fpm:latest` and bind-mounting the repository at `/var/www/default/htdocs`; no image build instructions are included in this repository.

## Test architecture

- `phpunit.xml.dist`: bootstraps `tests/bootstrap.php`, discovers `./tests`, includes `src` for coverage, and registers `DAMA\DoctrineTestBundle\PHPUnit\PHPUnitExtension` (transaction rollback between tests).
- `tests/Functional/Kernel.php`: minimal Symfony kernel (`test` env, `debug = false`) registering `FrameworkBundle`, `DoctrineBundle`, `ApiPlatformBundle`, `MakerBundle`, and `DAMADoctrineTestBundle`; config file is selectable via the constructor argument (`default.yaml` by default, resolved relative to `tests/Functional/config/`). Cache/log directories are hashed per config file under the system temp directory.
- `tests/Functional/console`: Symfony Console entry point loading `Kernel('default.yaml')`.
- `tests/Functional/BaseTestCase.php`: `WebTestCase` subclass providing `createKernel()` (honors `options['config']`) and `importDatabaseSchema()` via Doctrine `SchemaTool::createSchema()`, swallowing exceptions if the schema already exists. `tests/Functional/DagInstancesTest.php` extends API Platform's `ApiTestCase` and duplicates the schema-import helpers.
- `tests/Dags/`: fixture `Etl` (linear `extract → transform → load`), `RetryEtl` (`#[Retry(onFail: true, times: 3)]`), `ScheduledEtl` (`#[Scheduled(for: '@daily', catchup: true)]`), three `Task` descriptors, and three invokable services that echo their stage name.

### Test inventory

| Test file | Kind | Verifies |
|---|---|---|
| `tests/Manager/DagInstanceManagerTest.php` | Unit (mocks) | construction, `isDag()`, `makeDagInstance()`, `makePersistentDagInstance()` |
| `tests/DataPersister/DagInstanceDataPersisterTest.php` | Unit (mocks) | `supports(CreateDagDto)`, `persist()` returns DTO |
| `tests/Functional/DagInstanceManagerTest.php` | Functional | persistence by class name or instance; one `DagInstance` per `dagId` |
| `tests/Functional/DagInstanceProviderTest.php` | Functional | discovery of 3 fixture DAGs and attribute values on `DagInstance` |
| `tests/Functional/SchemaTest.php` | Functional | Doctrine `SchemaValidator::validateMapping()` returns no errors |
| `tests/Functional/DagManagerTest.php` | Functional | `createDagInstance()` creates 1 `DagRun` + 3 `TaskRun` and dispatches `DagRunCreatedEvent`; `run()` and successive `next()` calls queue `extract → transform → load` and dispatch `RunDagRunEvent` |
| `tests/Functional/RunnerTest.php` | Functional | dispatching `DagRunTrigger` queues the DAG and dispatches `TaskRunTrigger` messages on the `in-memory://` transport |
| `tests/Functional/DagInstancesTest.php` | Functional (HTTP) | `GET /dag_instances` returns 3 members; `POST /create_dag_dtos` returns 201 JSON-LD |

Note: `RunnerTest::testDispatchDagRun()` asserts that **0** `TaskRun` rows remain in `Queued` state after dispatching `DagRunTrigger` — the in-memory transport delivers messages to handlers immediately in the test, so tasks are executed before the assertion.

## CI and coverage workflow

`.github/workflows/testing.yaml` triggers on every `push`:

1. Checkout with `fetch-depth: 0` and `tj-actions/changed-files@v26` writes all changed paths to `diff_files`.
2. `php-actions/composer@v5` installs dependencies.
3. Creates `tests/Functional/extra`, then initializes the test DB via `tests/Functional/console doctrine:database:create --env=test` and `d:s:u -f --env=test`.
4. Runs `php-actions/phpunit@v2` with Xdebug (`XDEBUG_MODE=coverage`, `TEST_NAME=integration_test`).
5. `php phpunit.config.php > phpunit.xml` generates a PHPUnit XML config whose `<coverage><include>` lists only changed paths containing `src/`, sets `APP_ENV=test`, and registers the DAMA extension.
6. Runs `XDEBUG_MODE=coverage php ./vendor/bin/phpunit --configuration phpunit.xml --coverage-text --coverage-xml target/coverage tests`.
7. `php phpunit-threshold.php target/coverage/index.xml 90` fails if line coverage is below 90%. If `target/coverage/index.xml` is empty/missing, the threshold check is skipped.

`phpunit-threshold.php` reads `$coverage->project->directory->totals->lines["percent"]` from the Clover-style `index.xml`.

## Troubleshooting

| Symptom | Likely cause / check |
|---|---|
| `The config file "..." does not exist` | Kernel config argument must be a file in `tests/Functional/config/` or an absolute path (`tests/Functional/Kernel.php`) |
| Missing SQLite DB / "no such table" errors | Run `make init` and `make dsu`, or the direct `doctrine:database:create` and `d:s:u -f` commands |
| Stale container or routing | Run `make cc` (`c:c --env=test`); `tests/bootstrap.php` clears the kernel cache on bootstrap |
| `DagRunTrigger` has no effect | `DagManager::isRunnable()` requires `DagRun.state === null`; once `push()` sets it to `-1`, a second trigger returns early |
| `TaskRunTrigger` has no effect | `TaskManager::isRunnable()` requires `TaskRun.state === -1`, and the task's `serviceId` must resolve to a callable service |
| Discovered DAG missing from `GET /dag_instances` | File must sit directly in the configured `dagDir`, be named after its class, `class_exists()` must be true, and the class must implement `DagInterface` (not just `Dag`) |
| Coverage step passes with no check | No changed `src/` files produced `<directory>` entries in generated `phpunit.xml`, so `target/coverage/index.xml` is empty |
| `make xdebug` / `make test` fail | Docker image `stardust_api_fpm:latest` is expected to be present locally; CI does not use this image |
