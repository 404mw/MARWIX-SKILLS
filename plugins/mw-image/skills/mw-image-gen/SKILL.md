---
name: mw-image-gen
description: Execute AI image generation or editing by calling fal.ai or OpenAI - the execution half of the mw-image-prompt pipeline. Use ONLY when the user explicitly asks to generate, render, or edit an image now ("generate it", "run the prompt", "make the image", "image-gen this"); never trigger from general talk about images, prompts, or art direction (writing prompts is the mw-image-prompt skill's job), and never call the API without stating the cost and getting the user's go-ahead first.
argument-hint: "[prompt deliverable, prompt file, or asset to generate]"
---

Execute image generation against fal.ai or OpenAI: take a prompt deliverable, call the
endpoint it names, save images plus JSON sidecars, convert approved masters to web
formats. This skill decides nothing creative: engine, size, prompt, and iteration
doctrine come from upstream (a prompt-authoring skill such as `mw-image-prompt`,
otherwise the user). It is portable: no project facts, no credentials, no default sizes.

**Two providers, and the deliverable must name which.** `--provider fal` (the default)
covers the whole roster. `--provider openai` reaches the GPT-Image models through
OpenAI's own Images API instead of fal's hosted copy. They are not interchangeable:
the model id is spelled differently, billing works differently, and the parameters
differ. [references/endpoints.md](references/endpoints.md) carries both.

## Hard gates (all three, every time)

1. **Explicit request only.** Generation spends the user's money. Run only when the
   user has explicitly asked to generate/edit an image in this conversation. An
   approved plan that includes generation counts; "here's a prompt" alone does not.
2. **Cost statement before every batch.** Before each script run, state: provider,
   model, size, count, and estimated cost (unit price from [references/endpoints.md](references/endpoints.md);
   for megapixel-priced models compute from the exact locked dimensions). Wait for the
   user's go-ahead. One approval covers one stated batch, not the session.
   **Nano Banana 3 and 2.1 on fal are billed per token too**: quote the representative
   per-image figure from the row as an estimate, and say that it is one. Nano Banana 3
   returns its actual cost afterwards, so report that; 2.1 has no usage block.
   **GPT-Image-2.6 on fal is billed per token as well**: quote the row's estimate for the
   exact size and quality, never a 2.5 figure, and add reference images on an edit. fal
   documents no usage block for it, so the final cost shows only in the fal dashboard.
   **On `--provider openai` the price is per token, so an exact figure does not exist
   before the call.** State a range and a ceiling instead, from the quality tier's
   observed output-token count, and say plainly that it is a range and why. Always pass
   `--quality` explicitly there: OpenAI defaults to `auto`, which re-picks the tier —
   and the bill — per request, and identical requests can then vary by 8× or more. The script
   refuses to run without it. After the batch, report the **measured** spend from the
   response's `usage` block, not the estimate (see *Verify before reporting done*).
3. **The key stays in the environment, and this skill runs locally.** The script reads
   `FAL_KEY` or `OPENAI_API_KEY` from env itself, whichever the provider needs. Never ask
   for a key, accept it as an argument, echo it,
   or write it to any file. If the user pastes a key into chat, tell them to store it as
   an env var instead, and that a pasted key now lives in that conversation's history and
   should be rotated at once.
   **In a hosted chat interface with no local environment** — a web or mobile client
   where the only way to supply a key would be to type it into the conversation - do not
   proceed. Say that generation belongs on their own machine, that pasting a key into a
   hosted chat puts it somewhere they cannot retract it, and offer the prompt-writing
   half instead. Never accept a key as a workaround for a missing environment.

## First run — setting up the key

Each provider needs its own key, and only the one being used. If it is missing, walk the
user through this instead of stopping at the error. Never carry out step 2 for them, and
never ask them to paste a key into the chat.

1. **Create a key.** fal: `https://fal.ai/dashboard/keys` — `API` scope is enough;
   `ADMIN` is not needed and should not be used here. OpenAI:
   `https://platform.openai.com/api-keys` — a project key scoped to the project you
   want billed, not a legacy user key.
2. **Put it in the environment**, never in a file this skill can read:
   - Windows: `setx FAL_KEY "<key>"` · `setx OPENAI_API_KEY "<key>"`
   - macOS/Linux: add `export FAL_KEY="<key>"` or `export OPENAI_API_KEY="<key>"` to
     `~/.zshrc` or `~/.bashrc`
   Then open a new terminal, or restart the app. A process that is already running keeps
   the environment it started with, so an in-place edit will not reach it.
3. **Cap the spend — the two providers differ here, and it matters.**
   - **fal** bills prepaid credits and has no spend-cap setting, so the credit balance is
     the only hard ceiling that exists. Fund it small.
   - **OpenAI** bills postpaid against a payment method, so an unset limit is not a
     ceiling at all. Set a monthly budget and a usage limit under *Settings → Limits*
     before the first run. This is the more important of the two: on fal an empty balance
     stops the bleeding by itself; on OpenAI nothing does.

   Say this plainly either way: gate 2 above is an instruction this skill follows; the
   provider-side limit is the part that cannot be argued with.
4. **Confirm it is set without revealing it.**
   `node -e "process.exit(process.env.FAL_KEY?0:1)"` — or `OPENAI_API_KEY` — exits 0 when
   present. Report set/not-set only, never echo the value, not even truncated.

## Procedure

1. **Assemble the locked inputs.** From the prompt deliverable (preferred) or the
   user: provider, exact endpoint id, generation size (pixel `WxH`, or aspect + resolution
   for the nano-banana family), full prompt text including negative constraints,
   count, and output location. A deliverable names a *model* ("FLUX.2 pro",
   "GPT-Image-2.5 Flare"), not an endpoint: map it to its id in
   [references/endpoints.md](references/endpoints.md), and if the model has no row
   there, say so rather than picking a neighbour. Missing model or size means routing
   wasn't finished: if a prompt-writing skill exists, complete its deliverable first;
   otherwise ask. Never substitute a default size or a "probably fine" model.
2. **State the cost and get approval** (gate 2).
3. **Write the prompt to a file** (scratchpad or the output dir), then run:

   ```
   node <skill-dir>/scripts/generate.mjs --model <fal-id> --prompt-file <path> \
        --size WxH --count N --out <dir>
   ```

   Nano-banana family: `--aspect W:H --resolution <tier>` instead of `--size`. The tiers
   differ by version: Nano Banana 3 (`google/nano-banana-3`) `1K|2K|4K|8K`, 2.1
   `1K|2K|4K`, 2 `0.5K|1K|2K|4K`.
   Edits: the `/edit` endpoint id plus `--image <path-or-url>` (input image), prompt
   file contains the edit instruction with its full preserve list.

   **OpenAI path** — add `--provider openai`, use the hyphenated model id, and pass
   `--quality` explicitly:

   ```
   node <skill-dir>/scripts/generate.mjs --provider openai --model gpt-image-2.5-flare \
        --prompt-file <path> --size 1024x1280 --quality low --count N --out <dir>
   ```

   Edits there go to `/v1/images/edits` as multipart automatically — same `--image`
   flag. `--seed`, `--steps` and `--negative-file` have no equivalent and the script
   says so rather than dropping them silently; a negative file's text is appended to
   the prompt as stated exclusions. A model id spelled for the wrong provider is
   rejected before the call, not after.
   **Transparent background** — add `--background transparent` when the deliverable asks
   for a native-alpha cutout. It works on every `gpt-image` model, on both providers and
   for edits too, and on Nano Banana 3; any other model is refused before the call. Pass
   it again on every edit. Before spending, read the prompt: if it describes a backdrop,
   floor or scene, or carries the "solid uniform … background" clause, send it back to
   the prompt skill, because the prompt can override the setting.

   ```
   node <skill-dir>/scripts/generate.mjs --provider openai --model gpt-image-2.5-flare \
        --prompt-file <path> --size 1024x1024 --quality medium \
        --background transparent --out <dir>
   ```
   **GPT-Image-2.6 extras** — if the deliverable says only "GPT-Image", use 2.5 at
   `low` and `medium` and 2.6 at `high` and above, and name the version in the cost
   statement; a version it does name is kept. These need a 2.6 id, except `--markup`, which 2.5 also takes with `--provider openai`. Pass
   them only when the deliverable names them:
   - `--complexity low|medium|high`: planning before drawing. The API default is `high`;
     OpenAI recommends `low` for most edits.
   - `--format svg`: an editable vector file. Say in the cost statement that writing the
     vector is billed on top of the image.
   - `--format gif [--frames N] [--frame-ms N]`: a looping animation. `--size` is per
     frame, and there is no price table, so say the cost is unknown before the first run.
   - `--markup <png>`: on an edit, a transparent PNG of circles or arrows the same pixel
     size as the first `--image`. The prompt says what changes there and asks for the
     marks to be removed.

   Rules and costs: [references/endpoints.md](references/endpoints.md#26-settings-the-script-exposes).
   Param quirks per endpoint: [references/endpoints.md](references/endpoints.md).
4. **Report and record.** Each image gets a `.json` sidecar (params, seed, request
   id) written automatically. Tell the user the file paths and seeds; a seed worth
   reusing belongs in the deliverable/notes, since sidecars stay next to the images.
5. **Iterate by editing, not re-rolling.** Near-misses go through the matching
   `/edit` endpoint with a preserve-list edit instruction (the prompt-writing skill's
   doctrine governs how those are written). Stop-loss: five failed edits means the
   prompt is wrong; hand back to prompt-writing instead of paying for edit six.
6. **Convert approved masters** when the user approves an image for use. Formats,
   qualities, and any downscale come from the host project's asset contract, never
   from this skill:

   ```
   uv run <skill-dir>/scripts/convert.py --input <file-or-dir> --formats webp,avif \
          --quality 82 [--resize WxH] [--out-dir <dir>]
   ```

## Verify before reporting done

A generation run fails quietly: a short batch looks like a finished one, and a missing
sidecar only hurts months later. Run this before telling the user the batch is done.

1. **Count.** The number of images returned equals the number named in the approved
   cost statement. A partial return is a failure, not a result - say which index is
   missing rather than presenting the survivors as the batch.
2. **Spend.** Actual cost matches the estimate that was approved. If it exceeded,
   report it before generating anything else; one approval covered one stated batch.
   On `--provider openai` and on Nano Banana 3 the actual cost is not a guess: the
   sidecar's `usage` block and `estimated_cost_usd` carry it per image, and the script prints a batch total.
   Report that measured number, not the range you quoted beforehand.
3. **Sidecars.** Every saved image has its `.json` beside it, carrying provider,
   params, seed, request id and — on the token-billed path — the raw `usage` block.
   An image without a sidecar cannot be reproduced, re-edited or re-priced later.
   Keep the raw block rather than only the dollar figure: the rates move, and a
   transcribed total cannot be checked against anything once the run is gone.
4. **Dimensions.** Output size and ratio match what the brief specified, not what the
   engine defaulted to. Engines silently substitute their nearest supported size. The
   script now reads the returned image's own header and warns on any mismatch, but
   check the sidecar's `image.width`/`height` against the brief yourself — a cropped
   deliverable is the failure this catches.
5. **Transparency.** When it was requested, the script decodes the PNG and prints how
   much of the frame is empty; the sidecar keeps it as `image.alpha`. "No pixel is
   empty" means the background was painted: report it as a miss, not a cutout. Then look
   at the image over the real background for fringes, filled gaps and a painted
   checkerboard, which the number cannot show.
6. **SVG and GIF.** Open the file. An SVG must render, and its text and shapes must match
   the brief; a GIF must really move and return to its first pose. For an SVG on OpenAI,
   report the `svg_usage` tokens beside the measured image cost, which excludes them.
   `convert.py` takes neither format; an SVG or GIF ships as it is.
7. **Conversions.** Every converted master still has its original beside it. Convert
   adds a format; it never replaces the master. WebP and AVIF both keep the alpha channel.

## When it fails

| Symptom | Meaning | Fix |
|---|---|---|
| `FAL_KEY is not set` / `OPENAI_API_KEY is not set` | env var missing in this process | walk them through **First run — setting up the key** above; a var set in another window needs a restart to reach this one |
| `401` | key invalid or revoked | user checks/rotates the key in that provider's dashboard |
| `422` + validation detail | wrong params for this endpoint family | check the endpoint's row and family rule in [references/endpoints.md](references/endpoints.md) |
| `404` | endpoint id wrong | re-verify the id with the probe procedure in endpoints.md |
| `--provider openai takes the hyphenated…` | the fal slash path was passed to OpenAI, or the reverse | the two providers spell the same model differently; take the id from the row matching the provider in endpoints.md |
| `--quality is required on --provider openai` | no tier named, so OpenAI would pick one | name the tier the cost statement was approved for |
| `--complexity` / `--format svg` / `--format gif` `is supported on gpt-image-2.6 only` | the deliverable names a 2.6 feature with another model | confirm the switch to 2.6, and restate the cost: `low` and `medium` cost more there |
| `--markup must match the first --image` / `has no transparent pixels` | the overlay was resized, or flattened onto the photo | export the annotations alone, at the photo's exact pixel size |
| OpenAI rejects `svg` or `gif` output | the project lacks access: SVG is gated, GIF is a preview | use fal's 2.6 text-to-image endpoint, or ask for access |
| `--background is supported on…` | the model has no transparent setting | reroute to a `gpt-image` model or Nano Banana 3, or have the prompt skill use the flat-backdrop route |
| `warning: transparency was requested but no pixel is empty` | the prompt described a backdrop, which outranks the setting | hand the prompt back to be reworded: subject only, "isolated on a transparent background" |
| `gpt-image sizes must be multiples of 16` / max edge / aspect / total pixels | the locked size is outside GPT-Image's published window | fix the size upstream in the brief — do not round it here; substituting a size is the prompt skill's decision, not this one's |
| `400` from OpenAI on an edit | reference image over 50 MB, or a mask that does not match the image's format and dimensions | re-export the reference; masks need an alpha channel and identical dimensions |
| `uv: command not found` / `'uv' is not recognized` | `uv` isn't installed | install `uv` (https://docs.astral.sh/uv/) before running the conversion step |
| AVIF save error | Pillow without AVIF | needs `pillow>=11.2`; uv resolves it from the script's inline metadata |

## Host-project contract

The host provides: the routing law (which engine and size per asset, typically via an
`mw-image-prompt` deliverable grounded in the project's art-direction docs), the output
location for masters and converted files, and the conversion spec (formats,
qualities, naming). The key for whichever provider the routing names — `FAL_KEY`,
`OPENAI_API_KEY`, or both — must exist in the environment, funded and capped at a level
the user chose deliberately. If any of these are missing, stop and say which one.
