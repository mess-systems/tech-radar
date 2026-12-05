# OpenSpec

| Category | Ring | Kind |
|---|---|---|
| [`adlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Product |

## What it is

Open-source (MIT) specification workflow for coding agents: a change is a folder with a proposal, a design, tasks and a spec whose requirements carry WHEN and THEN scenarios, and the cycle runs from explore and propose to apply and archive. Version checked on 2026-12-05: 2.3.0. Official repository: [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec); documentation: [openspec.dev](https://openspec.dev/docs/quickstart).

## Why mess.systems uses it

Step 2 and step 3 of the [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) flow: the change folder and the acceptance scenarios that the agent works against and that a check validates.

Trial: used in the reference implementation of the blueprint, not yet in a project that takes updates from it.

## Alternatives considered

Plain requirement documents without scenarios, issue text only, other spec-driven tools (not compared in depth).

## Where it applies

- [Capability codes: `delivery`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`delivery`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) |

## Review trigger

A change of the folder layout or of the scenario format, a licence change, or a project that needs a different approval model.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-12-05 | Trial | Initial entry with the `adlc-app-pipeline` blueprint. |
