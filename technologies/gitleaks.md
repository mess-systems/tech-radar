# gitleaks

| Category | Ring | Kind |
|---|---|---|
| [`sec`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Product |

## What it is

Open-source (MIT) tool that detects secrets such as passwords, API keys and tokens in Git history, in directories and on standard input. Version checked on 2026-12-05: 8.30.1. Official repository: [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks).

## Why mess.systems uses it

First step of the reusable workflow in the [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) blueprint: a directory scan and a history scan, so a secret is stopped before the default branch.

Trial: used in the reference implementation of the blueprint, not yet in a project that takes updates from it.

## Alternatives considered

Other secret scanners (not compared in depth); the platform's own secret scanning where available.

## Where it applies

- [Capability codes: `scan`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`scan`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) |

## Review trigger

A licence change, a missed secret class, or the choice of another scanner for the organisation.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-12-05 | Trial | Initial entry with the `adlc-app-pipeline` blueprint. |
