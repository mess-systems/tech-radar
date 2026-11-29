# Custom portal like Backstage

| Category | Ring | Kind |
|---|---|---|
| [`sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Hold](../README.md#rings) | Approach |

## What it is

The option of writing our own developer portal like [Backstage](backstage.md). This is a decision, not a product.

## Why mess.systems uses it

Hold: no new work should start a portal of our own. Writing one would mean repeating the Software Catalog, Software Templates, TechDocs, search, a permission model, and MCP Actions, which already exist in Backstage under Apache License 2.0. No other open full catalog portal was found besides Backstage and distributions built on it; other open projects in this area are mostly orchestrators or PaaS that sit under a portal, not instead of one. The rationale is in the post [Backstage это интересный проект. Свой такой же портал я писать не буду](https://mess.systems/ru/blog/backstage-compose/).

## Alternatives considered

Upstream [Backstage](backstage.md) as a thin portal over our own services: Trial. [Red Hat Developer Hub](redhat-developer-hub.md) community build, [OpenChoreo](openchoreo.md), and [IDPBuilder](idpbuilder.md): Assess.

## Where it applies

- [Backstage это интересный проект. Свой такой же портал я писать не буду](https://mess.systems/ru/blog/backstage-compose/)
- [Domain codes: `sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
|   |   |

## Review trigger

If the Backstage trial shows that a thin portal cannot cover the need, or if an open catalog portal appears that is not Backstage or a distribution of it: reopen this decision.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-11-29 | Hold | Initial entry, from the Backstage compose post. |
