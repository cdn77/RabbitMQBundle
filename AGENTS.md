# AGENTS.md

A Symfony bundle integrating RabbitMQ through BunnyPHP 0.5 (the synchronous `Bunny\Client`):
consuming, producing and topology setup.

## Commands

```bash
vendor/bin/phpunit                                                          # all tests
vendor/bin/phpunit tests/ConsumerRunnerTest.php --filter testMaxMessagesLimit  # single test
vendor/bin/phpstan                                                          # level max
vendor/bin/phpcs -q --no-colors                                             # style check (phpcbf to fix)
vendor/bin/infection --threads=$(nproc)                                     # mutation testing
vendor/bin/composer-dependency-analyser
composer normalize
```

Integration tests (`#[Group('Integration')]`) need RabbitMQ: `tests/docker-compose.yaml`.

## Map

- `src/RabbitMQ/BunnyConnection.php` — owns the Bunny client; connects lazily and caches one regular and one transactional channel (contract in `src/RabbitMQ/Connection.php`)
- `src/RabbitMQ/Operation/` — publish (single / transactional batch), ack, reject, get
- `src/ConsumerRunner.php` — sets QoS, then loops `Client::run($maxSeconds)` until the `maxMessages` / `maxSeconds` limit is hit
- `src/SetupAction.php` — declares exchanges, queues and bindings from `src/Configuration/Topology.php`
- `src/Configuration/` — DSN parsing and connection settings; `src/DependencyInjection/` — YAML schema, extension, consumer auto-registration (tag `rabbitmq.consumer`)
- `src/Console/` — `rabbitmq:setup`, `rabbitmq:consumer:run <name>`, `debug:rabbitmq:consumers`

## Docs

User-facing: [Installation](docs/Installation.md), [Setup](docs/Setup.md) (config schema),
[Consuming](docs/Consuming.md), [Producing](docs/Producing.md).

## Rules

- Bunny 0.5's API is typed for both its sync and async clients, so a call may claim to return a
  `PromiseInterface`. Check the actual type and throw `gotInvalidType()`, as `BunnyConnection` and
  `GetOperation` do, instead of suppressing it in PHPStan.
- Check the reply frame of every protocol method that has one (`Method*OkFrame`) and raise one of the
  bundle's exceptions, all of which implement `Exception\Exception`. `SetupAction` and
  `ConsumerRunner` show the pattern: `ConfigurationFailed::cannotDeclare*()` and `invalidPrefetchValues()`.
- Connection settings: a DSN query parameter (`heartbeat`, `connection_timeout`, `read_write_timeout`)
  wins over the YAML key of the same name. Defaults live in `Configuration\Connection` (60 / 3 / 5 s).
- A consumer with neither `maxMessages` nor `maxSeconds` runs forever. `maxMessages` stops the client
  from inside the delivery callback (`$client->stop()`).
- `handleAll()` publishes inside a transaction, rolls back on any error and rethrows it as
  `OperationFailed`.
- Enums use `myclabs/php-enum`, not native enums.
- Don't add `phpstan-baseline.neon` entries without justification.
- When behaviour changes, update the matching section of `docs/` along with the code.
