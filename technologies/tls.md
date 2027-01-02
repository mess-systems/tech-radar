# Transport Layer Security (TLS)

| Category | Ring | Kind |
|---|---|---|
| [`iam`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Adopt](../README.md#rings) | Specification |

## What it is

Protocol that protects communication between clients and servers against eavesdropping, tampering and message forgery. Official specification: [RFC 8446, TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446).

## Why mess.systems uses it

Protects all public surfaces of the B2C AI platform. The naming standard requires TLS certificates for internal and public hosts.

## Alternatives considered

No alternative is considered: every public surface requires encrypted transport.

## Where it applies

- [TLS](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#7-tls)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`pki`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |

## Review trigger

A new version of TLS or a deprecation of existing versions or cipher suites.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Adopt | Initial entry for the b2c-ai-platform blueprint. |
