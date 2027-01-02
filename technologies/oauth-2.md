# OAuth 2.0

| Category | Ring | Kind |
|---|---|---|
| [`iam`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Adopt](../README.md#rings) | Specification |

## What it is

Authorization framework that lets a third-party application obtain limited access to an HTTP service. Extensions define [Proof Key for Code Exchange (PKCE)](https://www.rfc-editor.org/rfc/rfc7636), [OAuth for native apps](https://www.rfc-editor.org/rfc/rfc8252) and the [device authorization grant](https://www.rfc-editor.org/rfc/rfc8628). Official specification: [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749).

## Why mess.systems uses it

Basis of [OpenID Connect](oidc.md). The desktop client of the B2C AI platform uses Authorization Code with PKCE in the system browser and returns to a loopback address, following the [OAuth 2.0 security best current practice](https://www.rfc-editor.org/rfc/rfc9700).

## Alternatives considered

Gateway virtual keys can authenticate calls to models, but they do not sign the user in to the platform. The device authorization grant is an alternative sign-in flow for the desktop client.

## Where it applies

- [API gateways](https://github.com/mess-systems/naming-standard/blob/main/08-operations-objects.md#5-api-gateways)
- [IdP objects](https://github.com/mess-systems/naming-standard/blob/main/04-identity-conventions.md#6-idp-objects)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`sso`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |

## Review trigger

A successor specification or a change to the OAuth 2.0 security recommendations.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Adopt | Initial entry for the b2c-ai-platform blueprint. |
