# OpenRouter

| Category | Ring | Kind |
|---|---|---|
| [`ai`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Product |

## What it is

Hosted API that gives access to models from many providers through one OpenAI-compatible interface, with per-key limits. Proprietary hosted service. Official site: [openrouter.ai](https://openrouter.ai/); documentation: [OpenRouter quickstart](https://openrouter.ai/docs/quickstart).

## Why mess.systems uses it

Provider behind the model gateway alias `image`, which serves [Nano Banana 3](nano-banana-3.md) for covers. Agents call the alias on [agentgateway](agentgateway.md), not OpenRouter directly.

Trial: used for image generation within this limited scope.

## Alternatives considered

Direct provider APIs, [LiteLLM](litellm.md) (Hold), self-hosted models on [vLLM](vllm.md).

## Where it applies

- [Capability codes: `inference`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`inference`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | none yet |

## Review trigger

A change of pricing, terms or model availability, or a decision to use another provider for image generation.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Trial | Initial entry as the provider behind the gateway alias `image`. |
