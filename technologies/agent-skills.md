# Agent Skills

| Category | Ring | Kind |
|---|---|---|
| [`adlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Specification |

## What it is

Open format for packaging procedures that an agent loads when a task fits: a directory with a required `SKILL.md` (metadata and instructions) and optional `scripts/`, `references/` and `assets/` folders. Official specification: [agentskills.io](https://agentskills.io/specification).

## Why mess.systems uses it

Carries the level 2 lessons of the [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) blueprint, such as the end-to-end testing skill and the implement-change skill, so a procedure can be read by any agent that supports the format. A check validates names, descriptions and references of the skills.

Trial: used in the reference implementation of the blueprint, not yet in a project that takes updates from it.

## Alternatives considered

Long instructions in AGENTS.md, a prompt per task, product-specific command files.

## Where it applies

- [Capability codes: `skills`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`skills`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) |

## Review trigger

A change of the specification, or a skills registry decision on the radar that supersedes the folder layout.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-12-05 | Trial | Initial entry with the `adlc-app-pipeline` blueprint. |
