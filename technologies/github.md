# GitHub

| Category | Ring | Kind |
|---|---|---|
| [`iam`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Product |

## What it is

Hosted platform for software development and Git repositories. Users can authorize OAuth apps to access their GitHub accounts. Official site: [GitHub documentation on authorizing OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps).

## Why mess.systems uses it

External sign-in option for accounts of the B2C AI platform, brokered by [Keycloak](keycloak.md), alongside passkeys.

## Alternatives considered

Passkeys through [WebAuthn](webauthn.md), or federation with an organisation identity provider.

## Where it applies

- [IdP objects](https://github.com/mess-systems/naming-standard/blob/main/04-identity-conventions.md#6-idp-objects)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`sso`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |

## Review trigger

A change to GitHub OAuth apps, or a review of sign-in methods after the closed pilot.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Trial | Initial entry for the b2c-ai-platform blueprint. |
