# PM4Py

| Category | Ring | Kind |
|---|---|---|
| [`data`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

PM4Py is an open-source Python library for process mining. It discovers process models from event logs, checks how well recorded events conform to a process model, and helps analyse process performance.

Official site: [PM4Py](https://processintelligence.solutions/pm4py). Documentation: [PM4Py feature overview](https://processintelligence.solutions/pm4py/features) and [PM4Py API documentation](https://processintelligence.solutions/pm4py/api/). Repository: [PM4Py on GitHub](https://github.com/process-intelligence-solutions/pm4py). License of the open-source version: [AGPL-3.0](https://github.com/process-intelligence-solutions/pm4py/blob/release/LICENSE).

## Why mess.systems uses it

Candidate for finding bottlenecks, deviations and rework loops in the work of a team of AI agents. Work coordination is the mess.systems process that distributes tasks among AI agents and tracks their execution and review. The agent team's event log would be stored in Parquet, prepared and queried with [DuckDB](duckdb.md), and then analysed with PM4Py. Live metrics remain in [Prometheus](prometheus.md) and [Grafana](grafana.md).

Assess: the event log is not yet unified, and PM4Py has not been evaluated on it. The evaluation should also check that the AGPL-3.0 license fits the intended use.

## Alternatives considered

SQL queries in [DuckDB](duckdb.md) can count repeated steps and measure waiting time, but do not by themselves discover process models or check conformance.

## Where it applies

- [Domain codes: `data`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
|   | none yet |

## Review trigger

The first unified event log and its analysis with PM4Py, or a change in the upstream license or maintenance.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Assess | Initial entry for evaluating process mining on the Work coordination event log. |
