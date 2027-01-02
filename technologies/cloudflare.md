# Cloudflare

| Category | Ring | Kind |
|---|---|---|
| [`net`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Product |

## What it is

Hosted DNS, CDN and reverse proxy service. Cloudflare also provides automatic DDoS detection and mitigation. Official sites: [how Cloudflare works](https://developers.cloudflare.com/fundamentals/concepts/how-cloudflare-works/), [Cloudflare DDoS protection](https://developers.cloudflare.com/ddos-protection/).

## Why mess.systems uses it

Public entry for the B2C AI platform: TLS, DDoS protection and routing to services. Trial is limited to the public surfaces of this blueprint.

## Alternatives considered

Self-hosted [Traefik](traefik.md) as a reverse proxy. Cloudflare is proposed because the blueprint places the public parts of the platform on Cloudflare.

## Where it applies

- [Public names](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#32-grammar-b-public)
- [TLS](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#7-tls)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`ingress`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |

## Review trigger

A change to Cloudflare service terms or DDoS protection, or an assessment after the closed pilot.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Trial | Initial entry for the b2c-ai-platform blueprint. |
