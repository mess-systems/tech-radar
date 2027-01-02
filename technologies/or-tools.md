# Google OR-Tools

| Category | Ring | Kind |
|---|---|---|
| [`adlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

Google OR-Tools is an open-source suite for combinatorial optimisation. It includes the CP-SAT constraint programming solver and has interfaces for Python, C# and Java.

Official site and documentation: [Google OR-Tools](https://developers.google.com/optimization/) and [CP-SAT solver guide](https://developers.google.com/optimization/cp/cp_solver). Repository: [OR-Tools on GitHub](https://github.com/google/or-tools). License: [Apache-2.0](https://github.com/google/or-tools/blob/main/LICENSE).

## Why mess.systems uses it

Candidate for suggesting how to assign tasks to agent slots, models and reviewers in mess.systems Work coordination, the process that distributes tasks among AI agents and tracks their execution and review. A CP-SAT model would express reviewer independence, dependencies between tasks and limits on work in progress. Task durations would come from the agent team's Parquet event log analysed with [DuckDB](duckdb.md); the coordinator could compare the resulting assignments using live metrics in [Prometheus](prometheus.md) and [Grafana](grafana.md).

Assess: the value of optimisation for a small agent team depends on having duration data and has not been measured yet.

## Alternatives considered

Manual assignment by the coordinator and simple ordering rules, such as first come, first served. These remain sufficient while the number of tasks and constraints is small.

## Where it applies

- [Domain codes: `adlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains)
- [Capability code: `delivery`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`delivery`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | none yet |

## Review trigger

Enough duration data to define and compare assignment models, or a need to assign work under constraints that simple rules cannot satisfy.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Assess | Initial entry for evaluating constrained assignment of agent work. |
