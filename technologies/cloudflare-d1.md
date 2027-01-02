# Cloudflare D1

| Category | Ring | Kind |
|---|---|---|
| [`data`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

Managed serverless SQL database from Cloudflare with SQLite SQL semantics, accessible from Workers and through an HTTP API. Official site: [Cloudflare D1 documentation](https://developers.cloudflare.com/d1/).

## Why mess.systems uses it

Alternative storage for the usage ledger and entitlements of the public part of the B2C AI platform.

## Alternatives considered

[PostgreSQL](postgresql.md) next to the gateway, which is the proposed storage in the blueprint.

## Where it applies

- [Capability code: `sql`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`sql`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |

## Review trigger

A decision on where the usage ledger and entitlements are stored.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Assess | Initial entry for the b2c-ai-platform blueprint. |
