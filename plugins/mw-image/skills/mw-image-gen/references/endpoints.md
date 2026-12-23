# mw-image-gen — endpoint facts (fal and OpenAI)

> **Prices re-read 2026-09-09; the GPT-Image rows and the OpenAI-direct section
> re-verified 2026-09-20; the Nano Banana 2.1 rows added 2026-10-12, the
> Nano Banana 3 and GPT-Image-2.6 rows and *Transparent output* 2026-12-23.** When in doubt, the provider's own model page wins — check
> it before relying on any price below.
>
> **Every row above the OpenAI-direct section describes fal's hosted copy.** The same
> model reached through OpenAI's own API has a different id, a different billing
> model and a different default quality. Never state a price without knowing which
> path it was read from.

Endpoint IDs, prices, and request-parameter shapes. **These facts date fast.** The
2026-07-09 pass verified IDs by empty-body probe and schemas from fal's per-endpoint
OpenAPI; the 2026-09-09 pass re-read prices, size limits and parameters off each
model's own fal page (`https://fal.ai/models/<id>`, and its `/api` tab for schemas)
without re-probing. Prices are for cost statements before the user approves a batch;
when in doubt, the fal model page wins.

## Verified endpoints

| Endpoint ID | Price | Size params | Notes |
|---|---|---|---|
| `fal-ai/flux-2/klein/4b` | $0.005/MP | `image_size` {w,h} | drafts; `/base` and `/9b` variants exist; supports `num_inference_steps` |
| `fal-ai/flux/schnell` | $0.003/MP | `image_size` {w,h} | cheapest drafts; `negative_prompt` not supported |
| `fal-ai/flux-2-dev`, `fal-ai/flux-2/turbo` | check page | `image_size` {w,h} | mid-tier; not re-checked 2026-09 |
| `fal-ai/flux-2-pro` | $0.03 first MP, then $0.015/MP (rounded up) | `image_size` {w,h} | **no `num_images`** (script loops anyway); no seed variance controls beyond `seed`; **clamps output to ~4.1 MP** (observed 2026-07-10: 3072x1920 request returned 2352x1760, aspect not preserved) — request ≤4.1 MP sizes, e.g. 2560x1600 for 16:10 |
| `fal-ai/flux-2-pro/edit` | $0.03 first MP, then $0.015/MP | `image_size` {w,h} | edit; `image_urls` (array) required, up to 9 refs |
| `fal-ai/flux-2-flex`, `fal-ai/flux-2-flex/edit` | $0.05/MP on input **and** output | `image_size` {w,h} | step and guidance control; the typography-strongest flux variant; edit takes up to 10 refs |
| `google/nano-banana-3` | **per token, not per image** (read 2026-12-23): $1.764/M input, $8.823/M text and thinking output, $35.294/M image output — about $0.040 at 1K · $0.059 at 2K · $0.134 at 4K · $0.40 at 8K, plus a little thinking | `aspect_ratio` + `resolution` enum `1K\|2K\|4K\|8K` — **no `0.5K`** | **supersedes `google/nano-banana-2.1`** at the same rates. `background` `auto\|transparent\|opaque` (transparent needs `output_format: png`); extras: `enable_web_search`, `enable_image_search`, `thinking_level` `minimal\|medium\|high` (default `medium`), `system_prompt`, `seed`; same ratios as 2.1. **Returns `usage` with the list-price `cost`.** No layer or SVG parameter or output is documented, although the page's marketing text mentions them. An 8K PNG is about 100 MB and can take minutes. Schema read from fal's OpenAPI 2026-12-23; not probed live |
| `google/nano-banana-3/edit` | same rates; each 1K input image adds roughly $0.002 | `aspect_ratio` + `resolution`, or exact `image_size` {w,h} from 512×512 to 2048×2048 in area | edit; `image_urls` (array; required unless `video_url` or `pdf_url` is set); `background` as above; `mask_url` (black-and-white PNG the size of the first image, white = editable). The script sends neither `image_size` nor `mask_url` |
| `google/nano-banana-2.1` | **per token, not per image** (read 2026-10-12): $1.764/M input, $8.823/M text and thinking output, $35.294/M image output — about $0.040 at 1K · $0.059 at 2K · $0.134 at 4K for a short prompt at `medium` thinking; no surcharge for resolution, web search or thinking | `aspect_ratio` + `resolution` enum `1K\|2K\|4K` — **no `0.5K`** | **superseded by `google/nano-banana-3`**, still live; note the `google/` prefix. No pixel `image_size`; extras: `enable_web_search`, `thinking_level` `minimal\|medium\|high` (default `medium`), `system_prompt`, `seed`; ratios `auto,21:9,16:9,3:2,4:3,5:4,1:1,4:5,3:4,2:3,9:16,4:1,1:4,8:1,1:8`. Schema read from fal's OpenAPI 2026-10-12; not probed live |
| `google/nano-banana-2.1/edit` | same rates; about $0.044 at 1K · $0.063 at 2K · $0.138 at 4K with two 1K inputs — each input image adds roughly $0.002 | `aspect_ratio` + `resolution` `1K\|2K\|4K` | edit; `image_urls` (array, up to 14 refs; required unless `video_url` or `pdf_url` is set); `video_url` and `pdf_url` up to 15 MB each, no `audio_url` |
| `fal-ai/nano-banana-2` | $0.08/img at 1K; 0.5K ×0.75, 2K ×1.5, 4K ×2; `enable_web_search` +$0.015, high thinking +$0.002 | `aspect_ratio` + `resolution` enum `0.5K\|1K\|2K\|4K` | **superseded by `google/nano-banana-3`**, still live on 2026-10-12 — the only id with a `0.5K` rung. **no pixel `image_size`**; extras: `enable_web_search`, `thinking_level`, `system_prompt`; ratios `auto,21:9,16:9,3:2,4:3,5:4,1:1,4:5,3:4,2:3,9:16` |
| `fal-ai/nano-banana-2/edit` | same as above | `aspect_ratio` + `resolution` | edit; `image_urls` (array, up to 14 refs); also accepts `pdf_url`/`video_url`/`audio_url` refs |
| `fal-ai/nano-banana-pro` | $0.15/img (1K/2K), $0.30/img (4K) | `aspect_ratio` + `resolution` (4K native) | final-render tier, text-to-image only |
| `fal-ai/nano-banana-pro/edit` | $0.15/img (1K/2K), $0.30/img (4K) | `aspect_ratio` + `resolution`; `image_urls` (array, required, up to ~14 refs) | edit/identity-lock at final-render tier |
| `openai/gpt-image-2.5/flare/text-to-image` | per image, size × `quality`: 1024×768 $0.00402 / $0.00903 / $0.03612 / $0.06420 / $0.14445 (low/medium/high/xhigh/max); 1920×1080 $0.00441 / $0.01029 / $0.03960 / $0.07041 / $0.15840; 3840×2160 $0.01113 / $0.02595 / $0.10008 / $0.17790 / $0.40026 | `image_size`: preset (`square_hd, square, portrait_4_3, portrait_16_9, landscape_4_3, landscape_16_9, auto`) or {w,h} — **multiples of 16, max edge 3840, aspect ≤3:1, 655,360–8,294,400 px** | **the pick at `low` and `medium`.** Speed-first mode; far cheaper than 2.6 at `low` and `medium` (*2.6 against 2.5* below). **No `seed`, no `negative_prompt`, no `input_fidelity`**; `quality` `auto\|low\|medium\|high\|xhigh\|max` (default `high`); `background` `auto\|transparent\|opaque`; `num_images`; `output_format` `jpeg\|png\|webp` |
| `openai/gpt-image-2.5/flare/edit` | **not the same table — edit adds ~$0.0082 per reference image** on top of the text-to-image price at every size (1024×768 $0.0445 vs $0.0362 at `high`; 1024×1024 $0.0610 vs $0.0528; 3840×2160 $0.1084 vs $0.1002). Re-read 2026-09-20 | `image_size` as above (default `auto`) | edit; `image_urls` (array, **max 16**); optional `mask_url` for true inpainting |
| `openai/gpt-image-2.5/sunburst/text-to-image` | same published table as flare | as flare | precision mode: finer detail, closer reference adherence, slower |
| `openai/gpt-image-2.5/sunburst/edit` | same published table as flare's **edit** row, including the per-reference surcharge | as flare | edit scoped tightly to the instruction across many revision rounds |
| `openai/gpt-image-2.6/flare/text-to-image` | **per token; estimated image output by size × `quality`** (low/medium/high/xhigh/max, read 2026-12-23): 1024×1024 $0.0247 / $0.0435 / $0.0527 / $0.0937 / $0.2107; 1024×1536 $0.0199 / $0.0340 / $0.0412 / $0.0738 / $0.1646; 1024×768 $0.0169 / $0.0298 / $0.0361 / $0.0642 / $0.1445; 1920×1072 $0.0185 / $0.0314 / $0.0395 / $0.0701 / $0.1578; 2048×2048 $0.0500 / $0.0883 / $0.1070 / $0.1903 / $0.4282; 3840×2160 $0.0467 / $0.0857 / $0.1001 / $0.1779 / $0.4003. Prompt text adds $5/M; any text output the request reports adds $10/M | `image_size` as 2.5 above, default `landscape_4_3` | **the pick at `high`, `xhigh` and `max`**, where it costs the same as 2.5. Speed-first mode. `quality` default `high`; `background` `auto\|transparent\|opaque`; `reasoning_effort` `low\|medium\|high` (OpenAI's `complexity`, default `high`); `output_format` `jpeg\|png\|webp\|gif\|svg`; `frame_count` 2–16 and `frame_duration_ms` 20–2000 for GIF; `svg_model` for SVG (the script leaves fal's default). **No `seed`, no `negative_prompt`.** Schema read from fal's OpenAPI; not probed live |
| `openai/gpt-image-2.6/flare/edit` | same estimates, **plus $8/M for each reference image's input tokens** — no fixed fee per image | as above, default `auto` | edit; `image_urls` (array, **max 16**); `mask_url` or `markup_image_url`, never both; GIF output but **no SVG** |
| `openai/gpt-image-2.6/sunburst/text-to-image`, `openai/gpt-image-2.6/sunburst/edit` | same tables as Flare | as Flare | precision mode, slower; same parameters |
| `fal-ai/gpt-image-2` (+`/edit`) | 1024×768 $0.005 / $0.037 / $0.145 (low/medium/high), 3840×2160 $0.012 / $0.101 / $0.401 | `image_size` {w,h}, max edge 3840 | **superseded by gpt-image-2.5**; OpenAI shuts the model down on 2027-02-10. **No `seed` param**; page header shows `openai/gpt-image-2`, the queue sample still shows `fal-ai/gpt-image-2` — the old id was the one probed live in 2026-07 |
| `fal-ai/qwen-image-2/text-to-image`, `/pro/text-to-image`, `/edit`, `/pro/edit` | $0.035/img · $0.075 pro | `image_size` preset or {w,h}, native up to 2048×2048 | `negative_prompt` supported. **A deprecation banner was on the model page on 2026-09-09 while the product page still listed all four — confirm before routing** |
| `fal-ai/qwen-image` | $0.02/MP | `image_size` {w,h} | v1, still live; `negative_prompt` supported; LoRA support |
| `fal-ai/qwen-image-edit` | $0.02/MP | `image_size` {w,h} optional | edit; **singular `image_url`**, exactly one input |
| `ideogram/v4` | $0.03/MP turbo · $0.06 balanced · $0.10 quality; +$0.03 when prompt expansion runs | native 2K | **supersedes `fal-ai/ideogram/v3`**; typography-first, native transparency |
| `fal-ai/recraft/v4/text-to-image` | $0.04 raster · $0.25 raster pro · $0.08 vector · $0.30 vector pro | `image_size` {w,h} | **supersedes `fal-ai/recraft/v3/text-to-image`**; `style` enum incl. vector output |
| `bytedance/seedream/v5/pro/text-to-image` | $0.0675/img up to 1536×1536, $0.135/img up to 2048×2048 | `image_size` {w,h}, max 2048×2048 | **supersedes the v4 endpoint**; native text in 14 languages, dense structured layouts |
| `bytedance/seedream/v5/lite/text-to-image` | $0.035/img | `image_size` {w,h}, up to 3072×3072 | cheaper Seedream tier; `.../v5/lite/edit` is the edit id (up to 10 refs) |

## The OpenAI path (`--provider openai`) — verified 2026-09-20, 2.6 added 2026-12-23

The GPT-Image models are reachable two ways, and **everything above describes fal's
hosted copy.** The table below is the direct API. Route deliberately: fal keeps one
key, one bill and one parameter shape across the whole roster; OpenAI direct gives
per-token billing you can audit, `/v1/images/edits` semantics, and no middleman.

| | fal | OpenAI direct |
|---|---|---|
| Model id | `openai/gpt-image-2.5/flare/text-to-image` | `gpt-image-2.5-flare` (dated snapshot: `gpt-image-2.5-flare-2026-09-08`); 2.6 is `gpt-image-2.6-flare`, with no dated snapshot yet |
| Key | `FAL_KEY`, `Authorization: Key …` | `OPENAI_API_KEY`, `Authorization: Bearer …` |
| Endpoint | `POST https://fal.run/<id>` | `POST https://api.openai.com/v1/images/generations` · `/edits` |
| Billing | 2.5 per image, 2.6 per token | **per token**: $30/M image output, $8/M image input ($2 cached), $5/M text input ($1.25 cached) — same rates on 2.6 and 2.5 |
| Planning setting (2.6) | `reasoning_effort` | `complexity` — the script's `--complexity` sends the right one |
| Markup overlay on an edit | `markup_image_url`, 2.6 only | `markup`, 2.6 and 2.5 |
| SVG output (2.6) | text-to-image only | generations and edits; needs SVG access on the project |
| `quality` default | `high` | **`auto`** — re-picks the tier per request |
| Size | `image_size` preset or `{w,h}` | `size: "WxH"` string |
| Size limits | multiples of 16, max edge 3840, aspect ≤3:1, 655,360–8,294,400 px | **identical** |
| Edit shape | JSON, `image_urls` array of data URIs | `multipart/form-data`, repeated `image[]` parts |
| Response | `images[].url` | `data[].b64_json` + a `usage` block |
| Seed / negative prompt | neither | neither |

**Custom sizes work on both, including on `/v1/images/edits`.** `1024x1280` (4:5) was
verified live on the direct API on 2026-09-20 and returned exactly 1024×1280. Do not
assume the three recommended sizes (`1024x1024`, `1536x1024`, `1024x1536`) are the only
ones accepted — they are recommendations, not an enum. On 2.5, resolutions above
2560×1440 are documented as experimental; OpenAI states no such limit for 2.6.

**Always send `quality` explicitly on this path.** The `auto` default picks a tier per
request, and output tokens track the tier. For a portrait render (1024×1536) OpenAI's
calculator gives 664 at `low`, 1,132 at `medium` and 1,372 at `high` on 2.6, and 158,
343 and 1,372 on 2.5. `max` is 5,488 on both. That spread is the whole reason a
per-batch cost estimate on this path is a range rather than a number. The generate script refuses to run without `--quality`.

The `usage` block, verified live:

```json
"usage": {
  "input_tokens": 9,
  "input_tokens_details": { "text_tokens": 9, "image_tokens": 0 },
  "output_tokens": 173,
  "output_tokens_details": { "text_tokens": 0, "image_tokens": 173 },
  "total_tokens": 182
}
```

The sidecar stores this verbatim alongside a computed `estimated_cost_usd`. Keep the
raw block: the rates decay like every other price here, and a run priced only as a
dollar figure cannot be re-checked once the numbers move.

### 2.6 against 2.5: same rates, different bill

**Never reuse a 2.5 estimate for 2.6.** The token rates match, but 2.6 spends about 4.2×
the output tokens at `low` and 3.3× at `medium`. From `high` up they are equal.

| 1024×1024 | `low` | `medium` | `high` | `xhigh` | `max` |
|---|---|---|---|---|---|
| 2.6 | $0.025 | $0.043 | $0.053 | $0.094 | $0.211 |
| 2.5 | $0.006 | $0.013 | $0.053 | $0.094 | $0.211 |

So use **2.5 at `low` and `medium`, and 2.6 from `high` up**. If a deliverable names 2.6 at `low` or
`medium`, give the 2.5 price beside it in the cost statement and let the user choose. OpenAI's Batch API does not take 2.6.

### 2.6 settings the script exposes

| Flag | Sends | Rules checked before the call |
|---|---|---|
| `--complexity low\|medium\|high` | `complexity` (OpenAI), `reasoning_effort` (fal) | 2.6 only. Omitted = `high`. OpenAI charges no separate fee for it |
| `--format svg` | `output_format: svg` | 2.6 only; not on fal's edit endpoint. `--background transparent` is allowed |
| `--format gif`, `--frames`, `--frame-ms` | `frame_count`, `frame_duration_ms` | 2.6 only; 2–16 frames (default 9), 20–2000 ms each (default 200); no transparency. `--size` is per frame, in multiples of 16, and may be small: OpenAI's example is 512×512 |
| `--markup <png>` | `markup` (OpenAI), `markup_image_url` (fal) | needs `--image`; must have transparent pixels; must match the first image's pixel size (checked when that image is a local PNG) |

- **An SVG has two bills.** The image model draws a reference, then a language model
  writes the vector file at its own rate. On OpenAI that usage arrives as `svg_usage`; the
  sidecar keeps it, and `estimated_cost_usd` covers the reference image **only**. Say so
  when stating the cost.
- **GIF cost depends on the frame count** and has no published table. State it as unknown,
  start with few frames at a small size, then quote from the measured usage.
- **Access can be missing.** OpenAI gates SVG by project and describes GIF as a preview; a
  rejection there is about the account, not the request.
- Read from both vendors' docs and schemas on 2026-12-23, not by a paid call.

## Transparent output (`--background transparent`) — verified 2026-12-23

| Models | Provider | What the API requires |
|---|---|---|
| `gpt-image-2.6-*`, `gpt-image-2.5-*` (Flare and Sunburst) | OpenAI and fal, generations and edits | `background: transparent` with `png` or `webp`; on 2.6 also `svg`, never `gif` |
| `gpt-image-2` | OpenAI | documented as a preview; the model is deprecated — prefer 2.5 |
| `google/nano-banana-3`, `/edit` | fal | `background: transparent` with `png` |

- The script requests PNG unless `--format` says otherwise, so the format rule is met; it
  rejects a `.jpg` or `.webp` `--out`. Convert to WebP or AVIF afterwards.
- Omitting the flag leaves the API default, `auto`: the model decides. Pass `opaque` to
  force a filled background when editing a transparent input.
- No separate charge is documented for transparency on either family.
- Google warns that transparent requests can be blocked by its safety filter more often
  than opaque ones.
- After saving, the script measures the alpha channel. Values under 16 count as empty. An
  SVG has none to measure: look for a full-canvas shape behind the artwork.
- Verified from the vendors' docs and fal's schemas, not by a paid call.

Family rules the generate script applies automatically:

- id contains `nano-banana` → `--aspect W:H --resolution <tier>`, never `--size`. A tier
  the version lacks (`0.5K` on 3 and 2.1, `8K` on anything but 3) is rejected before the
  call. `thinking_level` is not exposed as a flag, so every run uses fal's default.
- `--background` → sent on `gpt-image` and `nano-banana-3` ids, rejected elsewhere.
- id contains `gpt-image` → no seed is sent; `--quality` maps to the quality tier
  (`auto|low|medium|high` on gpt-image-2, plus `xhigh|max` on 2.5 and 2.6). The
  published size window is validated locally before the call, so an out-of-range
  size fails free instead of being silently substituted.
- `--provider openai` → hyphenated model id, `OPENAI_API_KEY`, `size` as a string,
  edits as multipart. A slash-path id passed here (or a hyphenated id passed to fal)
  is rejected before the request, since it would otherwise return a 404 that reads
  like an outage.
- `fal-ai/qwen-image-edit` → exactly one `--image`, sent as singular `image_url`.
- everything else → `--size WxH` becomes `image_size: {width, height}`.
- edit inputs: local files become base64 data URIs; http(s) URLs pass through.

Dimension snapping: flux-family endpoints round requested dimensions to multiples of
32 (observed live: 1280×720 requested → 1280×736 returned). The sidecar records the
actual output size; when an asset contract needs exact pixels, generate at the
snapped-safe size or crop in the conversion step (`--resize`).

## Cached price lookups — filesystem only

A live price lookup costs the user time and tokens, so it is worth doing once instead
of every session.

**Before any lookup, check for a cache.** Look for `.mw-image/engine-prices.md` in the
host project. If it exists, read it and use it — and **state its fetch date out loud
every time**, in the same breath as the numbers: "$0.03/MP, from a lookup on
2026-08-14." A price whose age is not stated is a price presented as current.

**After a lookup, offer to write one.** Creating a file in someone's repository is a
change they did not ask for, so propose it and take a no for an answer:

```
Fetched current prices for 3 models. Save them to .mw-image/engine-prices.md so
the next session doesn't have to look them up again?
```

Write the fetch date, one row per endpoint, and the source URL for each — a cached
number without its source cannot be re-checked, only re-trusted.

**A cache ages exactly like this file does.** It is a saved lookup, not a source of
truth, and it decays from its own fetch date onward:

- Always state the age with the number. Never present a cached figure bare.
- **Re-offer a lookup before any final-tier batch.** Draft and iteration tiers are
  cheap enough that a stale estimate costs little; a final render is where a wrong
  number becomes a wrong decision.

If the host project's docs name a different location for generated artifacts, put the
cache there instead — the host contract wins over the default path.

## Billing model (verified 2026-07, not re-checked 2026-09)

Billed per output image or per megapixel of output — except `google/nano-banana-3` and
`google/nano-banana-2.1`, which fal bills per token: the cost statement is an estimate
from the representative figures in the row, stated as one. Nano Banana 3's response
carries a `usage` block with its list-price `cost`, which the script records; 2.1's has
none to measure against afterwards. Queue wait time is free; failed
requests are not billed. There is no batch discount: N images cost N × the unit
price, so batching is a workflow choice, not a savings. Sync `fal.run` is fine at
interactive scale; the queue API (`queue.fal.run` + webhooks) exists for volume
reliability, not price.

## Adding or re-verifying an endpoint

1. **Existence probe (free):** empty-body POST to `https://fal.run/<id>` with the
   key. `422` = valid endpoint (validation error), `404` = wrong id, `401` = bad key.
2. **Schema:** `https://fal.ai/api/openapi/queue/openapi.json?endpoint_id=<id>` —
   read the `*Input` schema for required fields and size-param shape.
3. **Price:** the fal model page for the id.
4. Add the row above with a fresh verification date; if the size-param shape is a new
   family, extend the family rules in `scripts/generate.mjs` too.

The 2026-09-09 pass used step 3 only (fal model and `/api` pages). Anything it marks
"not re-checked" still carries its 2026-07-09 value.
