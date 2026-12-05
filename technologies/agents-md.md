# AGENTS.md

| Category | Ring | Kind |
|---|---|---|
| [`adlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Specification |

## What it is

Open format for guiding coding agents: a Markdown file in the repository that carries the setup commands, code style and rules an agent needs, described on its site as a README for agents. Official site: [agents.md](https://agents.md/).

## Why mess.systems uses it

Every project made with the [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) blueprint starts with one: commands, language rule, test rules and the guard files. A line enters it only when the lesson is needed in nearly every task and no check or skill rule can carry it.

Trial: used in the reference implementation of the blueprint, not yet in a project that takes updates from it.

## Alternatives considered

Agent-specific instruction files for one product, a long prompt per task.

## Where it applies

- [Capability codes: `skills`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`skills`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) |

## Review trigger

A change of the format, or a coding agent in use that does not read the file.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-12-05 | Trial | Initial entry with the `adlc-app-pipeline` blueprint. |
