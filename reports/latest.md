# Model catalog audit

Checked: 2026-12-18T05:38:40.164260+00:00

Listing/pricing audit only; no inference calls, quality ranking, entitlement test or automatic routing changes.

- nous: 415 listed; 1 advertised zero-cost text tokens
- openrouter: 472 listed; 17 advertised zero-cost text tokens

| Config path | Provider | Model | Status |
|---|---|---|---|
| model | nous | openai/gpt-6-astra | listed |
| fallback_providers[0] | xai-oauth | grok-4.7 | subscription-or-local-not-checked |
| fallback_providers[1] | or-vault | nvidia/nemotron-3-ultra-550b-a55b:free | listed |
| fallback_providers[2] | nous | upstage/solar-mini-4-5:free | listed |
| fallback_providers[3] | or-vault | z-ai/glm-5.3:free | listed |
| fallback_providers[4] | copilot | gpt-4.1 | subscription-or-local-not-checked |
| fallback_providers[5] | xai-oauth | grok-4.20-0309-non-reasoning | subscription-or-local-not-checked |
| fallback_providers[6] | custom | qwen3:4b | subscription-or-local-not-checked |
| auxiliary.vision | xai-oauth | grok-4.20-0309-non-reasoning | subscription-or-local-not-checked |
| auxiliary.vision.fallback_chain[0] | or-vault | nvidia/nemotron-3.5-super-vl:free | listed |
| auxiliary.vision.fallback_chain[1] | copilot | gpt-4.1 | subscription-or-local-not-checked |
| auxiliary.vision.fallback_chain[2] | copilot | gpt-4o | subscription-or-local-not-checked |
| auxiliary.compression | nous | upstage/solar-mini-4-5:free | listed |
| auxiliary.compression.fallback_chain[0] | xai-oauth | grok-4.20-0309-non-reasoning | subscription-or-local-not-checked |
| auxiliary.compression.fallback_chain[1] | copilot | gpt-4o-mini | subscription-or-local-not-checked |
| auxiliary.review | nous | upstage/solar-mini-4-5:free | listed |
| auxiliary.review.fallback_chain[0] | xai-oauth | grok-4.7 | subscription-or-local-not-checked |
| auxiliary.review.fallback_chain[1] | copilot | gpt-4.1 | subscription-or-local-not-checked |
| auxiliary.title_generation | nous | upstage/solar-mini-4-5:free | listed |
| auxiliary.title_generation.fallback_chain[0] | xai-oauth | grok-4.20-0309-non-reasoning | subscription-or-local-not-checked |
| auxiliary.title_generation.fallback_chain[1] | copilot | gpt-4o-mini | subscription-or-local-not-checked |
| auxiliary.curator | nous | upstage/solar-mini-4-5:free | listed |
| auxiliary.curator.fallback_chain[0] | xai-oauth | grok-4.20-0309-non-reasoning | subscription-or-local-not-checked |
| auxiliary.curator.fallback_chain[1] | copilot | gpt-4o-mini | subscription-or-local-not-checked |
| auxiliary.background_review | nous | upstage/solar-mini-4-5:free | listed |
| auxiliary.background_review.fallback_chain[0] | xai-oauth | grok-4.20-0309-non-reasoning | subscription-or-local-not-checked |
| auxiliary.background_review.fallback_chain[1] | copilot | gpt-4o-mini | subscription-or-local-not-checked |
| auxiliary.moa_reference | nous | upstage/solar-mini-4-5:free | listed |
| auxiliary.moa_reference.fallback_chain[0] | xai-oauth | grok-4.7 | subscription-or-local-not-checked |
| auxiliary.moa_reference.fallback_chain[1] | copilot | gpt-4.1 | subscription-or-local-not-checked |
| auxiliary.session_search | nous | upstage/solar-mini-4-5:free | listed |
| auxiliary.session_search.fallback_chain[0] | xai-oauth | grok-4.20-0309-non-reasoning | subscription-or-local-not-checked |
| auxiliary.session_search.fallback_chain[1] | copilot | gpt-4o-mini | subscription-or-local-not-checked |
| auxiliary.web_extract | nous | upstage/solar-mini-4-5:free | listed |
| auxiliary.web_extract.fallback_chain[0] | xai-oauth | grok-4.20-0309-non-reasoning | subscription-or-local-not-checked |
| auxiliary.web_extract.fallback_chain[1] | copilot | gpt-4o-mini | subscription-or-local-not-checked |
| delegation | nous | upstage/solar-mini-4-5:free | listed |
| delegation.fallback_providers[0] | or-vault | nvidia/nemotron-3-ultra-550b-a55b:free | listed |
| delegation.fallback_providers[1] | xai-oauth | grok-4.7 | subscription-or-local-not-checked |
| delegation.fallback_providers[2] | copilot | gpt-4.1 | subscription-or-local-not-checked |
| moa.presets.cost_optimized.aggregator | nous | openai/gpt-6-astra | listed |
| moa.presets.cost_optimized.reference_models[0] | xai-oauth | grok-4.7 | subscription-or-local-not-checked |
| moa.presets.cost_optimized.reference_models[1] | nous | upstage/solar-mini-4-5:free | listed |
| moa.presets.cost_optimized.reference_models[2] | copilot | gpt-4.1 | subscription-or-local-not-checked |
| moa.presets.cost_optimized.reference_models[3] | custom | qwen3:4b | subscription-or-local-not-checked |
| moa.presets.hermes_free_first.aggregator | nous | upstage/solar-mini-4-5:free | listed |
| moa.presets.hermes_free_first.reference_models[0] | or-vault | nvidia/nemotron-3-ultra-550b-a55b:free | listed |
| moa.presets.hermes_free_first.reference_models[1] | or-vault | z-ai/glm-5.3:free | listed |
| moa.presets.hermes_free_first.reference_models[2] | xai-oauth | grok-4.20-0309-non-reasoning | subscription-or-local-not-checked |
| moa.presets.hermes_free_first.reference_models[3] | custom | qwen2.5:3b | subscription-or-local-not-checked |
| moa.presets.local_only.aggregator | custom | qwen3:4b | subscription-or-local-not-checked |
| moa.presets.local_only.reference_models[0] | custom | qwen3:4b | subscription-or-local-not-checked |
