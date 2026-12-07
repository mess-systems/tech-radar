# OpenFGA

| Category | Ring | Kind |
|---|---|---|
| [`iam`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

Relationship-based access control (ReBAC) authorization engine inspired by Google Zanzibar (Apache-2.0, CNCF incubating). Official site: [openfga.dev](https://openfga.dev/).

## Why mess.systems uses it

Considered as the open-source ReBAC policy decision point for scoped delegation of permissions to AI agents, tool allowlists, and object hierarchies in our own products. It complements [Keycloak](keycloak.md), [Open Policy Agent](opa.md), row-level security, and native ACLs rather than replacing them.

## Alternatives considered

SpiceDB, when strict causal consistency (ZedTokens) is required. [Open Policy Agent](opa.md) (Adopt) stays the engine for attribute- and rule-based policy.

## Where it applies

- Capability codes: none yet

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| none yet | none yet |

## Review trigger

After a successful proof of concept: move to Trial. Without a pilot it stays in Assess.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-11-30 | Assess | Initial entry. |
