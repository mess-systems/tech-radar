# skills-registry

| Category | Ring | Kind |
|---|---|---|
| [`adlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Product |

## What it is

mess.systems registry for company [Agent Skills](agent-skills.md): skills live in Git, change through reviewed pull requests, and are released as signed, immutable versions that agents retrieve through client marketplaces or as MCP Skills behind [agentgateway](agentgateway.md). The command-line tool is `mess-skills`. Code license: [Apache-2.0](https://github.com/mess-systems/skills-registry/blob/main/LICENSE). Latest release checked on 2027-01-02: [v0.2.0](https://github.com/mess-systems/skills-registry/releases/tag/v0.2.0). Official repository: [mess-systems/skills-registry](https://github.com/mess-systems/skills-registry).

## Why mess.systems uses it

Source of truth for company Skills. The company Skills repository is built from its company starter, and its CI runs `mess-skills validate` and `mess-skills report`. The brand Skill `mess-systems-brand` is released from it as a signed version and served to agents through MCP. It is also named as the source of truth for skills on the [Backstage only for a skills catalog](backstage-skills-catalog.md) card.

Trial: it runs the lifecycle of the company Skills repository, and wider use across teams is not decided yet.

## Alternatives considered

[agentregistry](agentregistry.md) (Trial), public catalogs such as skills.sh, and plain Git folders without signing or revocation.

## Where it applies

- [Capability codes: `skills`, `registry`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)
- [skills-registry: the lifecycle of agent skills in a company](https://mess.systems/blog/skills-registry-lifecycle-2026/)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`skills`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains), [`registry`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) (named as a candidate cloud service) |

## Review trigger

Use by more teams or agents, a change of the signing or delivery model, or a decision between skills-registry and agentregistry.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Trial | Initial entry for the company Skills repository and the signed brand Skill. |
