# mw-image-prompt — Model roster, routing and cost

> **These facts date fast.** Capabilities and limits were read between 2026-09-09 and
> 2026-10-02 off each model's own page or its maker's docs (Nano Banana 2.1 on
> 2026-10-12; Nano Banana 3, released 2026-12-08, on 2026-12-23; GPT-Image-2.6 on 2026-12-23); Midjourney's were read from
> third-party guides, since its own docs refuse automated reads — confirm anything
> load-bearing in the app. When a model changes, update this file; the doctrine in
> SKILL.md and engines.md does not change with it.
>
> **Prices are indicative API rates, for comparing models against each other — never a
> quote.** They were read on 2026-09-09 (Nano Banana 2.1 on 2026-10-12; Nano Banana 3 and GPT-Image-2.6 on 2026-12-23) and decay from
> that date. Web apps bill by
> subscription or plan quota, not per image. If the user wants real numbers, send them
> to the provider's pricing page, or offer a live lookup where web access exists — and
> say how many lookups it will take before running them.

## Contents

- Where people generate
- The roster
- Routing
- One line

## Where people generate

Ask which of these the user already has before recommending anything else: the best
model is usually the one they already pay for, encoded well.

| Surface | Models | Set outside the prompt | Goes into the prompt instead |
|---|---|---|---|
| **ChatGPT** — web, desktop, mobile; every plan, Free included ("ChatGPT Images 2.6", since 2026-11-04) | GPT-Image-2.6 | attached images; saved reference images (`@name`); select-area edits; marks drawn on the image | ratio, size intent, quality intent, exclusions, "make it a looping GIF" — there is no quality, seed or negative field, and which mode answers is not documented |
| **Gemini app** — web, mobile | Nano Banana 3 (rolling out since 2026-12-08 to users 18 and over; limits vary by plan), Nano Banana Pro | attached images; object select; saved custom styles | ratio and resolution intent, exclusions, "on a transparent background" |
| **Midjourney** — web app, Discord | V8.2 (default), V7, Niji | parameters in the prompt (`--ar`, `--raw`, `--s`, `--hd`, `--no`, `--sref`…), web toggles | — parameters *are* the settings. No public API |
| **Model makers' own apps** — ideogram.ai, recraft.ai and similar | Ideogram 4, Recraft V4 | whatever the app exposes: ratio, style, often a negative field | anything it doesn't expose |
| **APIs** — OpenAI, Google AI Studio / Vertex, Black Forest Labs, and hosted model APIs such as fal or Replicate | every model below except Midjourney | size, quality tier, count, seed, negative prompt and mask where the model has them | the rest |

## The roster

Families are defined in [engines.md](engines.md); the family decides the encoding.

| Model | Family | Reach it via | Niche | Limits that gate routing | Indicative API price |
|---|---|---|---|---|---|
| FLUX.2 klein 4B | diffusion | APIs | drafts, gray-box comps, simple graphics | — | ~$0.005/MP |
| FLUX.1 schnell | diffusion | APIs | throwaway composition drafts | no negative field | ~$0.003/MP |
| FLUX.2 pro | diffusion | APIs | **default for text-free photoreal / atmospheric production art**; up to 9 references | clamps output near 4.1 MP (observed, small sample, 2026) | ~$0.03 first MP, then $0.015/MP |
| FLUX.2 flex | diffusion | APIs | step and guidance control; the flux line's typography variant; up to 10 references | — | ~$0.05/MP, input and output |
| Nano Banana 3 (`gemini-nano-banana-3`) | reasoning | Gemini app, Google AI Studio / Vertex (paid tier only), hosted APIs | **the Nano Banana default since 2026-12-08**: everything 2.1 does at the same price, plus **native transparency**, cutouts from photos, layer splits, layered SVG with live text, masked edits, HEX color and font control | ratios `8:1` … `1:8`; 1K–8K, **no 0.5K**, 4K and 8K are upscales; up to 14 references (10 objects, 4 characters); transparent output is PNG only; no seed on Google's API (fal's endpoint exposes one); layers and SVG are not on fal | token-billed: ~$0.034 at 1K · $0.05 at 2K · $0.11 at 4K · $0.34 at 8K from Google, ~$0.04 · $0.06 · $0.13 · $0.40 on fal |
| Nano Banana 2.1 (`gemini-nano-banana-2.1`) | reasoning | Google AI Studio / Vertex, hosted APIs | superseded by 3 at the same price; keep it to finish a series tuned on it | as 3, but 1K–4K and **no transparency**, layers, SVG or masks; small text can blur at 1K; no shutdown date announced on 2026-12-23 | as 3, up to 4K |
| Nano Banana 2 (`gemini-3.1-flash-image`) | reasoning | Google AI Studio / Vertex, hosted APIs | superseded — Google names 3 as its replacement; keep it only to finish a series tuned on it, or for a 0.5K draft | ratios `21:9` … `9:16`; 0.5K–4K; 4K may letterbox 16:9 with seam bands ~12% from the edges; no shutdown date announced on 2026-12-23 — confirm it is live | ~$0.08 an image at 1K |
| Nano Banana Pro (`gemini-3-pro-image`) | reasoning | Gemini app, Google AI Studio / Vertex, hosted APIs | top-end final render, native 4K, legible multilingual text | — | ~$0.15 at 1K–2K, $0.30 at 4K |
| GPT-Image-2.5 Flare | GPT-Image | OpenAI API, hosted APIs | **the GPT-Image pick at `low` and `medium`**: speed-first, dense text and precise layout at everyday cost; **native transparency** (PNG or WebP) | aspect ≤3:1; max edge 3840; multiples of 16; 0.66–8.29 MP; above 2560×1440 experimental; up to 16 references; no seed; no shutdown date announced on 2026-12-23 | ~$0.006 `low` · $0.013 `medium` · $0.053 `high` at 1024×1024 |
| GPT-Image-2.5 Sunburst | GPT-Image | OpenAI API, hosted APIs | precision: fine detail, closest reference adherence, slower; **native transparency** | as Flare | same table as Flare |
| GPT-Image-2.6 Flare / Sunburst | GPT-Image | ChatGPT (which mode answers is not documented), OpenAI API, hosted APIs | **the GPT-Image pick at `high` and above**, at the same price as 2.5; at any tier for looping GIF, SVG, fine print and close-up detail; adds a planning setting | as 2.5, without the experimental size warning; no transparent GIF; SVG not on fal's edit endpoint | ~$0.025 `low` · $0.043 `medium` · $0.053 `high` at 1024×1024: about 4× and 3× 2.5 at the lower tiers |
| Midjourney V8.2 | Midjourney | web app, Discord — **no API** | aesthetic range, look exploration, style references, personalization | `--ar` ≤14:1, ≤4:1 with `--hd`; `--hd` gives native 2048px; short text only; not character-consistent | subscription GPU time; `--hd` costs ~1.6× SD |
| Seedream 5.0 Pro / Lite | not characterized | hosted APIs | dense structured layouts, native text in 14 languages | Pro ≤2048×2048; Lite ≤3072×3072 | Pro ~$0.07–0.14, Lite ~$0.035 an image |
| Seedream 4.5 | not characterized | hosted APIs | cheap photoreal | — | ~$0.04 an image |
| Ideogram 4 | typography-first | ideogram.ai, its API, hosted APIs | posters, logos, big headlines; native 2K; native transparency | — | ~$0.03/MP turbo · $0.06 balanced · $0.10 quality |
| Recraft V4 | typography-first | recraft.ai, its API, hosted APIs | **the vector-output option**; typography | — | ~$0.04 raster · $0.08 vector; pro tiers higher |
| Qwen Image 2.0 / Pro | diffusion | hosted APIs | dense in-image text plus a real negative field, cheap | a deprecation banner sat on its page on 2026-09-09 — confirm it is live | ~$0.035 · $0.075 pro |

## Routing

**First, the user's surfaces.** Route within what they already have — ChatGPT means
GPT-Image-2.6 (no way to pick 2.5 there is documented), Gemini means Nano Banana, Midjourney means V8.2. Recommend something
outside their tools only when the job needs it (vector output, exact pixel sizes for a
layered asset, real transparency, a negative field the brief depends on) — and say why, and what it costs.

**Then the resolution gate.** Lock the target size (from the asset contract or the
platform ratio) before weighing quality: a model that cannot hit it is out however good
it is. GPT-Image refuses past 3:1, so a 21:9 banner is out; Seedream 5.0 Pro stops
at 2048×2048; Midjourney HD stops at 4:1. Past 4:1 — an 8:1 strip banner, a 1:8
skyscraper — Nano Banana 3 (and 2.1) is the one API-reachable roster model with a native ratio
(Midjourney reaches it only without `--hd`). Megapixel-priced models get their cost
estimated from the exact dimensions, and the deliverable records the size and the model
it forced.

**Production assets (text-free scene art, backgrounds, parallax layers):**

| Job | Model | Why |
|---|---|---|
| Composition drafts, gray-box comps | **FLUX.2 klein 4B** (schnell if cheaper is fine) | intact fundamentals at the bottom of the price range |
| Photoreal / atmospheric final layers — the default | **FLUX.2 pro** | production-grade without tuning |
| Isolated subject on transparency (cutouts, props, stickers, icons) | **Nano Banana 3**, or **GPT-Image-2.5 Flare** when it carries exact text | both return a real alpha channel, so there is no removal pass; Sunburst when it must follow a reference closely |
| Editable vector file (logo draft, icon, flat illustration) | **Recraft V4** vector, or **GPT-Image-2.6** with SVG output | Recraft is the vector specialist; GPT-Image when the mark carries exact words or has to follow a detailed brief. Check every letter |
| Splitting a finished image into parallax layers | **Nano Banana 3** through Google's API | returns a clean background plus aligned transparent layers in one request |
| Deep low-key / near-black fields (dark fog, void layers) | **Nano Banana 3** | flux-class lifted near-black scenes toward gray even through darkening edits, where Nano Banana 2 held ink-level darkness (observed on 2, small sample, 2026: 2 assets × 2 attempts — not yet re-tested on 2.1 or 3; the first dark render is a calibration pass) |
| Complex composition, or a recurring character in-scene | **Nano Banana 3** | plans composition, holds character consistency |
| Extreme ratios past 4:1 (strip banners, skyscrapers) | **Nano Banana 3** | native `8:1`, `1:8`, `4:1`, `1:4` |
| Top-end final render (large format, or contains a face) | **Nano Banana Pro** | native 4K, one render only per the cost ladder |
| Photoreal final where prompt adherence matters more than tuning | **Seedream 5.0 Pro** | rated level with FLUX.2 pro on photorealism; stops at 2048×2048 |
| A look nobody has pinned down yet; stylized key art | **Midjourney V8.2** | widest aesthetic range; `--sref` locks a found look into a series |
| Seamless tiling textures | **Midjourney V8.2** with `--tile` | `--tile` works on V8.1 and V8.2; not with the Edit model |

**Promotional imagery:**

| Job | Model | Why |
|---|---|---|
| Single-subject covers, character scenes | **Nano Banana 3** | fast, strong on single-scene briefs and character consistency |
| Edits, variations, expression swaps | **Nano Banana 3** | describe only the change and end with a keep clause; Google cites steadier characters and products over long edit sessions |
| Data-grounded infographics (real stats, real dates) | **Nano Banana 3** | pulls live data from web and image search instead of inventing it — still verify every figure; render at 2K, since small text could blur at 1K on 2.1 |
| Text localization | **Nano Banana 3** | translates and swaps in-image text natively |
| Dense text: carousels, multi-label diagrams | **GPT-Image-2.5 Flare** | an independent 14-call test returned four text blocks at three sizes correctly spelled at every tier, down to an 8px line |
| Fine print beside a headline, or skin and fabric in close-up | **GPT-Image-2.6** | sharper detail and cleaner small text: 300 of 300 poster characters against 292 on 2.5 (vendor test, small sample, 2026) |
| Multi-element layouts (3+ elements placed precisely) | **GPT-Image-2.5 Flare** | complex layouts, natural lighting, rich textures; 2.6 at `high` complexity when 2.5 keeps misplacing things |
| Short looping animation (mascot wave, product loop) | **GPT-Image-2.6** GIF output, or ChatGPT | returns a GIF straight from the prompt; one gesture, up to 16 frames, no transparency |
| Multi-reference composites (character + logo + product) | **GPT-Image-2.5** edit | up to 16 references, each assignable a role — subject, style, clothing, background |
| Identity-critical character work | **GPT-Image-2.5 Sunburst** | OpenAI routes here when "reference images must be followed closely"; **2.6 Sunburst** for a `high` render |
| Editorial / mood-led covers where look beats text | **Midjourney V8.2** | aesthetic strength; keep in-image text to a word or two, or composite it |
| Posters, logos, big headlines | **Ideogram 4** · **Recraft V4** (vector) · **Qwen Image 2.0** | typography specialists, often cheaper than GPT-Image for text alone |

GPT-Image-2.5 earns its cost when dense text and precise multi-element layout are needed
*in the same image* — and at `low` it undercuts the typography specialists, so the old
"GPT is the expensive one" reflex is worth re-testing per job.

**On an API, the quality tier picks the GPT-Image version.** Where this file says 2.5, that
is for `low` and `medium`; at `high` and above use the same mode on **2.6**, which costs the
same. The jobs that need 2.6 at a lower tier, and the ones that stay on 2.5, are in
[engines.md](engines.md#which-version-25-or-26). When a switch costs more, give the price
difference and let the user choose.

## One line

*Use what the user has · production art → flux-class (klein drafts, pro finals), Nano
Banana when composition, darkness or characters demand it · character scenes, edits,
grounded data, localization, extreme ratios → Nano Banana 3 · transparent cutouts → Nano
Banana 3 or GPT-Image-2.5 Flare · dense text plus precise layout,
multi-reference composites → GPT-Image-2.5 Flare · identity-critical finals →
GPT-Image-2.5 Sunburst · any GPT-Image render at `high` or above, GIFs, SVG with exact words, fine print → GPT-Image-2.6 · look exploration and stylized art → Midjourney V8.2 ·
typography-first → Ideogram 4 / Recraft V4 / Qwen 2.0.*

---

### Sources consulted

Prices, limits and reference counts were read on 2026-09-09 off each model's page on
fal, a hosted API that lists most of this roster in one place:
[FLUX.2 klein 4B](https://fal.ai/models/fal-ai/flux-2/klein/4b) ·
[FLUX.1 schnell](https://fal.ai/models/fal-ai/flux/schnell) ·
[FLUX.2 pro](https://fal.ai/models/fal-ai/flux-2-pro) ·
[FLUX.2 flex](https://fal.ai/models/fal-ai/flux-2-flex) ·
[Nano Banana 3](https://fal.ai/models/google/nano-banana-3) (read 2026-12-23) ·
[Nano Banana 2.1](https://fal.ai/models/google/nano-banana-2.1) (read 2026-10-12) ·
[Nano Banana 2](https://fal.ai/models/fal-ai/nano-banana-2) ·
[Nano Banana Pro](https://fal.ai/models/fal-ai/nano-banana-pro) ·
[GPT-Image-2.6 Flare](https://fal.ai/models/openai/gpt-image-2.6/flare/text-to-image) (read 2026-12-23) ·
[GPT-Image-2.6 Sunburst](https://fal.ai/models/openai/gpt-image-2.6/sunburst/text-to-image) (read 2026-12-23) ·
[GPT-Image-2.5 Flare](https://fal.ai/models/openai/gpt-image-2.5/flare/text-to-image) ·
[GPT-Image-2.5 Sunburst](https://fal.ai/models/openai/gpt-image-2.5/sunburst/text-to-image) ·
[Seedream 5.0 Pro](https://fal.ai/models/bytedance/seedream/v5/pro/text-to-image) ·
[Seedream 5.0 Lite](https://fal.ai/models/bytedance/seedream/v5/lite/text-to-image) ·
[Ideogram 4](https://fal.ai/ideogram-4) ·
[Recraft V4](https://fal.ai/models/fal-ai/recraft/v4/text-to-image) ·
[Qwen Image 2.0](https://fal.ai/qwen-image-2.0)

- [Google — Gemini Nano Banana 3](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3) — model id, capabilities, per-image prices, read 2026-12-23
- [Google — Nano Banana 3 launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) — where it is available, native vs upscaled sizes, read 2026-12-23
- [Google — Gemini API image generation](https://ai.google.dev/gemini-api/docs/image-generation) — Nano Banana 2.1 model id, resolutions, reference count, thinking levels, read 2026-10-12
- [Google Cloud — Gemini Nano Banana 2.1](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/nano-banana-2-1) — release date, ratios, unsupported `seed`, read 2026-10-12
- [Google — Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) and [deprecations](https://ai.google.dev/gemini-api/docs/deprecations) — Nano Banana 2.1 per-image equivalents; Nano Banana 2's replacement and shutdown status, read 2026-10-12
- [OpenAI — Image generation guide](https://developers.openai.com/api/docs/guides/image-generation) — GPT-Image-2.6 and 2.5 sizes, tiers and per-image estimates, read 2026-12-23
- [OpenAI — Introducing Images 2.6](https://openai.com/index/introducing-images-2-6/) — every ChatGPT plan, GIF and SVG output, read 2026-12-23
- [OpenAI — ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) — GIFs still rolling out, saved reference images, read 2026-12-23
- [UnificAlly — GPT Image 2.6 vs 2.5](https://unifically.com/blogs/gpt-image-2.6-vs-2.5) — the 300-character poster test (a vendor's own), read 2026-12-23
- [AlphaSignal — Midjourney V8 seamless tiles, 2026-09-24](https://alphasignal.ai/news/midjourney-s-v8-drops-seamless-tiles-smarter-edits-and-live-style-previews) — `--tile` on V8.1/V8.2
- [Blake Crosley — Midjourney 8.2 guide](https://blakecrosley.com/guides/midjourney) — Midjourney limits and GPU cost, read 2026-10-02
- [fal — best image-to-image APIs, 2026](https://fal.ai/learn/tools/best-image-to-image-apis-2026) — per-model reference-image ceilings
