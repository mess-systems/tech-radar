# Backstage

| Category | Ring | Kind |
|---|---|---|
| [`sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Product |

## What it is

An open platform for building developer portals. You assemble your own TypeScript and React application with `@backstage/create-app`, and that application is yours to build, image, and upgrade. It already includes a Software Catalog, Software Templates (Scaffolder in the code), TechDocs, search, a permission model, and MCP Actions. Licensed under Apache License 2.0. Accepted into the [CNCF](https://www.cncf.io/projects/backstage/) on 8 September 2020, Incubating since 15 March 2022, and not Graduated. Official site: [backstage.io](https://backstage.io/).

## Why mess.systems uses it

Trial as a thin portal over our own services: it should show and launch those services, not become another engine or a single point of failure. The rationale is in the post [Backstage это интересный проект. Свой такой же портал я писать не буду](https://mess.systems/ru/blog/backstage-compose/).

The real cost is monthly upkeep. The [versioning policy](https://backstage.io/docs/overview/versioning-policy/) ships a main line every month (the Tuesday before the third Wednesday) and a next line every week. The umbrella release version does not follow semver: a minor release can include breaking changes. [v1.57.0](https://github.com/backstage/backstage/releases/tag/v1.57.0) alone had twelve sections marked BREAKING. On 2026-11-27, [v1.57.4](https://github.com/backstage/backstage/releases/tag/v1.57.4), [v1.56.7](https://github.com/backstage/backstage/releases/tag/v1.56.7) and [v1.54.13](https://github.com/backstage/backstage/releases/tag/v1.54.13) came out together, including security fixes.

The [Frontend System](https://backstage.io/docs/frontend-system/) reached 1.0 in v1.57.0. Plugins are written in TypeScript, so our own TypeScript should stay minimal: [skills-registry](https://github.com/mess-systems/skills-registry) should publish `catalog-info.yaml` and `AiResource` entities from CI, and Backstage should read them as Locations. `AiResource` is still alpha (`AiResourceEntityV1alpha1`, since v1.54.0); the registry remains the source of truth. [MCP Actions Backend](https://backstage.io/docs/ai/) exposes catalog, templates, and search to agents.

The trial is time-boxed to four to six weeks. The main metric is the hours spent on one minor upgrade.

## Alternatives considered

Writing our own portal like Backstage: [Hold](custom-portal-like-backstage.md). Running Backstage only for a skills catalog: [Hold](backstage-skills-catalog.md). [Red Hat Developer Hub](redhat-developer-hub.md) community build, [OpenChoreo](openchoreo.md), and [IDPBuilder](idpbuilder.md) from CNOE: Assess, not adopted as a whole.

## Where it applies

- [Backstage это интересный проект. Свой такой же портал я писать не буду](https://mess.systems/ru/blog/backstage-compose/)
- [Domain codes: `sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
|   |   |

## Review trigger

After the four-to-six-week trial, using the hours spent on one minor upgrade: move to Adopt, stay on Trial, or move to Hold. If upgrades are expensive and the value is low, move to Hold and leave the services on their own light interfaces.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-11-29 | Trial | Initial entry, from the Backstage compose post. |
