# Cloudflare Turnstile

| Category | Ring | Kind |
|---|---|---|
| [`iam`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

CAPTCHA alternative from Cloudflare that verifies that a visitor is human, using adaptive challenges. Official site: [Cloudflare Turnstile documentation](https://developers.cloudflare.com/turnstile/).

## Why mess.systems uses it

Candidate check for public self-registration in the B2C AI platform. The closed pilot uses invitations or an allowlist.

## Alternatives considered

Invitations only, and email confirmation, together with rate limits at the gateway.

## Where it applies

- [Sign-in and tenants](https://github.com/mess-systems/naming-standard/blob/main/07-deployment-and-tenants.md#31-sign-in-and-tenants)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`sso`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |

## Review trigger

A decision on protection for public registration.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Assess | Initial entry for the b2c-ai-platform blueprint. |
