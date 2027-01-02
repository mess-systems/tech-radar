# Git

| Category | Ring | Kind |
|---|---|---|
| [`sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Adopt](../README.md#rings) | Product |

## What it is

Distributed version control system. Official site: [Git](https://git-scm.com/about).

## Why mess.systems uses it

Stores configuration as code, including identity realms and clients, gateway routes and policies in the B2C AI platform, so changes can be rolled back to a previous version.

## Alternatives considered

Manual changes in an administration interface do not keep configuration history in the same place as other code.

## Where it applies

- [Git branches and tags](https://github.com/mess-systems/naming-standard/blob/main/08-operations-objects.md#1-git-branches-and-tags)
- [Object forms](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#5-object-forms)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`git`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |

## Review trigger

A change to the version control system used by mess.systems repositories.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Adopt | Initial entry for the b2c-ai-platform blueprint. |
