# Renovate

| Category | Ring | Kind |
|---|---|---|
| [`sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Product |

## What it is

Open-source (AGPL-3.0) tool that opens pull requests for outdated dependencies and other versioned references. It can run self-hosted from the command line, a container or a GitHub Action, shares configuration through presets, and has a `copier` manager that reads `.copier-answers.yml` and proposes new template tags. Version checked on 2026-12-05: 45.15.3. Official documentation: [docs.renovatebot.com](https://docs.renovatebot.com/).

## Why mess.systems uses it

Keeps projects current in the [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) blueprint: pull requests for the template tag, the reusable workflow tag and the checks package. The self-hosted open-source CLI is the intended mode; the preset is written from the documentation and has not been run yet.

Trial: configured in the reference implementation of the blueprint, not run yet.

## Alternatives considered

Dependabot (not compared in depth), a weekly warning workflow (kept as the fallback), manual `copier update`.

## Where it applies

- [Capability codes: `delivery`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`delivery`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) |

## Review trigger

The first real run of Renovate against a project with `.copier-answers.yml`, a licence change, or a decision on where self-hosted Renovate runs.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-12-05 | Trial | Initial entry with the `adlc-app-pipeline` blueprint. |
