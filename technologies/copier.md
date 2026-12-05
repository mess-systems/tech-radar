# Copier

| Category | Ring | Kind |
|---|---|---|
| [`sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Product |

## What it is

Open-source (MIT) library and command line tool that renders a project from a template kept in Git and later updates it with `copier update`. Updating needs a `.copier-answers.yml` file, a template versioned with Git tags and a project in Git; Copier can also be applied over an existing project. Version checked on 2026-12-05: 9.19.1. Official documentation: [copier.readthedocs.io](https://copier.readthedocs.io/en/stable/).

## Why mess.systems uses it

Skeleton layer of the [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) blueprint: `copier copy` starts a project with the whole pipeline, `copier update` brings later template changes as a diff while local edits stay.

Trial: used in the reference implementation of the blueprint, not yet in a project that takes updates from it.

## Alternatives considered

A GitHub template repository (later template changes cannot be merged because histories are unrelated), cruft (Cookiecutter based), Backstage Software Templates (create components, no documented update flow), git subtree (heavy vendoring with manual pulls).

## Where it applies

- [Capability codes: `delivery`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`delivery`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) |

## Review trigger

A breaking change in `copier update`, a template that needs tasks or migrations (Copier then asks for trust), or a second template language in the organisation.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-12-05 | Trial | Initial entry with the `adlc-app-pipeline` blueprint. |
