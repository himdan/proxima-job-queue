# HTTP API

The HTTP layer is provided by API Platform 2.6 (`api-platform/core`) using JSON-LD / Hydra and is mapped from `src/DTO` and `src/Entity` (`tests/Functional/config/api_platform.yaml`). No authentication or authorization is configured in the library or the test kernel.

## Resources and operations

| Resource class | Operations declared | Custom bridge |
|---|---|---|
| `Proxima\JobQueue\Entity\DagInstance` | `collectionOperations: ["get"]`, `itemOperations: ["get"]` | `DagInstanceDataProvider` (collection GET) |
| `Proxima\JobQueue\DTO\CreateDagDto` | `collectionOperations: ["post"]`, `itemOperations: ["get"]` | `DagInstanceDataPersister` (POST) |

API Platform derives the paths `/dag_instances` and `/create_dag_dtos`. Route names can be inspected in the test environment with `make dr` (`php tests/Functional/console debug:router`).

## `GET /dag_instances`

Returns the discovered DAG definitions as a JSON-LD collection. `DagInstanceDataProvider::getCollection()` supports `DagInstance::class` for the `get` operation, sets a pre-filter callback that accepts every instance, and iterates `DagInstanceProvider::getCollection()`. Instances that have not been persisted receive a synthetic 1-based `id` during serialization so API Platform can generate an `@id`; that synthetic ID is not written to the database.

Example (verified by `tests/Functional/DagInstancesTest::testGetCollection()` with the three fixture DAGs in `tests/Dags/`):

```http
GET /dag_instances HTTP/1.1
Accept: application/ld+json
```

```http
HTTP/1.1 200 OK
Content-Type: application/ld+json; charset=utf-8
```

```json
{
  "@context": "/contexts/DagInstance",
  "@id": "/dag_instances",
  "@type": "hydra:Collection",
  "hydra:member": [
    {
      "@id": "/dag_instances/1",
      "@type": "DagInstance",
      "id": 1,
      "scheduledFor": "",
      "scheduledCatchup": false,
      "retryOnFail": false,
      "retryTimes": -1,
      "retryPreRetryCallback": null,
      "runtimeDebug": false,
      "runtimeMaxTimeout": -1,
      "dagId": "Proxima\\JobQueue\\Tests\\Dags\\Etl"
    }
  ],
  "hydra:totalItems": 3
}
```

The example shows one member of the three returned; the exact `@context`, `@id`, and serialized field set follow API Platform 2.6 defaults (Swagger v3 is enabled, `stateless: true`). Each member's fields come from `DagInstance` and the class attributes of the discovered DAG.

## `GET /dag_instances/{id}`

Declared as an item operation on `DagInstance` (`#[ApiResource(collectionOperations:["get"], itemOperations:["get"])]`). There is no test covering this endpoint; item lookup uses API Platform/Doctrine's default item data provider against persisted `DagInstance` rows, not the filesystem discovery provider.

## `POST /create_dag_dtos`

Registers a `DagInstance` for an existing DAG class FQCN. `DagInstanceDataPersister::supports()` matches `CreateDagDto`, `persist()` calls `DagInstanceManager::makePersistentDagInstance($data->getDagId())` and copies the resulting `DagInstance` ID onto the returned DTO. `remove()` is an unimplemented no-op (`// TODO`).

Request (verified by `tests/Functional/DagInstancesTest::testCreateDagInstance()`):

```http
POST /create_dag_dtos HTTP/1.1
Content-Type: application/json

{"dagId": "Proxima\\JobQueue\\Tests\\Dags\\Etl"}
```

Response: `201 Created`, `Content-Type: application/ld+json; charset=utf-8`:

```json
{
  "@context": "/contexts/CreateDagDto",
  "@id": "/create_dag_dtos/1",
  "@type": "CreateDagDto",
  "id": 1,
  "dagId": "Proxima\\JobQueue\\Tests\\Dags\\Etl"
}
```

The test also asserts `@id` matches `~^/create_dag_dtos/\d+$~` and that `CreateDagDto` matches its JSON schema.

Because `makePersistentDagInstance()` returns an existing `DagInstance` when `dagId` is already present, repeated POSTs for the same `dagId` are idempotent with respect to stored instances (the ID of the existing row is returned). The `dagId` must name a loadable class; `DagInstanceManager::createDagInstance()` reflects on it with `new \ReflectionClass($className)` to inspect attributes.

## `GET /create_dag_dtos/{id}`

Declared as an item operation on `CreateDagDto`. No test covers it; no custom item data provider is registered for this DTO.

## Error handling and authentication

- No security bundle, firewall, or access control is configured in `src/` or `tests/Functional/config/`. Authentication is the host application's responsibility.
- No custom exception listeners or validation constraints are defined in `src/`. API Platform handles serialization and HTTP error conversion; invalid or non-existent `dagId` values reach `ReflectionClass` in `DagInstanceManager` and are not pre-validated.
- Creating a `DagRun` or dispatching `DagRunTrigger` is **not** exposed over HTTP; both are performed in PHP via `DagManager` and the Messenger bus.

## OpenAPI / Swagger

`tests/Functional/config/api_platform.yaml` enables Swagger v3 (`swagger: { versions: [3] }`) with title `Hello API Platform` and version `1.0.0`, so API Platform exposes its standard documentation endpoints when the host application mounts them.
