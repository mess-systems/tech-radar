# DBOS Transact

| Category | Ring | Kind |
|---|---|---|
| [`data`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

Open-source library for [durable workflows on top of PostgreSQL](https://github.com/dbos-inc/dbos-transact-ts#what-is-dbos). It runs inside the application and needs no separate workflow server. Official site: [DBOS documentation](https://docs.dbos.dev/).

| Library | License | Latest release checked on 2027-01-02 |
|---|---|---|
| [DBOS Transact for TypeScript](https://github.com/dbos-inc/dbos-transact-ts) | [MIT](https://github.com/dbos-inc/dbos-transact-ts/blob/main/LICENSE) | [v5.9](https://github.com/dbos-inc/dbos-transact-ts/releases/tag/v5.9) (2026-12-18) |
| [DBOS Transact for Python](https://github.com/dbos-inc/dbos-transact-py) | [MIT](https://github.com/dbos-inc/dbos-transact-py/blob/main/LICENSE) | [3.9.0](https://github.com/dbos-inc/dbos-transact-py/releases/tag/3.9.0) (2026-12-18) |

## Why mess.systems uses it

Not in use for this purpose. It is the fallback candidate for the work-coordination protocol if the [determinism and versioning requirements of Temporal](https://docs.temporal.io/develop/typescript/workflows/versioning) prove too heavy. It would reuse the existing [PostgreSQL](postgresql.md) standard.

## Alternatives considered

[Temporal](temporal.md) is the default for work coordination. [Absurd](absurd.md) is a younger PostgreSQL-only alternative.

## Where it applies

- [Capability codes: `orchestrate`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`orchestrate`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | none yet |

## Review trigger

Results of the Temporal evaluation for work coordination, a decision to run a limited DBOS trial, or a license or maintenance change upstream.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Assess | Initial entry as the fallback candidate for work coordination. |
