# Backstage only for a skills catalog

| Category | Ring | Kind |
|---|---|---|
| [`sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Hold](../README.md#rings) | Approach |

## What it is

The option of running [Backstage](backstage.md) only to display a skills catalog. This is a decision, not a product.

## Why mess.systems uses it

Hold: a skills catalog alone is not enough to justify Backstage. The monthly upgrade cost would be paid, and little would be gained. [skills-registry](https://github.com/mess-systems/skills-registry) remains the source of truth; if Backstage is used, it should read `catalog-info.yaml` and `AiResource` entities generated in CI, and it must not become the system of record. The rationale is in the post [Backstage это интересный проект. Свой такой же портал я писать не буду](https://mess.systems/ru/blog/backstage-compose/).

Backstage as a developer portal is justified when several teams need a catalog of service owners, golden paths for new applications, and one entry point for people and agents. That case is covered by the [Backstage](backstage.md) Trial card, not by this one.

## Alternatives considered

[Backstage](backstage.md) as a thin portal when that multi-team need is real: Trial. Writing our own portal: [Hold](custom-portal-like-backstage.md).

## Where it applies

- [Backstage это интересный проект. Свой такой же портал я писать не буду](https://mess.systems/ru/blog/backstage-compose/)
- [skills-registry](https://github.com/mess-systems/skills-registry)
- [Domain codes: `sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
|   |   |

## Review trigger

If the need grows beyond a skills catalog to a catalog of owners, golden paths, and a shared entry point for people and agents: use the Backstage Trial card, and do not lift this Hold by itself.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-11-29 | Hold | Initial entry, from the Backstage compose post. |
