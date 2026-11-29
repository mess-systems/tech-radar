# Red Hat Developer Hub (community build)

| Category | Ring | Kind |
|---|---|---|
| [`sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

[Red Hat Developer Hub](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/) (RHDH) is a distribution of [Backstage](backstage.md). The community build is a way not to assemble our own application from scratch with `create-app`. Official documentation: [Red Hat Developer Hub](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/), source repository: [redhat-developer/rhdh](https://github.com/redhat-developer/rhdh).

## Why mess.systems uses it

Assess, not for production use until it moves to Trial or Adopt. During the Backstage trial it should be stood up alongside upstream Backstage to compare whether the community build removes the cost of assembling our own app. The rationale is in the post [Backstage это интересный проект. Свой такой же портал я писать не буду](https://mess.systems/ru/blog/backstage-compose/).

## Alternatives considered

Upstream [Backstage](backstage.md) via `create-app`: Trial. [OpenChoreo](openchoreo.md) and [IDPBuilder](idpbuilder.md): Assess. Writing our own portal: [Hold](custom-portal-like-backstage.md).

## Where it applies

- [Backstage это интересный проект. Свой такой же портал я писать не буду](https://mess.systems/ru/blog/backstage-compose/)
- [Domain codes: `sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
|   |   |

## Review trigger

After the comparison in the Backstage trial: move to Trial if it removes the cost of assembling the app, or leave it on Assess.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-11-29 | Assess | Initial entry, from the Backstage compose post. |
