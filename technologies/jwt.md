# JSON Web Token (JWT)

| Category | Ring | Kind |
|---|---|---|
| [`iam`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Adopt](../README.md#rings) | Specification |

## What it is

Compact, URL-safe means of representing claims transferred between two parties. Verification keys can be represented as JSON Web Keys or a JSON Web Key Set (JWKS), defined in [RFC 7517](https://www.rfc-editor.org/rfc/rfc7517). Official specification: [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519).

## Why mess.systems uses it

Access tokens used by clients of the B2C AI platform. [agentgateway](agentgateway.md) checks the issuer, audience and signature using JWKS. The naming standard also uses JWT roles for authentication to the secrets manager.

## Alternatives considered

Gateway virtual keys, which are an open alternative for client access, or tokens checked by contacting the issuer on every request.

## Where it applies

- [IdP objects](https://github.com/mess-systems/naming-standard/blob/main/04-identity-conventions.md#6-idp-objects)
- [API gateways](https://github.com/mess-systems/naming-standard/blob/main/08-operations-objects.md#5-api-gateways)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`sso`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains), [`gateway`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |

## Review trigger

A decision to issue gateway virtual keys to users, or a change to JWT security recommendations.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Adopt | Initial entry for the b2c-ai-platform blueprint. |
