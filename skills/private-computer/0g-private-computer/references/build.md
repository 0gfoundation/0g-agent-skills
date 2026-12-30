# 0G Private API: Build flow

Part of the 0g-private-computer skill. Read [SKILL.md](../SKILL.md) first: its ground rules apply
here, and it decides whether this is the right flow. This flow covers application code that calls 0G
models through the Router. It doesn't change the model you, the agent, run on and touches no
coding-tool configuration: a user's Claude or ChatGPT subscription stays in use.

## Setup

- **Key:** the user creates it at https://pc.0g.ai/dashboard/api-keys and sets it as an environment
  variable themselves, usually `ZG_API_KEY`. Your code reads the variable; you never see the value.
  Make sure `.env` files are in `.gitignore`. A variable set in the user's own terminal doesn't
  reach your shell, so a command you run gets the key only one of two ways, and the user picks:
  - **a)** the user runs `export ZG_API_KEY=<key>` in their terminal and starts you again from it;
    your commands then use `$ZG_API_KEY` without printing it.
  - **b)** you write the command or script, and the user runs it in their own terminal.

  Don't invent another way: no key file of your own, and no command that reads, prints or pipes the
  key.

- **Endpoint:** base URL `https://router-api.0g.ai/v1`, auth `Authorization: Bearer <key>`. If the
  client appends `/v1` itself, don't add it twice. The official OpenAI SDKs work once the base URL
  and key point at the Router. For the Anthropic-compatible messages API, see the
  [endpoint table](#endpoints-by-modality). A first working request:
  [Quickstart](https://pc.0g.ai/docs/quickstart.md); moving existing OpenAI code:
  [Migrate from OpenAI](https://pc.0g.ai/docs/migrate-from-openai.md).
- **Balance:** requests are paid from the Router balance, which the user funds on pc.0g.ai, never
  you. New accounts are in USD and add funds by card; a 0G account deposits 0G from a wallet
  instead, and those deposits are one-way and nonrefundable, so say so first. Steps and minimums:
  [Fund your account](https://pc.0g.ai/docs/fund-your-account.md). Funds in Compute Direct don't pay
  for Router calls.
- **Model:** list the candidates for the modality as in
  [List available models](../SKILL.md#list-available-models) and confirm one with the user before
  you write any code or files (they can compare candidates first in the Playground page for that
  modality). Recommend one and wait for the reply; don't pick it and ask afterwards. Then read that
  model's entry in `/v1/models` (its `*_capabilities` fields and, for images, `async_supported`) or
  open its page at `https://pc.0g.ai/models/<model-id>` for the exact endpoint, fields and code.
  Don't write endpoints or model ids from memory.
- **Trust mode:** send `X-0G-Provider-Trust-Mode: verified` or `private`, or rely on the key's
  default. Recommend `private` for sensitive data when the model supports it; the catalog's
  `tee_attested` is a hint, so check the model's page before relying on a mode. If the user needs
  Private (or Verified) and the model's page doesn't list that mode, stop: say so, and let the user
  pick another model or change the requirement. Never fall back to Standard on your own, and never
  send the data anyway. Private protects what is sent to 0G, not what you read first: see
  [What Private protects](../SKILL.md#answers-for-ask). What each mode guarantees:
  [Trust modes](https://pc.0g.ai/docs/concepts/trust-modes.md).
  - The key's mode is a floor: the header can match or strengthen it. A weaker header gets
    `403 trust_mode_mismatch`; send the key's mode or a stronger one, or let the user change the key
    on pc.0g.ai.
  - `503 no_provider_for_trust_mode`: no healthy route for this model meets the mode. Pick another
    model that lists the mode, or retry later, and keep the header.
- **Encrypted transit (optional):** separate from the trust mode. Test the model with a harmless
  prompt first and look for `X-0G-Encrypted-Transit-Status: encrypted` in the response. Only then
  send `X-0G-Encrypted-Transit: required`, which refuses unsealed requests rather than sealing them:
  a `403 encrypted_transit_mismatch` means the Router already received that prompt in plaintext (no
  provider did), so tell the user. See
  [Private mode](https://pc.0g.ai/docs/privacy/private-mode.md).
- **Check a response (optional):** on an unsealed request to a route that signs responses, send
  `verify_tee: true` and read `x_0g_trace.tee_verified`. `true` means the signer check passed, not
  that the signed content matches what you received; treat `false` as untrusted; a missing field
  means no verdict. For sealed requests the gateway checks the signature and `tee_verified` is
  omitted; on a stream, treat the text as unverified until the stream ends normally. How to check
  independently: [Verify a response](https://pc.0g.ai/docs/privacy/verify-a-response.md) and
  [Verification and TEE](https://pc.0g.ai/docs/concepts/verification-and-tee.md).
- **Provider (optional):** to pin one, list the model's providers as in
  [List available models](../SKILL.md#list-available-models) and send
  `X-0G-Provider-Address: <address>` from the row you pick. Billing still comes from the Router
  balance.
- **Cost:** a real request costs money. Before any request the user hasn't already approved the cost
  of, tell them the unit price from the catalog and an estimate (see the table below), and wait for
  their OK. The first request always needs one. Afterwards, point the user to usage at
  https://pc.0g.ai/dashboard/overview.

  | Modality                                       | Estimate from                                |
  | ---------------------------------------------- | -------------------------------------------- |
  | Text, image understanding, video understanding | Expected input and output tokens             |
  | Embeddings, decisions                          | Input tokens                                 |
  | Image generation and editing                   | Number of images                             |
  | Transcription                                  | Seconds of audio                             |
  | Text-to-speech                                 | Characters of input                          |
  | Video generation                               | Duration and resolution (the most expensive) |

  Ask once per task, not once per request: when the user approved a batch (for example 200 tickets
  at the quoted price), run it without asking again. Ask again if the count or the model changes.

- **If a request fails** (401, 402, 429, 5xx, a timeout, one model failing): don't retry blindly.
  Follow [Retries and timeouts](#retries-and-timeouts) and [Troubleshooting](troubleshooting.md);
  for a model that may be down, check https://pc.0g.ai/status first.

## Retries and timeouts

Paid requests are billed by what the provider actually ran, not by whether your connection stayed
open. So a timeout does not mean the request didn't happen.

| Situation                                                | Rule                                                                                                                                                                                                                                                                                             |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `400`, `401`, `402`, `403`                               | Don't retry until the request, key or balance has changed. The exception is `402 insufficient_balance_inflight`: retry briefly once other requests finish. See [Troubleshooting](troubleshooting.md).                                                                                            |
| `429`                                                    | Wait for the `Retry-After` header (seconds), then retry. Never retry in a tight loop. `credit_limit_exceeded` needs the key's limit to reset or be raised.                                                                                                                                       |
| `502`                                                    | Retry a few times with backoff, then stop; a provider may have recovered.                                                                                                                                                                                                                        |
| `503`                                                    | Don't loop. Check https://pc.0g.ai/status; use another model, or wait. Only `vault_unavailable` and `pay_gate_unavailable` are worth a retry with backoff.                                                                                                                                       |
| `500`                                                    | Don't loop. Report it with the `request_id` from the error body.                                                                                                                                                                                                                                 |
| A paid request times out (image, TTS, video submit)      | Don't resend automatically. The request may still have run and been billed. For a synchronous image, fetch the stored result free with `GET /images/results/{request_id}` (kept about an hour; the id is in usage history). Otherwise check usage first, tell the user, and ask before retrying. |
| An async job (image async, video) times out on your side | Keep polling the same job id. Don't submit again.                                                                                                                                                                                                                                                |
| Long text output                                         | Use `stream: true`; a long non-streaming request can end in `504 non_streaming_timeout`.                                                                                                                                                                                                         |

Each modality below lists only what is specific to it.

## Endpoints by modality

| The user wants                                       | Modality            | Endpoint                                                                                                                                                                              | Catalog service type                                                           |
| ---------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Chat, code, reasoning, tool calls                    | Text                | `POST /chat/completions`, or the Anthropic-compatible `POST /messages` (for Anthropic SDKs and tools)                                                                                 | `chatbot` (`supported_formats` lists `openai` and, where offered, `anthropic`) |
| Read a screenshot, photo, chart or scanned page      | Image understanding | `POST /chat/completions` with image content                                                                                                                                           | `chatbot` (model whose `input_modalities` include `image`)                     |
| Create an image from a description                   | Image generation    | `POST /images/generations`; for models with `async_supported: true`, `POST /async/images/generations`, then `GET /async/jobs/{id}`                                                    | `text-to-image`                                                                |
| Change an existing image                             | Image editing       | `POST /images/edits` (multipart) for `image-editing` models; or `POST /images/generations` with reference images for `text-to-image` models that list `image_capabilities.references` | `image-editing`, or `text-to-image` with `image_capabilities.references`       |
| Turn speech into text                                | Transcription       | `POST /audio/transcriptions`                                                                                                                                                          | `speech-to-text`                                                               |
| Read text aloud                                      | Text-to-speech      | `POST /audio/speech`                                                                                                                                                                  | `text-to-speech`                                                               |
| Create a video from text or images                   | Video generation    | `POST /videos`, then `GET /videos/{id}`, then `GET /videos/{id}/content`                                                                                                              | `video-generation`                                                             |
| Ask questions about a video                          | Video understanding | See the model's page                                                                                                                                                                  | `chatbot` (model whose `input_modalities` include `video`)                     |
| Turn text into vectors for search, clustering or RAG | Embeddings          | `POST /embeddings`                                                                                                                                                                    | `embedding`                                                                    |
| Classify, route, score or flag a text                | Decisions           | `POST /decisions`                                                                                                                                                                     | `decisions`                                                                    |

Classify the request first with [step 2](../SKILL.md#step-2-which-modality-build-and-try-only); this
table only maps the result to an endpoint. The service type column is the `type` of the model in
`/v1/models` (and the `service_type` of its rows in `/v1/providers`). Paths are relative to the base
URL. Each model's `/v1/models` entry and its page have the fields and limits for that model; follow
them when they differ from the notes below.

**Text.**

- Stream (`stream: true`) for anything a person watches, such as a chat UI, and for long outputs.
- Use tool calling only on models whose catalog entry shows that capability.
- Use the Anthropic-compatible `POST /messages` only when the client or SDK speaks that format, and
  only with a model whose catalog entry lists `anthropic` in `supported_formats`. Any other model is
  refused with `400 model_format_mismatch`; use `POST /chat/completions` for it. If the client
  appends `/v1/messages` itself, set its base URL to `https://router-api.0g.ai` (without `/v1`), so
  the path isn't doubled. The key can go in `x-api-key` (what Anthropic SDKs send) or in
  `Authorization: Bearer`. The model's page shows the exact request and headers.

**Image understanding.**

- Pick a model with the vision capability, and send the image as OpenAI-style image content next to
  the text question. Check the model's page for accepted formats and size limits.
- Images often contain personal or business data; check which trust modes the model offers.

**Image generation.**

1. Tell the user the number of images and the per-image price from the catalog, and wait for their
   OK (see [Cost](#setup)).
2. Choose the path by the model's `async_supported` field in `/v1/models` (or its page at
   `https://pc.0g.ai/models/<model-id>`). Send `model`, `prompt`, `n` and `size`;
   `image_capabilities` gives `max_n` and the supported sizes.
   - `true`: submit to `POST /async/images/generations` (it answers `202` with `jobId` and
     `provider_address`), then poll `GET /async/jobs/{jobId}?provider_address=<provider_address>`
     until `status` is `completed` or `failed`, every 2 to 3 seconds. The images are in
     `data.data[]`.
   - `false`: send the request to `POST /images/generations` and wait for the response. Generation
     can take tens of seconds, so set a long client timeout, and turn off the SDK's automatic
     retries: each retry that succeeds is another billed image. An HTTP `200` can still carry an
     `error` object, so check the body for images.
3. Save the result in the form the response gives: base64 in `data[].b64_json` (decode it), or a URL
   (download it). Save to a file path the user agreed on; don't paste base64 into the conversation.
4. For timeouts, follow [Retries and timeouts](#retries-and-timeouts): keep polling an async job;
   for a synchronous call, fetch the stored result with `GET /images/results/{request_id}` instead
   of resending it.

**Image editing.**

1. There are two routes; `image_capabilities.references.endpoint` in `/v1/models` names the one a
   model uses. A model on neither route takes text only. If no model offers either, tell the user
   that editing isn't offered right now; don't generate a new image from scratch without saying so.
   - An `image-editing` model takes `POST /images/edits` (multipart).
   - A `text-to-image` model with `image_capabilities.references` takes `POST /images/generations`
     with reference images.
2. Tell the user the price from the catalog, and wait for their OK. A model without
   `pricing_usd.image` is billed by tokens, so its cost per image isn't known in advance; say so.
3. Send the request:
   - `POST /images/edits`: `multipart/form-data` with `model`, the edit instruction as `prompt`, and
     the source image as a file part named `image` (repeat the part for several images, up to
     `references.max`). A JSON body is refused. Model-specific fields are listed in
     `image_capabilities.controls`.
   - `POST /images/generations`: JSON with `model` and the edit instruction as `prompt`, as usual.
     Put the source image in the field `references.fields` names (`image` or `images`), in a form
     `references.accepts` lists (`url` or `data_uri`). Convert a local file to a
     `data:image/...;base64,...` URI.

   For how many images and how large, see `references.max`, `image_capabilities.size` and the
   model's page at `https://pc.0g.ai/models/<model-id>`.

4. Send edits synchronously unless the model lists `async_supported: true`. Handle a timeout as for
   any synchronous paid call (see [Retries and timeouts](#retries-and-timeouts)).
5. Save the result as in image generation (step 3 above).
6. The source image goes to the provider; check which trust modes the model offers before sending a
   private photo.

**Transcription.**

- Send the audio file to `POST /audio/transcriptions` as a multipart upload in the field `file`,
  with a speech-to-text model from the catalog. The optional `language` (an ISO code such as `en`)
  improves accuracy. `response_format` takes only `json` (the default) or `verbose_json`, for
  timestamped segments. The endpoint never streams. The whole request is limited to 20 MiB: split or
  compress a long recording first. Check names and brands in the transcript.
- Pricing is per second of audio. For a long recording or a batch of files, tell the user the total
  duration and the estimated cost first.
- Recordings can be sensitive; check which trust modes the model offers.

**Text-to-speech.**

1. Pick a `text-to-speech` model and read its `speech_capabilities` in `/v1/models`, or open its
   page at `https://pc.0g.ai/models/<model-id>`. They list the voices (`voice` takes a voice id),
   the output formats, the `speed` range, any extra controls such as `emotion`, `pitch` or `volume`,
   and `max_input_bytes`, the most text one request takes, counted in UTF-8 bytes. A top-level field
   the model doesn't list is a `400`.
2. Pricing is per input character; a model with `speech_capabilities.ideograph_weight` counts each
   CJK ideograph as that many characters. Tell the user the character count and the estimated cost,
   and wait for their OK. If the text is longer than one request takes, split it into several
   requests and say so when you quote the cost; don't retry a `400` with the same text.
3. Send JSON to `POST /audio/speech` with `model`, `input`, `voice` and optionally `response_format`
   and `speed`. On success the response is the audio file itself; write it to a file path the user
   agreed on. Errors come back as JSON instead, so check the status and `Content-Type` before saving
   (with `Expect: 100-continue`, a size error can even arrive with HTTP 200).
4. On a 0G account, a model whose providers publish no 0G price answers `501 og_not_supported`; pick
   another model or use a USD account. Details:
   [Speech](https://pc.0g.ai/docs/api-reference/speech.md) and
   [Text to speech](https://pc.0g.ai/docs/capabilities/text-to-speech.md).

**Video generation.**

1. Pick a `video-generation` model and read its `video_capabilities` in `/v1/models`, or open its
   page at `https://pc.0g.ai/models/<model-id>`. `controls` lists each option with the path it goes
   to (for example `metadata.resolution`, `seconds`) and its allowed values; `slots` lists the
   reference media it takes (first frame, last frame, reference images, video or audio). First or
   last frames and other reference media can't be mixed in one request, and the whole request is
   capped at 24 MiB.
2. Video is the most expensive modality. Pricing can be per second of output or per video token, and
   reference videos or extra reference images can change the rate. Tell the user the duration,
   resolution and estimated cost, and wait for their OK. Before the job starts the Router reserves
   the most the clip could cost: if the balance can't cover that plus the user's unfinished video
   and 3D jobs, submission fails with `402` (`pay_insufficient_spendable` or `pay_no_balance` on a
   USD account, `insufficient_balance` on a 0G account) and nothing is generated or charged. The
   user adds funds or waits for running jobs, or asks for fewer seconds or a lower resolution.
3. Submit once with `POST /videos`. `model` and `prompt` are required, and so is `seconds` unless
   the model offers automatic length for a reference video. Put the model's options at the path its
   control names, mostly under `metadata`; reference media go in `metadata.content`, in the form the
   model's page shows. `size` takes a resolution tier name or a pixel size such as `1280x720`, which
   sets the aspect ratio and, on some models, the resolution and so the price; `metadata.resolution`
   and `metadata.ratio` take priority over it. A tier the model doesn't list is `400`.
4. Keep the `id` from the response exactly as returned; if it is lost, `GET /videos` lists the
   user's jobs. Poll `GET /videos/{id}` every 3 to 5 seconds until `status` is `completed`;
   generation takes minutes. A failed job still answers 200, with `status: "failed"`. The poll
   reports what was actually rendered in `seconds` and `size`; use it, not the submit response, when
   you report duration and resolution to the user.
5. Download with `GET /videos/{id}/content` and save the bytes to a file path the user agreed on.
   `409` means not ready yet and `429` means too many downloads at once (both: retry), `424` means
   the job failed and has no output. Extra files the request asked for, such as the last frame, are
   listed at `GET /videos/{id}/artifacts`. The job is charged when a poll first reports completion
   or a file is first downloaded.
6. If your client times out, keep polling the same `id`; don't submit again. A `429` with
   `video_jobs_in_flight_limit` on submit means the account already has the maximum number of
   unfinished jobs; wait for earlier ones to finish.
7. Video models often run through official vendor APIs. Tell the user if Private isn't among the
   model's trust modes, and follow the Trust mode rule in [Setup](#setup). Details:
   [Video generation](https://pc.0g.ai/docs/api-reference/videos.md) and
   [Video jobs](https://pc.0g.ai/docs/api-reference/video-jobs.md).

**Video understanding.**

- Use a model whose catalog entry accepts video input, and follow its page for how to send the
  video. Check which trust modes it offers before sending private footage.

**Embeddings.**

1. Pick a `/v1/models` entry whose `type` is `embedding`. Its `supported_parameters` lists the
   optional fields it takes (`encoding_format`, and `dimensions` only where listed), and
   `context_length` is the most input one request takes. The vector size is on the model's page at
   `https://pc.0g.ai/models/<model-id>`. A model that doesn't list `dimensions` rejects it with
   `400`.
2. Send JSON to `POST /embeddings` with `model` and `input`, adding `encoding_format` or
   `dimensions` only if the model lists them. The endpoint is compatible with the OpenAI Embeddings
   API, so the official OpenAI SDKs' embeddings call works once the base URL and key point at the
   Router. `input` can be an array of strings, which returns one vector per string. Don't send
   `stream`.
3. Pricing is per input token. Before embedding a set of documents, tell the user the estimated
   token count and cost, and wait for their OK.
4. Use the same model, and the same `dimensions` if set, for indexing and for queries; vectors from
   different models or sizes can't be compared. Changing either means re-embedding the whole index.
5. The text goes to the provider; check which trust modes the model offers before embedding private
   documents.

**Decisions.**

1. Pick a `/v1/models` entry whose `type` is `decisions`, and read its `description`: it says which
   question types the model answers, how much `state` it reads (`context_length`) and what happens
   to longer input: a model can silently truncate it and still answer `200`, so keep `state` short
   or split it. The request is on the model's page at `https://pc.0g.ai/models/<model-id>`. The
   endpoint is in beta, so the shape of `questions` and `answers` can still change.
2. Send JSON to `POST /decisions` with `model`, `state` (the text to judge) and `questions`, an
   object whose keys are your own names for each question. Each question has a `type` and
   `instructions`:
   - `choice`: `criteria` is an object of option → description; the answer names one option.
   - `score`: `criteria` is an array of levels, lowest first; the answer is the expected level, 0
     for the first.
   - `noul`: no `criteria`; the answer is the probability of yes, from 0 to 1.

   The docs define only these three types; a type the model doesn't know is refused with `422`. Use
   other types (`set`, `span`) only where the model's description lists them, and follow its page
   for their shape.

3. The answers come back under `answers.<question name>`, as `choice` (the option's key), `score` or
   `noul`. `score` is a fractional expected level (for example `1.78` on a 0–2 scale), not an index:
   round it only if the user wants one level. `choice` and `score` answers also carry
   `probabilities` per option or level; use them when the user wants a threshold.
4. The OpenAI SDKs have no decisions call, so a `client.chat.completions` call is wrong here: use
   `fetch` or `requests` with the key in `Authorization: Bearer`. The endpoint is synchronous; don't
   send `stream`.
5. Pricing is per input token. Before judging a batch, tell the user the estimated token count and
   cost, and wait for their OK.
6. The text goes to the provider; check which trust modes the model offers before sending private
   text.

## Build report

When you finish, summarize with this template in the user's language:

```
0G Private API build summary
Model:       <model id> (from pc.0g.ai/models)
Modality:    <text | image understanding | image generation | image editing | transcription | text-to-speech | video generation | video understanding | embeddings | decisions>
Trust mode:  <header value, or key default>
Key:         read from <environment variable name> (value never shown)
Changed:     <files>
Test:        <request run with the user's OK | not run>
```

<!--
Maintainer notes (not instructions for the agent).

Sources, checked on 2026-12-23 (against the docs at pc.0g.ai/docs): image generation
against https://pc.0g.ai/docs/capabilities/image-generation.md,
https://pc.0g.ai/docs/api-reference/images.md, https://pc.0g.ai/docs/api-reference/image-jobs.md and the
`async_supported` field in /v1/models; image editing against the "Edit an image" section of
https://pc.0g.ai/docs/api-reference/images.md and `image_capabilities.references` in /v1/models;
transcription against https://pc.0g.ai/docs/capabilities/speech-to-text.md and
https://pc.0g.ai/docs/api-reference/transcriptions.md; embeddings against
https://pc.0g.ai/docs/api-reference/embeddings.md and `supported_parameters` / `context_length` in
/v1/models; decisions against https://pc.0g.ai/docs/api-reference/decisions.md and the model
descriptions in /v1/models.

Sources, checked on 2026-12-30: video generation against
https://pc.0g.ai/docs/api-reference/videos.md and https://pc.0g.ai/docs/api-reference/video-jobs.md;
text-to-speech against https://pc.0g.ai/docs/api-reference/speech.md and
https://pc.0g.ai/docs/capabilities/text-to-speech.md. These two had last been checked on 2026-10-31,
against `video_capabilities`, `speech_capabilities` and the model pages.

What the 2026-12-30 check changed: video `size` is accepted (a tier name or a pixel size that sets
the aspect ratio, and on some models the resolution); the guide had said tiers were billing tiers,
not a `size` to send. `seconds` may be omitted when the model offers automatic length for a
reference video. Added: controls go at the path each one names, frames and reference media can't be
mixed, the 24 MiB request cap, the `402` reservation check before a job starts (nothing charged),
`GET /videos` to recover a lost id, `/artifacts` for extra files, and when a job is charged. For
text-to-speech: `max_input_bytes` counts UTF-8 bytes, `ideograph_weight` for CJK text, unknown
top-level fields are `400`, errors are JSON (check status and `Content-Type` before saving), and
`501 og_not_supported` on 0G accounts.

What the 2026-12-23 check changed: image editing gained the `POST /images/edits` route for
`image-editing` models (minimax-h3-image-edit was the one in the catalog); async image polling
needs `provider_address`; a lost synchronous image can be fetched again from
`GET /images/results/{request_id}`; transcription uses `language`, not `prompt` (the docs list no
`prompt` field); embeddings and decisions picked up details from their new pages. The decisions page
documents only `noul`, `choice` and `score`; on 2026-12-23 the description of vela-2.0-9b in
/v1/models also listed `set` and `span`, which is why the guide keeps them behind the model's
description.

Example model pages used when this was written (they may be removed; the live catalog is the
source of truth, so re-check before relying on them):
- https://pc.0g.ai/models/bytedance/seedream-5.0-lite
- https://pc.0g.ai/models/qwen3-embedding-8b
- https://pc.0g.ai/models/laya
- https://pc.0g.ai/models/bytedance/seedance-2.5
- https://pc.0g.ai/models/minimax-speech-2.8-turbo

Messages API (added 2026-11-11), checked with curl against https://router-api.0g.ai using an
invalid key, so no request was billed:
- POST /v1/messages reaches key validation with either `x-api-key` or `Authorization: Bearer`
  (both answer 401 invalid_api_key in Anthropic's error format).
- POST /messages (no /v1) and POST /v1/v1/messages both answer 404. The Anthropic SDK appends
  /v1/messages to its base URL, so the base URL must be https://router-api.0g.ai, without /v1.
  Confirmed by 0gpc itself: `0gpc apply claude --dry-run` (preview only, nothing written) sets
  ANTHROPIC_BASE_URL to https://router-api.0g.ai. The SDK itself was not run.
- `supported_formats`: on 2026-11-11, 22 of 100 chat models listed `anthropic` (the others listed
  only `openai`, or `openai` and `responses`). Whether a model without `anthropic` was rejected on
  /messages was unverified then, so the guide said "prefer". Re-checked on 2026-12-23 against
  https://pc.0g.ai/docs/api-reference/messages.md, which requires a model listing `anthropic` and
  documents a live `400 model_format_mismatch` for one that doesn't (gpt-5.4-nano); the guide now
  says so.

Error handling and rate-limit rules follow https://pc.0g.ai/docs/api-reference/error-codes.md and
https://pc.0g.ai/docs/api-reference/limits.md, checked on 2026-12-23.
-->
