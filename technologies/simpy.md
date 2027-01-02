# SimPy

| Category | Ring | Kind |
|---|---|---|
| [`adlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

SimPy is an open-source process-based discrete-event simulation framework for Python. It represents active components as processes and provides shared resources to model limited capacity.

Official site and documentation: [SimPy documentation](https://simpy.readthedocs.io/en/stable/). Repository: [SimPy on GitLab](https://gitlab.com/team-simpy/simpy/). License: [MIT](https://gitlab.com/team-simpy/simpy/-/blob/master/LICENSE.rst).

## Why mess.systems uses it

Candidate for testing changes to coordination rules before trying them on the agent team. Work coordination is the mess.systems process that distributes tasks among AI agents and tracks their execution and review. A simulation would model agents and reviewers as shared resources and compare work-in-progress limits and review capacity, using durations calculated with [DuckDB](duckdb.md) from the agent team's Parquet event log. Simulation results would be compared with live metrics from [Prometheus](prometheus.md) shown in [Grafana](grafana.md).

Assess: a useful simulation needs measured durations and arrivals, which have not yet been collected into a baseline.

## Alternatives considered

Trying each change directly on the team, or a custom simulation script. Direct changes mix the effect of the change with other variation; a custom script would need to implement its own event scheduling.

## Where it applies

- [Domain codes: `adlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
|   | none yet |

## Review trigger

Availability of baseline durations and arrival data, or a change in the upstream license or maintenance.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Assess | Initial entry for evaluating simulation of Work coordination rules. |
