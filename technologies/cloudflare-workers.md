# Cloudflare Workers

| Category | Ring | Kind |
|---|---|---|
| [`infra`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

Serverless platform for building and deploying applications across the Cloudflare network. Official site: [Cloudflare Workers documentation](https://developers.cloudflare.com/workers/).

## Why mess.systems uses it

Candidate for hosting the platform service of the B2C AI platform, which connects accounts, usage accounting, entitlements and billing. The deployment location is not decided.

## Alternatives considered

A separate service running next to [agentgateway](agentgateway.md). Compare the platform limits and the connection to internal services before deciding.

## Where it applies

- [Public names](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#32-grammar-b-public)
- [Capability code: `compute`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`compute`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |

## Review trigger

A decision on where the public parts and the platform service run.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Assess | Initial entry for the b2c-ai-platform blueprint. |
