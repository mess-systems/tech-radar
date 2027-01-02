# Inngest

| Category | Ring | Kind |
|---|---|---|
| [`data`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Hold](../README.md#rings) | Product |

## What it is

Event-driven platform for durable functions that handles retries, scheduling and coordination of multi-step workflows ([Inngest repository](https://github.com/inngest/inngest)). Official site: [Inngest documentation](https://www.inngest.com/docs). The server is under the [Server Side Public License 1.0](https://github.com/inngest/inngest/blob/main/LICENSE.md), which is not an open-source license, with an additional Apache-2.0 grant effective on the third anniversary of each release. Latest server release checked on 2027-01-02: [Inngest v1.60.0](https://github.com/inngest/inngest/releases/tag/v1.60.0) (2026-12-24).

## Why mess.systems uses it

Not for new adoption because of the server license. Workflow orchestration uses [Temporal](temporal.md) for the `orchestrate` capability.

## Alternatives considered

[Temporal](temporal.md) (MIT) and [DBOS Transact](dbos.md) (MIT). [Restate](restate.md) is another Hold entry for licensing reasons.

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
