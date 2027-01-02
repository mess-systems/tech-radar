# Okta

| Category | Ring | Kind |
|---|---|---|
| [`iam`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

Identity service whose identity solutions are based on OAuth 2.0 and OpenID Connect. Official site: [Okta OAuth 2.0 and OpenID Connect overview](https://developer.okta.com/docs/concepts/oauth-openid/).

## Why mess.systems uses it

Example of an external organisation identity provider that users of the B2C AI platform can sign in through. [Keycloak](keycloak.md) remains the identity provider of the platform.

## Alternatives considered

Other external identity providers, such as [Microsoft Entra ID](microsoft-entra-id.md) or Keycloak operated by the organisation.

## Where it applies

- [IdP objects](https://github.com/mess-systems/naming-standard/blob/main/04-identity-conventions.md#6-idp-objects)
- [Sign-in and tenants](https://github.com/mess-systems/naming-standard/blob/main/07-deployment-and-tenants.md#31-sign-in-and-tenants)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`b2b`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |

## Review trigger

The first organisation that needs to connect Okta, or a decision on corporate identity federation.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Assess | Initial entry for the b2c-ai-platform blueprint. |
