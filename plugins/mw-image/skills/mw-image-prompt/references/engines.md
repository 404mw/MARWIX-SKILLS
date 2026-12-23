# mw-image-prompt — Encoding the prompt per model family

SKILL.md's shared craft holds on every model. **This is the layer that does not.** A
working prompt is a brief plus a family-specific encoding of it; moving it to another
family keeps the brief and rewrites the encoding. OpenAI says this of its own models —
do not assume *"older prompt patterns transfer unchanged"* — and it holds in every
direction. Which model to use, its limits and its cost: [roster.md](roster.md).

## Contents

- The families
- Prompt construction per family
- Ordering
- Lighting transfers as a measurement, not a mood
- Words that summon what you did not ask for
- Negative constraints — phrasing is family-specific
- Transparent output — a setting first, then wording
- Chat apps vs APIs — what moves into the prompt
- Nano Banana specifics
- GPT-Image specifics — Flare and Sunburst (2.5 and 2.6)
- Midjourney specifics
- A model not listed here
- The cost ladder — draft cheap, finalize once

## The families

| Family | Models | What defines it |
|---|---|---|
| **Diffusion / flux-class** | FLUX.2, FLUX.1, Qwen Image | word order is the weight — FLUX.2 ignores `(word:1.5)` weighting, which works only on SD-family checkpoints; a negative-prompt field where the model exposes one (Qwen does; several FLUX endpoints do not — check) |
| **Reasoning** | Nano Banana 3, Nano Banana 2.1, Nano Banana 2, Nano Banana Pro | plans the composition before rendering; full sentences; no negative channel |
| **GPT-Image** | GPT-Image-2.5 Flare and Sunburst; GPT-Image-2.6 | format-agnostic; roles assignable to references; no negative field, but stated exclusions are sanctioned |
| **Midjourney** | V8.2, V7, Niji | natural-language description plus a parameter string; a real `--no` channel; its own reference syntax |
| **Typography-first** | Ideogram 4, Recraft V4 | built for text and layout; use the app's negative field if it shows one, otherwise the safe defaults |
| **Not characterized** | Seedream and anything not listed | the safe defaults under *A model not listed here* |

## Prompt construction per family

| | Diffusion / flux-class | Nano Banana 3 / 2.1 / 2 / Pro | GPT-Image-2.5 / 2.6 | Midjourney V8.2 |
|---|---|---|---|---|
| **Format** | short descriptive phrases, most important first; word order is the weight (BFL: 30–80 words is ideal for FLUX.2). `(word:1.5)` syntax is for SD-family checkpoints only | **full sentences; keyword soup degrades results** | **format-agnostic** — paragraphs, labeled sections, tags, JSON-like structures. For complex briefs OpenAI recommends labeled sections: *scene, subject, details, constraints* | descriptive sentences, subject first; **~50–150 tokens** beats 300+; parameters last |
| **Exclusions** | the negative field, where there is one — state the negation | positive restatement; on 3, Google also allows a short clean exclusion ("no logos, no watermarks") | direct exclusions supported (*"state exclusions such as unwanted text"*), but positive restatement works better for invented objects | `--no a, b` — bare nouns, no "no" inside the prompt text |
| **Reference roles** | style/structure conditioning | identity anchors; name each reference; on 3, number each one, give it a role (talent, palette, props, location) and say what not to copy from it | roles beyond identity: *"identify each input by number and purpose: subject, style, clothing, or background"*, then say how they combine | `--sref` = style only; image URLs at the start = content, weighted by `--iw`; the Edit model = up to four subject references |
| **Lighting** | responds to adjectives and film-stock shorthand | responds to described intent | **mood words alone are unreliable** — OpenAI: for wide, cinematic, low-light, rainy or neon scenes, *"specify scale, atmosphere, and color instead of relying on mood words alone"* | responds to adjectives strongly — pair them with a measurement when the look must hold |
| **Camera** | lens/aperture shorthand reads as style | composition planned before render; camera and film names work as shorthand (Google's guide recommends them) — add the attributes too, so the look survives a model switch | camera specs are *"cues for appearance, not a guarantee of exact physical simulation"* — state the resulting framing too | lens shorthand reads as style; state framing in words |
| **Photorealism** | implied by style tokens | implied by description | **ask for it explicitly** — *"request 'photorealistic' or 'real photograph' when that is the goal"* | `--raw` plus a photograph described with camera and lens |
| **Staging budget** (brief.md) | FLUX: ≤ 5 physics clauses, ≤ ~80 words, front-loaded; Qwen: ≤ 8, ≤ ~150 | ≤ 8 clauses, ≤ ~150 words; labeled sections at L3 | ≤ 8 clauses, ≤ ~150 words; labeled sections at L3 | 3–4 clauses, ≤ ~50 words |

Ideogram and Recraft take Midjourney's staging cap; Seedream takes Nano Banana's.

## Ordering

Reasoning, diffusion and Midjourney prompts weight early words heavier, so the pieces
run front-loaded in one flowing block:

> style/medium → subject (+ expression) → the one action → setting → composition
> (camera height and angle, subject distance or lens feel, framing, focal point,
> reserved negative space) → scale and contact → light (sources, side, height,
> shadows) → emphasis (what is brightest and sharpest) → exact text in quotes →
> constraints → ratio and resolution

Scale and contact, light and emphasis come from the direction's staging when there is
one, cut to the family's staging budget (brief.md; the source is `mw-image-direction`
staging.md, "Prompt budget"). Without staging they are still stated, briefly.

Midjourney then appends its parameter string. GPT-Image takes the same pieces but
does not need that order: for anything complex, labeled sections — **scene, subject,
details, constraints** — help more than ordering does. Either way the *content* is the
brief's decision set, unchanged; only the packaging moves.

## Lighting transfers as a measurement, not a mood

**The failure this section exists to prevent.** A night scene tuned on Nano Banana 2 —
dark, cold, warm light contained to one shelter — was carried word-for-word to
GPT-Image-2.5 and came back nearly gold: every source blown out, the cold gone, the
whole frame warm. Both Flare and Sunburst did it, so it looks like a family trait
rather than a variant's quirk (observed on 2.5, small sample, 2026; not re-tested on 2.6). The words describing
light had not changed; only the family had. Recovering it took three passes in
opposite directions, the first overshooting into a frame too dark to read a face in.

What finally transferred was not an adjective but a measurement: *"the exposure is set
a little above the night sky, so about half the picture sits in soft shadow"*, with the
light strips described as *"a clean bright line with a defined edge"* and the warm pool
extended to a named distance. **Write lighting that way from the start whenever the
model might change** — name what the exposure is set for, what share of the frame sits
in shadow, the scale, the level and the color — and treat three recovery passes as the
cost of switching if it was not.

## Words that summon what you did not ask for

- **`halation`, `glowing` and `neon` bring bloom** on every family; on a brief that
  wants restraint they undo it. "A clean bright line with a defined edge" holds.
- **In-scene content escapes its frame.** Art on a screen, poster or sign inside the
  scene spills past its edges and floats on whatever is beside it (observed, small
  sample, 2026: three passes, two providers). Name the surface and say the content stops at its
  border.
- **Quality padding is noise everywhere.** "8k, masterpiece, trending" degrades
  reasoning models and Midjourney alike.

## Negative constraints — phrasing is family-specific

**Scope: banned content only** — things that must not appear in the frame (watermark,
signature, extra text, extra logos, any documented banned list). Process instructions —
"change only X", "do not redraw the logo", "do not import the reference's background" —
name no absent object and stay literal on every model. The two buckets: brief.md.

For banned content the list never changes; **how it is phrased depends on the family,
and getting it backwards summons the thing you excluded.**

| Family | Negative channel | How to phrase an exclusion |
|---|---|---|
| Diffusion / flux-class | a negative-prompt field the sampler steers away from, where the model has one | state the negation directly in that field: "lens flare, text" |
| Reasoning (Nano Banana) | **none — there is no subtractable reverse vector** | restate each exclusion as the positive state that excludes it |
| GPT-Image | no field, but OpenAI's guidance allows stated exclusions in the prompt | either works; **prefer the positive restatement** — see below |
| Midjourney | `--no` | bare nouns after `--no`; never "no X" or "without X" in the prompt text, which can summon X |
| Chat apps, any model | none exposed | positive restatement in the prompt |

**On GPT-Image the two approaches are not equally reliable.** Direct exclusions work
for text. For *objects the model invented on its own*, positive restatement is what
removes them: a real sportswear logo kept appearing on shoes nobody had described, and
"plain unbranded white sneakers" cleared it where naming the brand to exclude it would
have put the brand back in context (observed on 2.5, small sample, 2026). Default to the positive state; reach for a direct
exclusion only when no positive phrasing exists, and keep it short and last.

For a model with no negative channel, write the world you want rather than the one you
don't:

| Instead of | Write |
|---|---|
| "no watermark, no signature" | "a clean, unmarked lower-right corner" |
| "no logos on the wall" | "a bare plaster wall" |
| "no people in the street" | "an empty street at dawn" |
| "no text anywhere" | "unlabelled surfaces throughout" |

Google's own Nano Banana guidance is explicit — *describe what you want, not what you
don't want*. Naming the unwanted thing puts it in the model's context, and a model with
no way to subtract it may render it. When a positive restatement is genuinely
impossible, keep the negation short and place it last. The Nano Banana 3 guide relaxes
this a little: positive framing stays the default, with short exclusions ("no logos, no
watermarks") allowed. The exception runs the other way on transparent output, below.

## Transparent output — a setting first, then wording

Two families return a real alpha channel, and only when the **setting** is on:

| Family | Setting | Format |
|---|---|---|
| Nano Banana 3 | `background: transparent` | PNG only |
| GPT-Image-2.5 and 2.6 (Flare and Sunburst) | `background: transparent` | PNG or WebP, never JPEG; on 2.6 also SVG, not GIF |

Ideogram 4 is also listed with native transparency; check its own setting. Every other
model here, Nano Banana 2.1 / 2 / Pro included, paints a backdrop or a checkerboard when
asked for "transparent": use the flat-backdrop route in
[scenes.md](scenes.md#cutout-destined-assets-subjects-that-will-be-background-removed).

- **Name the setting in the deliverable** ("Settings outside the prompt"), on the first
  render and on every edit. In the Gemini app and ChatGPT there may be no control to
  set: ask in words, then check the file, and fall back to the flat backdrop if it comes
  back opaque.
- **The prompt can cancel the setting.** OpenAI: prompt instructions take priority, so a
  described backdrop, scene or floor may be painted instead of transparency. Describe the
  subject only, then "isolated on a transparent background". Never combine it with the
  flat-backdrop clause.
- **Exclusions split by family.** On Nano Banana 3 never write *checkerboard*, *white
  background* or *solid background*, **not even as "no white background"**: Google says
  the words alone can paint the pattern or leave fringes. On GPT-Image the same
  exclusions are sanctioned, and OpenAI's own examples use them: "no solid backdrop, no
  checkerboard, no halos or fringing".
- **State the edges and the gaps:** "crisp silhouette, generous margin on all sides, the
  space inside the handle is transparent".
- **Shadow is a choice, so state it.** "No cast shadow" is the default. Nano Banana 3 can
  also render "a soft, semi-transparent contact shadow" when the asset must drop in
  already grounded and its composite light is known.
- **Glass, smoke and hair:** say what is see-through ("a crystal goblet, semi-transparent
  in the alpha channel"). Alpha stores coverage, not refraction, so expect some color
  spill and view it over the real background.
- **Check the file, not the preview.** An RGBA PNG can be 255 everywhere. Measure the
  alpha range, and treat values under 16 as empty.

## Chat apps vs APIs — what moves into the prompt

In ChatGPT and the Gemini app most settings an API exposes do not exist. Whatever the
surface cannot set goes into the prompt text:

- **Ratio and size intent** — "a 4:5 vertical image", in the prompt, every time.
- **Exclusions** — positive restatement; there is no negative field.
- **References** — attach them and name them in order: "the first image is the person —
  identity only; the second is the product — place it as-is."
- **Edits** — in the same conversation, with the image to change attached or selected;
  a new chat loses the image as context. Mechanics: iterate.md.
- **Paste the prompt whole and ask for it to be used as written.** A chat assistant may
  rephrase a prompt before generating; if locked details come back changed, say so in
  the next turn and restate them.

## Nano Banana specifics

- A reasoning model: it **plans the composition before rendering**. Give it the *why*
  of the image — it uses intent.
- **Two modes; mode confusion is the top failure.** *Generation* (from scratch — full
  creative direction) vs *editing* (upload, describe **only what changes**, and name
  what must stay: "keep the character, lighting, and background exactly as they are").
- **Name your references.** Assign names ("the character 'X' from Image 1"); named
  references hold consistency across iterations.
- Put **ratio and resolution at the end of the prompt** ("4:5 vertical, 2K output")
  even when they are also set elsewhere.
- For grounded infographics, describe the *organization*, not just the topic: "a
  timeline", "a flowchart with 4 stages", "a comparison table".
- **Common to 3 and 2.1:**
  - **No 0.5K rung.** Drafts start at 1K. Judge and ship text-bearing images at 2K:
    small text could blur at 1K on 2.1, and 3 has not been re-tested here.
  - **Ratios reach `4:1`, `1:4`, `8:1` and `1:8`** on top of the `21:9` … `9:16` set.
  - **No seed on Google's API** (fal's hosted endpoints expose one). Repeatability
    comes from the anchor block and named references.
  - **Thinking level** (`minimal | medium | high`, default `medium`) is an API setting,
    not prompt text: `high` for dense text, complex layouts and layer splits, `minimal`
    for throwaway drafts. It is billed as output tokens.
- **Moving a series between versions** is a change inside one family: the style anchor
  block stays, but re-check exposure and character likeness on the first render before
  continuing the series.

### Nano Banana 3

`gemini-nano-banana-3`, released 2026-12-08. The basic encoding is unchanged (full
sentences, positive framing, ratio at the end), so a 2.1 prompt carries over. Google's
guide for 3 adds these habits:

- **End every edit with a keep clause:** "Keep the architecture, lighting, rug and camera
  angle unchanged. Change nothing else." One change per turn.
- **Point at one unambiguous element** — by position ("the pendant lamp on the left"), by
  reference number, or by a colored mark drawn on a copy ("circled in red", then "remove
  all drawn marks").
- **Give exact colors as HEX** beside the color's name ("warm terracotta #C86D49"), and
  name the font or attach a specimen of it. Proprietary fonts fall back to the closest
  match.
- **Quote every string that should appear.** Unspecified small text invites filler copy.
- **Name every light source** when phantom light shows up: "lit only by the amber lamp".
- **Branch, don't chain.** Draft at 1K–2K, take variants one or two edits off the
  sharpest approved master, and upscale last.
- **4K and 8K are upscales.** Google describes 1K and 2K as the native sizes. Approve the
  image there first. An 8K PNG runs to roughly 100 MB, so it is for print or large
  format, never for a web asset.

What it can return besides a flat image. Availability differs by surface, so confirm the
user's tool has it before planning around it:

| Output | How to ask | Where |
|---|---|---|
| **Transparent PNG** | `background: transparent` plus isolated-subject wording — see *Transparent output* | Gemini app, Google API, fal |
| **Cutout from a photo** | "Extract only the red espresso machine onto a transparent background", then either "keep its original position and scale" or "center it with even margins" | same |
| **Layer split** (a clean background plus aligned transparent layers) | template below | Google API; other Google tools vary. fal documents no layer output |
| **Layered SVG** (live text, embedded image plates) | say "layered" and "editable text"; quote each text block with its role, font and HEX | Google API, Google Flow |
| **Masked edit** | a black-and-white PNG the size of the base image, white = editable; cover the old object's shadow and reflection too | Google API, fal's edit endpoint |

**Layer split template.** Name every element to separate, since whatever is unnamed stays
baked into the background. Match the source's ratio, use `high` thinking, and leave the
background setting unset: `transparent` would empty the base layer too.

> Decompose this 16:9 image into 3 aligned layers on the original canvas: Layer 1, the
> clean inpainted [background] with [the subjects] removed; Layer 2, a transparent PNG of
> ONLY [the midground], with the part hidden behind [the subject] reconstructed; Layer 3,
> a transparent PNG of ONLY [the subject]. Keep every layer at its exact original position
> and size.

Each layer is billed as its own image. The background layer is regenerated across the
whole frame, so pixels that must stay exact come from the original.

## GPT-Image specifics — Flare and Sunburst (2.5 and 2.6)

**On an API, the quality tier picks the version: 2.5 at `low` and `medium`, 2.6 at
`high`, `xhigh` and `max`**, where both cost the same. Exceptions are under *Which
version: 2.5 or 2.6*. ChatGPT runs 2.6 on every plan since 2026-11-04; no way to pick 2.5 there is documented.
Everything here holds for both unless a line says 2.6.

- **Two modes.** *Flare* is the smaller, faster model; *Sunburst* is for demanding detail,
  layout and edit accuracy, at the cost of longer renders. API prices are the same for
  both, so the choice is latency and fidelity, not budget.
- **Quality tiers:** `low | medium | high | xhigh | max | auto`. On an API, **always
  name a tier** — `auto` re-picks it per request, and the bill with it. `low` for
  ideation, `medium` as the production default, `high` for dense or small text, detailed
  infographics and identity-sensitive work, `xhigh`/`max` only for print-size output. A
  `high` render on 2.6 costs about four times a `medium` one on 2.5, so keep it for the
  final. In ChatGPT there is no tier to set; ask for the
  detail in words.
- **Complexity (2.6, API):** `low | medium | high`, default `high`. It sets how much the
  model plans; quality sets how finely it renders. They are separate dials, so move one at
  a time.

  | Job | Complexity |
  |---|---|
  | Most edits: one detail, a background, a sign | `low` — faster, and OpenAI warns that higher levels can bring unwanted changes |
  | Dense text, many elements, objects that relate to each other, or a prompt that leaves design choices open | `high` |
  | The prompt already fixes layout, text and style | any; expect little visible difference |

  A wrong layout is a complexity or prompt problem. A right layout with mushy small text is
  a quality problem.
- **Count objects in the output.** In one test 2.6 got an exact fruit count right in 2 of 4
  renders, and 2.5 in 3 of 4 (UnificAlly, small sample, 2026). State counts as "exactly
  seven apples in one row", then check.
- **No seed, no negative field, no fidelity dial.** Each call varies on its own;
  reference images are always processed at high fidelity.
- **Sizes:** custom `WxH` in multiples of 16, max edge 3840, aspect between 1:3 and
  3:1. `1024x1024`, `1536x1024` and `1024x1536` are recommendations, not an enum —
  4:5 and other custom ratios work.
- **Transparent output** works on both modes, for generations and edits: set
  `background: transparent` with PNG or WebP (or SVG on 2.6), and describe the subject alone. Rules:
  *Transparent output* above. OpenAI's own wording for a cutout from a photo: "Isolate it
  on a fully transparent background. Centered product, crisp silhouette, no halos or
  fringing. Preserve product geometry and label legibility exactly. Do not restyle the
  product."
- **Editing** takes up to 16 reference images, referenced by index. Two ways to point at
  a region, never both at once:
  - *Mask* — a hard boundary for the edit.
  - *Markup* — circles, arrows or notes drawn over the photo. In ChatGPT, draw on the
    image. On an API it is a separate transparent PNG with the photo's exact pixel size.
    Name the mark, the change, what stays, and ask for the mark to go: "Recolor the
    striped vase inside the red circle to solid cobalt blue ceramic. Keep its shape, the
    dried stems and the rest of the kitchen unchanged. Remove the red circle."

  Neither guarantees the rest is pixel-identical. When it must be, composite the approved
  change into the original.
- **Word order is visual weight.** Focal subject in the first sentence, constraints
  last.
- **Text discipline:** exact copy in quotes or ALL CAPS; spell tricky words and brand
  names letter by letter ("the word 'ANTHROPIC': A-N-T-H-R-O-P-I-C"); close with a
  hard stop: "Render this text verbatim. No extra characters. No duplicate text."
- **Multi-image composites:** reference by index and describe the interaction
  ("apply Image 2's style to the subject of Image 1").
- On an API, ask for **four variants** when exploring; pick and edit rather than
  re-prompting from zero.

### SVG and GIF output (2.6)

| Output | Where | Settings | The prompt says |
|---|---|---|---|
| **SVG** | API only; no source confirms it in ChatGPT | `output_format: svg`, one image per request; `background: transparent` allowed | "clean, vector-like shapes, a strong silhouette, flat color, minimal strokes, no gradients unless essential", and that it must read at small sizes |
| **Looping GIF** | ChatGPT (ask for a looping animation), API | `output_format: gif`; 2–16 frames (default 9); 20–2000 ms each (default 200); small frames such as 512×512; no transparency | one small motion, a starting pose to return to, whether the camera moves, and that it loops |

- **SVG suits logos, icons and flat illustration.** Not photos, texture or fine detail. It
  is static: no scripts, no embedded images. The model redraws the design as paths, so
  check every letter, and never use it to redraw a real logo the user already has.
- **GIF template:** "[Subject] in [setting], starting [pose]. It slowly [motion], then
  returns to its starting pose. Keep [the prop] in [its place] and the camera still. Make
  the motion loop smoothly." Nine frames at 200 ms last 1.8 seconds, which fits one
  gesture and not a story.

### Which version: 2.5 or 2.6

| Tier (API) | Version | Why |
|---|---|---|
| `low`, `medium` | **2.5** | 2.6 uses about 4.2× and 3.3× the tokens: ~$0.025 and ~$0.043 at 1024×1024, against ~$0.006 and ~$0.013 |
| `high`, `xhigh`, `max` | **2.6** | same price, with sharper detail and cleaner small text |

**Use 2.6 at `low` or `medium` too** when one of these applies. Say which, and give the
price difference, before switching:

| Situation | Why 2.6 |
|---|---|
| A looping GIF, or an SVG from GPT-Image | 2.5 cannot output either |
| Fine print, or skin, fabric or material in close-up, below `high` | sharper detail; 300 of 300 poster characters right, against 292 on 2.5 |
| A crowded layout, or an open brief, that 2.5 keeps getting wrong | `complexity: high` plans the composition first |
| A final above 2560×1440 | OpenAI calls that range experimental on 2.5 and says nothing of the kind for 2.6 |
| A markup edit through fal | fal takes the overlay on 2.6 only; OpenAI's API takes it on both |
| Edits on 2.5 Sunburst keep drifting | worth one try on 2.6 Sunburst, but the evidence is split (below) |
| The user asks for it, works in ChatGPT, or is continuing a 2.6 series | keep what they have |

**Stay on 2.5 at `high` and above** when:

- **The image joins a series tuned on 2.5.** 2.6 renders sharper and less retouched, which
  shows beside older images.
- **2.6 keeps getting an exact count wrong.** 2.5 counted objects more reliably in the same
  small test.

**From a 2.5 draft to a 2.6 final.** There is no seed to carry over, and the words alone
give a new composition. Send the approved draft as the input image and ask for the same
picture ("keep the composition, framing, colors and text exactly; render at higher
detail"), then compare the two. The input image adds a little to the bill.

**Edits are unsettled.** One test measured less drift on 2.6 Sunburst over three chained
edits, another less drift on 2.5 in a single background swap. Both are vendors with one or
two runs per case, so compare the product's label with the original either way.

**Moving a prompt to 2.6:** keep it as it is, then adjust quality or complexity, one at a
time.

## Midjourney specifics

Facts as of V8.2, the default since 2026-07-24 (V8.0 retired the same day).

- **Prompt shape:** describe it like a photograph to a skilled cinematographer —
  subject first, then details, context, style and technique, parameters last. Around
  50–150 tokens; past that you are over-specifying.
- **Parameters** (append after the description):

  | Parameter | Range / default | Use |
  |---|---|---|
  | `--ar W:H` | integers; ≤14:1, ≤4:1 with `--hd`; default 1:1 | always set it |
  | `--raw` | off | literal control; the default for photoreal and brand work (V7 spelled it `--style raw`) |
  | `--s` | 0–1000, default 100 | lower = closer to the prompt, higher = more Midjourney taste |
  | `--c` | 0–100, default 0 | spread across the four results; raise it when exploring |
  | `--w` | 0–3000, default 0 | unconventional aesthetics; rarely on brand work |
  | `--exp` | 0–100, default 0 | extra detail and tone-mapping; 10–25 is the useful band |
  | `--no` | — | the negative channel: bare nouns, comma-separated |
  | `--sref` + `--sw` | `--sw` 0–1000, default 100 | style reference by image or code; the series lock |
  | `--p` | — | the user's personalization profile or a named moodboard |
  | `--iw` | 0–2, default 1 | weight of image prompts placed at the start |
  | `--hd` | off | native 2048px; inpaint or outpaint on an HD image drops it to SD |
  | `--seed` | — | near-identical on V8, not exact |
  | `--v` | 8.2 | pin it, so a default change cannot change a series |
  | `--tile` | off | seamless repeating patterns; works on V8.1 and V8.2 (and V7), not with the Edit model |

  `--q` is not supported on V8.2.
- **References.** Image URLs at the start of the prompt are content references,
  weighted by `--iw`. `--sref` carries style only. Since 2026-08-27 the **Edit model**
  takes up to four references and written edit instructions, plus inpainting and
  outpainting, on V8.1/V8.2 (`--edit` on Discord); it replaced Omni Reference
  (`--oref`), Character Reference (`--cref`) and Retexture. Midjourney is not
  character-consistent by design — identity-critical work routes elsewhere (roster.md).
- **Text:** a single word or a 2–4 word phrase in quotes. Long or small text fails;
  composite it in an editor instead.
- **Series consistency:** the verbal anchor block *and* a fixed parameter string —
  `--v`, `--raw`, `--s`, `--sref`, `--sw` — stamped together. Either alone drifts.
- **Exploration:** every job returns four images; raise `--c` for spread. Draft mode on
  the web app is the cheap rung where it is available.

## A model not listed here

Identify the family from the model's own documentation, then encode for it:

1. **Does it expose a negative-prompt field?** Phrase banned content there, diffusion
   style.
2. **Does its maker say to describe scenes in natural language and edit
   conversationally?** Encode it reasoning-style: full sentences, positive restatement.
3. **Does it take a parameter syntax?** Learn the syntax for ratio, style reference and
   exclusions before writing anything.

When the docs do not say, use the **safe defaults**, which hold on every family: full
sentences, focal subject first, exact text in quotes, exclusions as positive states,
ratio in the prompt and in the settings, lighting as a measurement. Check the model's
size, ratio and reference limits before locking the size, and tell the user the model
is uncharacterized — the first pass is a calibration pass, and the brief should budget
for it.

## The cost ladder — draft cheap, finalize once

Never iterate at final quality or final size:

1. **Explore at the bottom.** For composition, idea and pose — nothing else is
   judgeable yet.
   - APIs: production drafts on FLUX.2 klein or schnell, several per prompt;
     promotional on GPT-Image-2.5 Flare at `low` with four variants, or Nano Banana 3
     at 1K with `minimal` thinking. A GPT-Image final at `high` moves to 2.6, with the
     approved draft as its input image.
   - Midjourney: standard (SD) renders with `--c` raised; Draft mode where available.
   - Chat apps: every generation spends plan quota — explore with short L1 prompts and
     ask for variations before writing the L2 prompt.
   - Exception: dense text is illegible at the bottom tier — judge text-heavy slides at
     `medium` from the start.
2. **Iterate in the middle.** Pick the winner; surgical preserve-list edits at
   `medium` / 1K / SD until the image is *right* (iterate.md).
3. **Finalize exactly once at the top.** One render at `high` / 2K / `--hd` of the
   approved composition — only if the image contains small text or a face, or is going
   to print — and only on the user's yes. Everything else ships at the middle tier; a
   feed cannot tell the difference at thumbnail size.

**A model switch reopens the ladder.** "Finalize once" assumes one model start to
finish; moving a tuned prompt to another family costs a fresh round of exposure and
framing passes. Budget them, or do not switch mid-series.

**Stop-loss:** five edits without landing it means the prompt is wrong, not the model
(iterate.md).

---

### Sources consulted

- [Google DeepMind — Nano Banana prompt guide](https://deepmind.google/models/gemini-image/prompt-guide/)
- [Google Cloud — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)
  (edit habits, transparency, layers, layered SVG, native vs upscaled sizes; read 2026-12-23)
- [Google — Gemini API image generation](https://ai.google.dev/gemini-api/docs/image-generation)
  (Nano Banana 3 and 2.1: resolutions, thinking levels, alpha rules, layers, masks; read 2026-12-23)
- [Google Cloud — Transparent images and layers](https://docs.cloud.google.com/gemini/platform/models/capabilities/transparent-images)
  (words to avoid even negatively, per-layer billing, glass and smoke limits; read 2026-12-23)
- [Google — Nano Banana 3 in the Gemini app](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)
  (transparent backgrounds in the app; read 2026-12-23)
- [Google Cloud — Gemini Nano Banana 2.1](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/nano-banana-2-1)
  (ratios, unsupported `seed`; read 2026-10-12)
- [Google — Nano Banana Pro prompting tips](https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/)
- [OpenAI — Image prompting guide](https://developers.openai.com/api/docs/guides/image-prompting)
  (2.6: Flare vs Sunburst, complexity, SVG, GIF, markup, reference roles; read 2026-12-23)
- [OpenAI — Image generation guide](https://developers.openai.com/api/docs/guides/image-generation)
  (sizes, quality tiers, transparency, GIF limits, 2.6 and 2.5 token tables; read 2026-12-23)
- [OpenAI — Introducing Images 2.6](https://openai.com/index/introducing-images-2-6/)
  (every ChatGPT plan, GIFs, low complexity for most edits; read 2026-12-23)
- [UnificAlly — GPT Image 2.6 vs 2.5](https://unifically.com/blogs/gpt-image-2.6-vs-2.5)
  (vendor test, 22 renders: text, counts, one product edit; read 2026-12-23)
- [getimg.ai — GPT Image models compared](https://getimg.ai/blog/gpt-image-2-6-vs-2-5-vs-2-vs-1-5-comparison)
  (vendor test, one run per model: portraits, posters, three chained edits; read 2026-12-23)
- [OpenAI Cookbook — Transparent image assets](https://developers.openai.com/cookbook/examples/multimodal/transparent-image-assets-for-campaigns-and-presentations)
  (both 2.5 modes support transparency; the prompt outranks the setting; read 2026-12-23)
- [OpenAI Cookbook — GPT Image models prompting guide](https://developers.openai.com/cookbook/examples/multimodal/image-gen-models-prompting-guide)
- [Axios — ChatGPT Images 2.5, 2026-09-08](https://www.axios.com/2026/09/08/exclusive-hands-on-with-chatgpts-new-image-editor)
  (rollout to every ChatGPT tier)
- [Midjourney — Parameter list](https://docs.midjourney.com/hc/en-us/articles/32859204029709-Parameter-List)
  (refused automated reads on 2026-10-02; the Midjourney facts above come from the two
  guides below — confirm in-app)
- [Blake Crosley — Midjourney 8.2 guide](https://blakecrosley.com/guides/midjourney)
  (V8.1/V8.2 dates, Edit model, parameter ranges, read 2026-10-02)
- [gradually.ai — Midjourney parameters](https://www.gradually.ai/en/midjourney-parameters/)
- [AlphaSignal — Midjourney V8 seamless tiles, 2026-09-24](https://alphasignal.ai/news/midjourney-s-v8-drops-seamless-tiles-smarter-edits-and-live-style-previews)
  (`--tile` on V8.1/V8.2)
- [Black Forest Labs — FLUX.2 prompting guide](https://docs.bfl.ml/guides/prompting_guide_flux2)
  (word order, prompt length)
- [fal — Prompting GPT Image 2](https://fal.ai/learn/tools/prompting-gpt-image-2)
- [fal — FLUX.2 klein user guide](https://fal.ai/learn/devs/flux-2-klein-user-guide)
- [Segmind — GPT Image 2.5 Flare and Sunburst, tested](https://blog.segmind.com/gpt-image-2-5-api-the-ultimate-guide-to-flare-and-sunburst/)
  (the 14-call small-text test)
- [Artificial Analysis — image model leaderboard](https://artificialanalysis.ai/image/models)
