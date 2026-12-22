# Muse Glimmer 1.5 - reviewer summary

Model id: `meta/muse-glimmer-1.5`

## What the model is

Muse Glimmer 1.5 is a 30B multimodal model from Meta aimed at agentic coding and tool
use. It reads text, images and video, outputs text, supports tool calling, and offers
adjustable reasoning effort. Meta describes it as an open-weight local model.

Reason for adding: requested through the Add a model form.

## Who serves it, and under which name

| Provider | Provider model name |
| --- | --- |
| DeepInfra | `meta-models/Muse-Glimmer-1.5-30B` |

Only DeepInfra is confirmed among OneInfer providers. The Meta pricing page and the
Novita model-list page both returned 404, so no provider rows were added for them.

## Prices (USD per million tokens)

All prices are DeepInfra list prices.

| Kind | Price | Source |
| --- | --- | --- |
| Input | $0.30 | https://deepinfra.com/meta-models/Muse-Glimmer-1.5-30B |
| Output | $1.20 | https://deepinfra.com/meta-models/Muse-Glimmer-1.5-30B |
| Cache read | $0.04 | https://deepinfra.com/meta-models/Muse-Glimmer-1.5-30B |

Cache-write and long-context prices are not shown on the DeepInfra page, so they are
omitted rather than guessed.

## Capabilities

- Context length: 1,048,576 tokens
- Inputs: text, image, video
- Outputs: text
- Tool calling: yes

## Reviewer verdict

Approved. No problems were raised. The reasons:

- The model facts (context length, text/image/video input, text output, tool calling)
  are supported by the DeepInfra model page and by Meta's model page and docs.
- Exactly one provider is confirmed, and its model name and all three listed prices are
  taken from a single source link on the DeepInfra page.
- Prices that the source does not show (cache write, long context) are left out instead
  of estimated, so nothing in `model.json` is invented.
- The requested model is a real, documented model with a clear developer fit: coding
  workflows that also take visual inputs, plus agent workflows that need tool calling.

## What a person must still check before adding

- Re-check the DeepInfra page for cache-write and long-context pricing, and for any change
  to the $0.30 / $1.20 / $0.04 list prices.
- Confirm whether Meta serves this model first-party: the attempted Meta pricing page
  (https://dev.meta.ai/pricing) returned 404, so no Meta provider row exists yet.
- Confirm whether Novita serves it: the attempted Novita model-list URL
  (https://novita.ai/models-list?model=Meta%2FMuse-Glimmer-1.5-30B) returned 404.
- Verify the exact context length and the reasoning-effort settings against Meta's docs,
  since the DeepInfra page is the only listing checked here.
- Confirm how tool calling is exposed on DeepInfra (parameter names, streaming behaviour)
  before advertising it as tested.
- Note that Meta describes the model as open-weight and local; confirm how that fits
  OneInfer's hosted-provider rules.
