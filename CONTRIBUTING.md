# Contributing

## Workflow

1. Install dependencies with `composer install` and initialize the test database as described in the [Development guide](docs/development.md#running-the-tests).
2. Make changes under `src/` and add or update tests under `tests/`. Keep the functional test kernel (`tests/Functional/`) and fixture DAGs (`tests/Dags/`) aligned with any behavioral change.
3. Run the full suite locally: `./vendor/bin/phpunit tests` (or `make test` in the Docker environment).
4. On push, CI checks line coverage of changed `src/` files against a 90% threshold. Ensure new `src/` code is covered by tests.

## Documentation

This repository's documentation is implementation-driven: update the relevant files in `docs/` and `README.md` whenever behavior, entities, attributes, API operations, or configuration change. See the [Documentation index](docs/index.md).

## Scope and licensing

The project is MIT licensed (`composer.json`); contributions are accepted under the same license. There is no CODE_OF_CONDUCT or CONTRIBUTING policy beyond this file.
