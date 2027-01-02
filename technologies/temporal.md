# Temporal

| Category | Ring | Kind |
|---|---|---|
| [`data`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Adopt](../README.md#rings) | Product |

## What it is

Self-hostable open-source durable execution platform for long-running workflows ([Temporal server](https://github.com/temporalio/temporal), [MIT license](https://github.com/temporalio/temporal/blob/main/LICENSE)). Official site: [temporal.io](https://temporal.io/). Latest server release checked on 2027-01-02: [Temporal v1.33.0](https://github.com/temporalio/temporal/releases/tag/v1.33.0) (2026-12-17).

| SDK | License | Latest release checked on 2027-01-02 |
|---|---|---|
| [Temporal TypeScript SDK](https://github.com/temporalio/sdk-typescript) | [MIT](https://github.com/temporalio/sdk-typescript/blob/main/LICENSE) | [v1.28.0](https://github.com/temporalio/sdk-typescript/releases/tag/v1.28.0) (2026-12-09) |
| [Temporal Python SDK](https://github.com/temporalio/sdk-python) | [MIT](https://github.com/temporalio/sdk-python/blob/main/LICENSE) | [1.38.0](https://github.com/temporalio/sdk-python/releases/tag/1.38.0) (2026-12-09) |

Workflows receive human decisions through [Signals and Updates](https://docs.temporal.io/develop/typescript/workflows/message-passing), wait with [durable timers](https://docs.temporal.io/develop/typescript/workflows/timers), and expose their state through Queries. The [Temporal Web UI](https://docs.temporal.io/web-ui) shows the history of each workflow. Temporal emits [Prometheus-compatible metrics](https://docs.temporal.io/evaluate/features/observability), and the SDKs provide [OpenTelemetry interceptors](https://docs.temporal.io/develop/typescript/platform/observability) for tracing.

## Why mess.systems uses it

Carries workflow orchestration in code; replaces Kestra and is the base for own ITSM.

Chosen as the state-orchestration engine for the mess.systems work-coordination protocol. Each work item is a workflow, with separate states for waiting for a decision and waiting for review, and a way to return work for rework. The board and dashboards are projections of this state, not sources of truth. Temporal is already used in the organisation's lab environment.

Caveat: Temporal requires [deterministic workflow code](https://docs.temporal.io/develop/typescript/workflows/versioning), and changes to running workflows need versioning.

## Alternatives considered

Kestra, Airflow for data only. Chosen for durable workflows in code.

For work coordination: [DBOS Transact](dbos.md) as a fallback library on top of PostgreSQL; [Absurd](absurd.md), a young PostgreSQL-based project to watch; [Restate](restate.md) and [Inngest](inngest.md), whose servers are not under open-source licenses; a custom state machine on [PostgreSQL](postgresql.md).

## Where it applies

- [Capability codes: `orchestrate`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`orchestrate`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | none yet |

## Review trigger

A license or maintenance change upstream, a better fit for the capability, or evidence that deterministic workflows and versioning are too costly for work coordination.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-10-15 | Adopt | Initial entry. |
| 2027-01-02 | Adopt | Chosen as the state-orchestration engine for the work-coordination protocol; added verified upstream facts and alternatives. |
