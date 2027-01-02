# Mess Harness

| Category | Ring | Kind |
|---|---|---|
| [`ai`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Product |

## What it is

Fork of [DeepSeek Harness](deepseek-harness.md), customised for mess.systems, with the mess.systems look and telemetry switched off unless the user enables it. Official repository: [mess-systems/mess-harness](https://github.com/mess-systems/mess-harness).

## Why mess.systems uses it

First client of the B2C AI platform: a desktop client for Linux. The blueprint describes its sign-in with a mess.systems account through the system browser.

## Alternatives considered

Upstream [DeepSeek Harness](deepseek-harness.md), which does not include the mess.systems customisations.

## Where it applies

- [Sign-in and tenants](https://github.com/mess-systems/naming-standard/blob/main/07-deployment-and-tenants.md#31-sign-in-and-tenants)
- [Capability code: `assistant`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`assistant`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |

## Review trigger

A change in the upstream DeepSeek Harness, or completion of the mess.systems sign-in integration.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Trial | Initial entry for the b2c-ai-platform blueprint. |
