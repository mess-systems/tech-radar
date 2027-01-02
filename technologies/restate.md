# Restate

| Category | Ring | Kind |
|---|---|---|
| [`data`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Hold](../README.md#rings) | Product |

## What it is

Durable execution platform for workflows, services and stateful applications ([Restate repository](https://github.com/restatedev/restate)). Official site: [restate.dev](https://restate.dev/). The server is under the [Business Source License 1.1](https://github.com/restatedev/restate/blob/main/LICENSE), which is not an open-source license; each version changes to Apache-2.0 four years after its release. The [TypeScript SDK](https://github.com/restatedev/sdk-typescript) and [Python SDK](https://github.com/restatedev/sdk-python) are under the MIT license ([TypeScript SDK license](https://github.com/restatedev/sdk-typescript/blob/main/LICENSE), [Python SDK license](https://github.com/restatedev/sdk-python/blob/main/LICENSE)). Latest server release checked on 2027-01-02: [Restate v1.8.2](https://github.com/restatedev/restate/releases/tag/v1.8.2) (2026-12-17).

## Why mess.systems uses it

Not for new adoption because of the server license. Workflow orchestration uses [Temporal](temporal.md) for the `orchestrate` capability.

## Alternatives considered

[Temporal](temporal.md) (MIT) and [DBOS Transact](dbos.md) (MIT). [Inngest](inngest.md) is another Hold entry for licensing reasons.

## Where it applies

- [Capability codes: `orchestrate`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`orchestrate`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | none yet |

## Review trigger

The server moves to an open-source license for newly released versions.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Hold | Initial entry on Hold because the server license is not open source. |
