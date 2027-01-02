# Absurd

| Category | Ring | Kind |
|---|---|---|
| [`data`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Hold](../README.md#rings) | Product |

## What it is

Open-source durable execution system that uses only [PostgreSQL](postgresql.md) and needs no additional services ([Absurd repository](https://github.com/earendil-works/absurd), [Apache-2.0 license](https://github.com/earendil-works/absurd/blob/main/LICENSE)). It provides scheduling and retries, with TypeScript and Python SDKs. Official site: [Absurd documentation](https://earendil-works.github.io/absurd/). Latest release checked on 2027-01-02: [Absurd 0.5.1](https://github.com/earendil-works/absurd/releases/tag/0.5.1) (2026-10-20).

## Why mess.systems uses it

Watch: young project, no new adoption yet; re-evaluate later. The radar has no separate watch ring, so this entry is on Hold. The project describes itself as an experiment in durability.

## Alternatives considered

[Temporal](temporal.md) is the default for work coordination. [DBOS Transact](dbos.md) is the PostgreSQL-based fallback under evaluation.

## Where it applies

- [Capability codes: `orchestrate`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`orchestrate`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | none yet |

## Review trigger

A stable 1.0 release, evidence of wider adoption, or a later review of PostgreSQL-based workflow engines.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Hold | Initial entry; watch the project and re-evaluate later. |
