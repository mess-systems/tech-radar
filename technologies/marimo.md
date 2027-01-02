# marimo

| Category | Ring | Kind |
|---|---|---|
| [`data`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

marimo is an open-source reactive Python notebook. When a cell or an interface element changes, dependent cells run again automatically. Notebooks are stored as plain Python files.

Official site: [marimo](https://marimo.io/). Documentation: [marimo documentation](https://docs.marimo.io/) and [marimo SQL guide](https://docs.marimo.io/guides/working_with_data/sql/). Repository: [marimo on GitHub](https://github.com/marimo-team/marimo). License: [Apache-2.0](https://github.com/marimo-team/marimo/blob/main/LICENSE).

## Why mess.systems uses it

Candidate for interactive analysis of the quantitative model of mess.systems Work coordination, the process that distributes tasks among AI agents and tracks their execution and review. Notebooks would query the agent team's Parquet event log with [DuckDB](duckdb.md) and bring together analyses from [PM4Py](pm4py.md) and [SimPy](simpy.md). Storing notebooks as Python files lets them be reviewed in Git. Regular live monitoring remains in [Grafana](grafana.md), with metrics from [Prometheus](prometheus.md).

Assess: the chosen analysis tools are proposed but not yet in use.

## Alternatives considered

Plain Python scripts, which are also easy to review in Git but are less convenient for interactive exploration. [Apache Superset](superset.md) and [Grafana](grafana.md) serve shared dashboards.

## Where it applies

- [Domain codes: `data`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains)
- [Capability code: `bi`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`bi`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | none yet |

## Review trigger

The first interactive analysis of the Work coordination event log, or a change in the upstream license or maintenance.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Assess | Initial entry for evaluating interactive, version-controlled analysis notebooks. |
