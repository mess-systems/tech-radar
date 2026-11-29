# OpenChoreo

| Category | Ring | Kind |
|---|---|---|
| [`sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

A Kubernetes platform with a portal based on [Backstage](backstage.md). It has been a [CNCF Sandbox](https://www.cncf.io/projects/openchoreo/) project since 6 January 2026. Official site: [openchoreo.dev](https://openchoreo.dev/).

## Why mess.systems uses it

Assess, not adopted as a whole. The useful part is the ideas about abstractions; the platform itself is not something to take in full. The rationale is in the post [Backstage это интересный проект. Свой такой же портал я писать не буду](https://mess.systems/ru/blog/backstage-compose/).

## Alternatives considered

Upstream [Backstage](backstage.md) as a thin portal: Trial. [Red Hat Developer Hub](redhat-developer-hub.md) community build and [IDPBuilder](idpbuilder.md): Assess. Writing our own portal: [Hold](custom-portal-like-backstage.md). Other open projects in this area are mostly orchestrators or PaaS that sit under a portal, not instead of one.

## Where it applies

- [Backstage это интересный проект. Свой такой же портал я писать не буду](https://mess.systems/ru/blog/backstage-compose/)
- [Domain codes: `sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
|   |   |

## Review trigger

After looking at its abstractions next to the Backstage trial: stay on Assess, or change the ring if the evaluation says otherwise. Do not adopt the platform as a whole on this card alone.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-11-29 | Assess | Initial entry, from the Backstage compose post. |
