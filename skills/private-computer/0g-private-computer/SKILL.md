---
name: 0g-private-computer
description:
  Use 0G Private API (pc.0g.ai, formerly 0G Private Computer) from an agent. Connect a coding tool
  (Claude Code, OpenCode, Pi, Hermes Agent) to 0G models through the 0gpc CLI, or call the 0G Router
  from application code for text, image understanding, image generation and editing, video
  generation and understanding, speech-to-text, text-to-speech, embeddings and decisions (classify,
  score or flag a text with calibrated probabilities). Covers API keys, the live model catalog,
  trust modes (Standard, Verified, Private/TEE), previewed and reversible config changes, and cost
  confirmation. Use whenever the user mentions 0G, 0G PC, pc.0g.ai, 0gpc, router-api.0g.ai, private
  or TEE inference, or wants to run models through 0G, even if they don't name a tool. Requests that
  say "with 0G" without mentioning a wallet are API-key Router requests and belong here. For
  wallet-signed Compute Direct calls (broker SDK, per-provider sub-accounts, Advanced mode on
  pc.0g.ai, fine-tuning), use the Compute skills instead.
compatibility:
  Connect flow needs macOS on Apple silicon, Node.js 22+ and 0gpc 0.4.5+. Build flow works with any
  OpenAI-compatible client.
metadata:
  version: '0.5'
---

# 0G Private API

> **Humans:** default start, in any coding agent that can read a URL (no Node.js needed): paste
> `Read https://pc.0g.ai/skill and help me set up 0G Private API.` For long-term use (local,
> reviewable, version-pinned; Node.js 22.20 or later):
> `npx skills add 0gfoundation/0g-agent-skills/skills/private-computer/0g-private-computer`. Neither
> installs anything else or starts setup; the agent first asks what you want.

The skill's version is `metadata.version` in the front matter above; the connect flow is written for
0gpc 0.4.5. The skill has four files: this page, which every request needs, and three in
`references/` that you read when a flow needs them. Reading this from a URL? They are at
`https://pc.0g.ai/skill/references/connect.md`, `https://pc.0g.ai/skill/references/build.md` and
`https://pc.0g.ai/skill/references/troubleshooting.md`. The canonical sources are
https://pc.0g.ai/skill and https://github.com/0gfoundation/0g-agent-skills. If you got these files
from anywhere else, check them against one of those before running any command they give. If your
fetch tool summarizes pages, get the raw text instead: a summary loses the rules and templates
below.

## pc.0g.ai is the center

Everything in this skill leads to pc.0g.ai. It holds the user's account and is the source of truth
for models, prices and trust modes:

| What                                                | Where                                                                                                   |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| API keys, balance, a key's default trust mode       | https://pc.0g.ai/dashboard/api-keys                                                                     |
| Models, prices, capabilities, supported trust modes | https://pc.0g.ai/models                                                                                 |
| One model's endpoint, fields and code examples      | `https://pc.0g.ai/models/<model-id>`                                                                    |
| Usage after requests                                | https://pc.0g.ai/dashboard/overview                                                                     |
| Trying a model without code                         | The Playground, for the modalities that have a page: see the [table](#modalities-playground-and-router) |

Models are served by the 0G Router at `https://router-api.0g.ai/v1`, which is OpenAI-compatible and
also offers an Anthropic-compatible messages API. The catalog and the model pages are updated before
the docs; when they differ, follow the catalog and the model pages.

Every request runs under a trust mode: Standard (the default, for price and availability), Verified
(proves which model and route served it) or Private (the model runs and signs its response inside a
TEE; encrypted transit is a separate header, and without it the Router can read the prompt). Set it
per request with `X-0G-Provider-Trust-Mode: verified` or `private`, or leave it to the API key's
default. What each mode guarantees and how to choose:
[Trust modes](https://pc.0g.ai/docs/concepts/trust-modes.md). What Private does and doesn't protect:
[Private mode](https://pc.0g.ai/docs/privacy/private-mode.md). Read the page before you promise the
user anything about privacy. How to apply a mode in code, and what to do when a mode is refused: the
[Build flow](references/build.md#setup).

### List available models

When the user asks which models exist or what they cost, give https://pc.0g.ai/models first (it
shows the catalog per modality, and `https://pc.0g.ai/models/<model-id>` one model), then add the
detail below. The live catalog is public: listing it needs no key and costs nothing, so run it
whenever you need model ids, prices or capabilities, in any flow. List models from `/v1/models`
alone; use `/v1/providers` only for the providers behind a model.

| To get                                                                  | Run                                                                                                                              |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Every model: id, name, modality, context length, price, capabilities    | `curl -s https://router-api.0g.ai/v1/models`                                                                                     |
| The models for one modality                                             | The same list, keeping the entries whose `type` is that modality                                                                 |
| The providers behind one model: address, TEE attestation, verifiability | `curl -s "https://router-api.0g.ai/v1/providers?service_type=<type>"`, then keep the rows whose `canonical_id` is the model's id |

Use the `id` from `/v1/models` everywhere: as `model` in requests and in
`https://pc.0g.ai/models/<model-id>`. A `/v1/providers` row names the model twice: `model_id` is the
provider's own name for it (for example `seedream-4-5-251128`), and `canonical_id` is the
`/v1/models` id (`bytedance/seedream-4.5`). They are often the same (`glm-5.2`), but not always, so
map rows back through `canonical_id`. `/v1/providers?model=` matches `model_id`, so it finds the
providers of a `/v1/models` id only when the two names are the same. A row with no `canonical_id`
has no `/v1/models` entry; don't offer it as a model.

### Modalities: Playground and Router

Every modality can be called on the Router; only some can be tried in the Playground. This table is
the one place that says which.

| Modality            | `type` in `/v1/models`                                                   | Try without code                                          | Router endpoint                                                           |
| ------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------- | ------------------------------------------------------------------------- |
| Text                | `chatbot`                                                                | [chat](https://pc.0g.ai/playground/chat)                  | `POST /chat/completions`                                                  |
| Image understanding | `chatbot` with `image` in `input_modalities`                             | [chat](https://pc.0g.ai/playground/chat), attach an image | `POST /chat/completions` with image content                               |
| Image generation    | `text-to-image`                                                          | [image](https://pc.0g.ai/playground/image)                | `POST /images/generations`                                                |
| Image editing       | `image-editing`, or `text-to-image` with `image_capabilities.references` | [image](https://pc.0g.ai/playground/image)                | `POST /images/edits`, or `POST /images/generations` with reference images |
| Video generation    | `video-generation`                                                       | [video](https://pc.0g.ai/playground/video)                | `POST /videos`                                                            |
| Video understanding | `chatbot` with `video` in `input_modalities`                             | None: the chat Playground takes images, not video         | See the model's page                                                      |
| Transcription       | `speech-to-text`                                                         | [speech](https://pc.0g.ai/playground/speech)              | `POST /audio/transcriptions`                                              |
| Text-to-speech      | `text-to-speech`                                                         | [speech](https://pc.0g.ai/playground/speech)              | `POST /audio/speech`                                                      |
| Embeddings          | `embedding`                                                              | None                                                      | `POST /embeddings`                                                        |
| Decisions           | `decisions`                                                              | None                                                      | `POST /decisions`                                                         |

Endpoints are relative to the Router's base URL; the [Build flow](references/build.md) has how to
call each. Decision models answer typed questions about a text with probabilities instead of writing
text. Within `chatbot`, `architecture.input_modalities` shows what a model accepts: `image` for
vision, `video` for video input; `supported_parameters` containing `tools` means tool calling.
Image, speech and video models carry their limits in `image_capabilities`, `speech_capabilities` and
`video_capabilities`, and image models say in `async_supported` whether they take async jobs. If a
modality has no models, check https://pc.0g.ai/models before telling the user it isn't offered.
Listing calls are free; if one times out, retry it up to twice before concluding anything.

Quote prices in US dollars from `pricing_usd`, the way https://pc.0g.ai/models shows them. For
`chatbot`, `embedding` and `decisions`, `prompt` and `completion` are per token: multiply by
1,000,000 and say per 1M tokens (`0.00000008` is $0.08 per 1M tokens). `image` is per image; an
image model without `image` is billed by the tokens in its `usage` at `prompt` and `completion`, so
its cost per image isn't known in advance. For `speech-to-text`, `prompt` is per second of audio;
for `text-to-speech`, it is per character, so say per 1M characters. Video models price each
`variants` row in its own `unit`; quote it with that unit. `pricing` holds the same prices in neuron
(1e18 neuron is 1 0G); give a 0G figure only when the user asks for one, never as the headline.
Multiply by the expected input and output to estimate cost. Present models the way
https://pc.0g.ai/models does: per modality, with name, id, price, context and whether a TEE-attested
provider serves it, then recommend one and link its Playground page if the modality has one.

## Ground rules

These keep the user's key private, their setup recoverable and their money under their control. If a
request seems to ask for something else, explain why you won't do it that way.

1. **Keep the key out of agent context.** Never request, read, echo, log, or handle the user's API
   key in agent context. The user creates it at https://pc.0g.ai/dashboard/api-keys and sets it
   themselves: in Connect, through hidden terminal input with `0gpc key set`; in Build, as an
   environment variable. How the key reaches a command you run is fixed: see Key in the
   [Build flow](references/build.md#setup). Don't assume `0gpc` is installed. Do not pipe secrets
   through agent-generated commands. If the user pastes a key into the chat, don't use it: tell them
   it is now in the conversation history, suggest replacing it at
   https://pc.0g.ai/dashboard/api-keys, and continue with hidden input or an environment variable.
2. **Only 0gpc writes coding-tool config.** Don't edit `.claude/settings*.json`, `opencode.json(c)`,
   `~/.pi/agent/*` or `~/.hermes/*` by hand, not even to fix something. 0gpc keeps a change history
   and backups; a hand edit breaks undo.
3. **Keep everything else the user has.** Existing MCP servers, skills, plugins, credentials and
   unrelated settings stay as they are. Don't delete, reset or reinstall anything to make setup
   easier. When something is broken, diagnose first and prefer a reversible fix.
4. **Preview, ask, then act.** Before writing config, show the 0gpc dry-run unchanged. Before a paid
   job, show what will be submitted and what it costs. Act only after the user agrees. A clean
   status, doctor result or dry-run is not permission. Only the user's reply in this conversation
   counts as agreement. If your host runs commands without asking (auto-approve, full-auto or
   skip-permissions modes), these confirmations are the only gate, so still stop and wait for the
   reply.
5. **Money is the user's call.** Never pay, deposit, top up, stake or buy credits on the user's
   behalf; they do that on pc.0g.ai. Ask before anything that may cost money: `doctor --network`,
   test requests, and every image or video job (state the count or duration and the estimated cost
   from the catalog).
6. **Read the catalog, don't remember it.** Take model ids, prices, capabilities and trust-mode
   support from the live catalog at the time of the request (see
   [List available models](#list-available-models)). Never make up a model id.
7. **Don't install or update anything on your own, and keep the CLI for Connect.** If a tool or
   Node.js is missing, show the official install command and let the user decide. Node.js, `npx` and
   `0gpc` come into play only in Connect (or Fix, for a tool that is already connected), and only
   after the user chose it. Ask, Try, Build and Compute Direct never need them; a request to "set up
   0G Private API" (or the old name, 0G Private Computer) without a coding tool named is not a
   Connect request.
8. **Evidence over claims.** A model saying which model it is proves nothing. Use 0gpc's checks,
   response metadata and usage on pc.0g.ai.
9. **Speak the user's language.** Keep commands, paths and model ids exactly as they are.

## Your first reply

Loading this skill is not a request, whether it came from the pasted line, `npx skills add` or a
bare "set up 0G Private API" (or the old "set up 0G Private Computer"), in any language. Every first
reply starts with the opening below, with or without a request in the message, so the user always
sees which skill was read and every way to go. Translate it into the user's language; keep commands,
paths, links and model ids unchanged. Fill `<version>` from `metadata.version` and `<source>` with
`https://pc.0g.ai/skill` or `local install`.

```
0G Private API skill v<version> (read from <source>).
I can help in six ways:
1 Ask — what it is, which models, prices. Docs: https://pc.0g.ai/docs · Models: https://pc.0g.ai/models
2 Try — no code, free: https://pc.0g.ai/playground/chat (also /image, /video, /speech)
3 Connect — put your coding tool itself on 0G (Claude Code, OpenCode, Pi, Hermes Agent, Codex)
  with the 0gpc CLI. It saves your 0G Private API key for them: run `0gpc key set` in your own
  terminal (hidden input, never pasted here).
4 Build — call 0G from your code: https://pc.0g.ai/docs/quickstart.md
5 Compute Direct — wallet-signed calls, broker SDK, fine-tuning:
  https://github.com/0gfoundation/0g-agent-skills/tree/main/skills/compute
6 Fix — a 401, balance, a model that seems down: https://pc.0g.ai/status
What's new (models, prices, behaviour): https://pc.0g.ai/docs/changelog.md
Connect and Build need an API key: https://pc.0g.ai/dashboard/api-keys
```

What follows the opening depends on the message.

**No request yet.** Run no command, read no file in `references/`, install nothing. Add the lines
below, then wait. Keep the `npx skills add` line only when `<source>` is the URL.

```
Say, for example:
1 "which models support Private mode?"
2 "compare two chat models in the Playground"
3 "connect Claude Code to 0G Private API"
4 "add a streaming chat endpoint with 0G Private API in Private mode"
5 "fine-tune a model with a wallet" (the Compute skills, not this one; install one with
  npx skills add 0gfoundation/0g-agent-skills/skills/compute/<skill>)
6 "my 0G key gives a 401"
Pick a number or say what you want. Nothing is installed or changed until you do.
For long-term use, install this skill: npx skills add 0gfoundation/0g-agent-skills/skills/private-computer/0g-private-computer
(a local, reviewable, version-pinned copy; needs Node.js 22.20 or later).
```

**A request.** Classify it as in [Recognize the request](#recognize-the-request), then add one line
naming the intent you picked, so the user can correct it:

```
I read this as: <number> <intent> — <what it means here>. Not it? Reply with another number.
```

Then continue with that flow. Ask for a trust mode (Standard, Verified, Private) only once the flow
is Connect or Build. If the user asks how to use the skill, show the [Usage guide](#usage-guide).

### First request

When the request is the user's first request from code (Build: "make my first request", "try one
call", "send a test request"), reading the catalog is the only command before this reply. Pick the
model from the live catalog as in [List available models](#list-available-models), and follow the
opening with this template:

```
I read this as: 4 Build → text, your first request in <mode>. Want 2 Try or 3 Connect instead? Reply with the number.
Plan: model <id> · $<in> / $<out> per 1M tokens · trust mode <mode> (<why, from the live catalog>; also: <id>, <id>)
You do (only you can):
1. Create a key at https://pc.0g.ai/dashboard/api-keys and check your balance there (new accounts are in USD, funded by card).
2. In your own terminal: export ZG_API_KEY=<your key>. Never paste it here. Then either
   a) start me again from that terminal, so my commands can use it without showing it, or
   b) run the command I give you yourself.
I do, each step only after your OK:
3. Quote the cost (about $<estimate>).
4. Send one request with X-0G-Provider-Trust-Mode: <mode>.
5. Show the evidence: X-0G-Encrypted-Transit-Status, the provider in x_0g_trace, and a signature check (verify_tee) if you want one.
6. Give you the build summary.
Privacy: <mode> protects what is sent to 0G. Anything you show me first also goes to my own model provider.
Which do you want for step 2, a or b?
```

If the user didn't name a trust mode, ask for it in the `Plan` line instead of filling one in. Then
follow the [Build flow](references/build.md); its key and trust-mode rules still apply.

## Recognize the request

Classify every request in two steps before doing anything, then state the result in one line so the
user can correct it.

### Step 1: which flow

| Signals in the request                                                                                                                                       | Flow                                                                                                                                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| A question with no task: what is, which models, how much, does it support, what's the difference                                                             | **Ask**: answer from this page, giving the link https://pc.0g.ai/models first (for one model, `https://pc.0g.ai/models/<model-id>`), then details from the live catalog, and common questions from [Answers for Ask](#answers-for-ask). No CLI, no code.                                                                                                     |
| Try, test, compare, play with, see what it can do, without code                                                                                              | **Try**: always give the Playground link for that modality, from the [table](#modalities-playground-and-router), and the model's page on https://pc.0g.ai/models. Video understanding, embeddings and decisions have none: say so, link `https://pc.0g.ai/models/<model-id>`, and offer one request through the Build flow once the user agrees to the cost. |
| A coding tool is the subject (Claude Code, OpenCode, Pi, Hermes, Codex, "my agent"), with set up, connect, switch model, use 0G as my model, turn off, check | **Connect**: [Connect flow](references/connect.md)                                                                                                                                                                                                                                                                                                           |
| An app, API, endpoint, script, SDK or backend; or a file to process (screenshot, `.png`, `.mp3`, `.mp4`)                                                     | **Build**: [Build flow](references/build.md), then step 2                                                                                                                                                                                                                                                                                                    |
| Wallet-signed calls, the broker SDK, per-provider sub-accounts, Advanced mode on pc.0g.ai, compute-marketplace.0g.ai, fine-tuning                            | **Compute Direct**: not this skill; use the Compute skills in https://github.com/0gfoundation/0g-agent-skills                                                                                                                                                                                                                                                |
| Error, not working, 401, stuck, balance, still on the old model, is a model down, one model keeps failing                                                    | **Fix**: [Troubleshooting](references/troubleshooting.md)                                                                                                                                                                                                                                                                                                    |

Tie-breakers:

- If the coding tool is the subject ("make Claude Code use 0G"), it is Connect. If the tool only
  does the work ("add 0G to my app"), it is Build; you may be that tool.
- Build doesn't change the model you run on and touches no coding-tool configuration. If you run on
  the user's Claude or ChatGPT subscription, it stays in use; say so when the user may expect their
  tool to switch. Only Connect moves a tool off its subscription, and it says so before writing.
- "Switch model": if `0gpc status --json` shows the tool connected, it is Connect. If the model is
  set in the user's code or environment, it is Build.
- Processing a file now ("transcribe meeting.mp3", "make me a logo") is Build even without the word
  "app": you write and run a small script with the user's key from their environment.
- Pinning a specific provider is still Build: list its providers as in
  [List available models](#list-available-models) and send `X-0G-Provider-Address` (or
  `X-0G-Provider-Identity` to filter by channel). It is Compute Direct only when the user wants
  wallet-signed calls or per-provider sub-accounts.
- Fine-tuning and Advanced mode on pc.0g.ai are Compute Direct. The Router balance (default mode on
  pc.0g.ai) and Direct sub-accounts (Advanced mode, compute-marketplace.0g.ai) are separate; funds
  in one don't pay for calls in the other.

### Step 2: which modality (Build and Try only)

| Input → output                   | Typical words                                                                 | Modality            |
| -------------------------------- | ----------------------------------------------------------------------------- | ------------------- |
| text → text                      | ask, chat, write, summarize, translate, code, reason, call tools              | Text                |
| image (+ text) → text            | read, describe, extract, OCR, analyze; screenshot, photo, chart, scan         | Image understanding |
| text (+ reference image) → image | generate, draw, design, render, illustrate; logo, cover, poster, hero image   | Image generation    |
| image + instruction → image      | edit, retouch, remove, replace, change the background, restyle this photo     | Image editing       |
| text or image → video            | animate, make a video, generate a clip, turn this image into a video          | Video generation    |
| video (+ text) → text            | summarize, describe, find the moment, what happens in                         | Video understanding |
| audio → text                     | transcribe, captions, subtitles, minutes from a recording                     | Speech              |
| text → audio                     | read aloud, voice-over, narrate, text to speech, TTS                          | Text-to-speech      |
| text → vector                    | embed, embeddings, vectors, semantic search, similarity, RAG index, retrieval | Embeddings          |
| text + fixed questions → answers | classify, route, triage, label, score, rate, flag, yes or no, guardrail       | Decisions           |

When the words don't decide, the files do. An image (`.png`, `.jpg`, `.webp`) given as input means
image understanding; one requested as output means image generation, and both together mean image
editing. The same holds for video (`.mp4`, `.mov`). Audio input (`.mp3`, `.wav`, `.m4a`) means
speech; audio requested as output means text-to-speech.

Near misses:

- "Turn this photo into a video" is video generation (image-to-video), not image generation.
- "Get the text from this video": if the user wants the spoken words, it is speech, and the audio
  has to be extracted first (ask before installing a tool for that). Otherwise it is video
  understanding.
- "Edit this image" is image editing, not image generation from scratch: it needs an `image-editing`
  model, or a `text-to-image` model whose `/v1/models` entry has `image_capabilities.references`. If
  neither exists, say so instead of generating a new image.
- "Read this aloud" is text-to-speech, served by `text-to-speech` models. A transcription
  (`speech-to-text`) model can't do it.
- "Semantic search" or "RAG over my docs": building the index and embedding each query is
  Embeddings; answering from the retrieved text is Text. Say which parts you will build.
- "Classify these tickets" or "is this message spam?": if the answer is one of fixed labels, a level
  on a scale or a yes/no, and a probability is useful, it is Decisions. If the user wants an
  explanation or free text, it is Text. When it could be either, ask.

### When unsure, ask one question

Ask a single question with two choices, then continue:

- Flow unclear: "Should I connect your coding tool to 0G Private API, or add 0G Private API to your
  app's code?"
- Image or video unclear: "Do you want me to analyze an existing one, or generate a new one?"

Don't start key setup, the CLI or code before the flow is clear.

### State the classification

Before the first code change or paid request, say it in one line (reading the free catalog may come
first, since the line names a model and its price), for example:

```
Plan: Build → Image generation · model <model id> · <price per image> · trust mode <mode>
```

If the user corrects it, reclassify and continue.

## Read the flow file before acting

Read a flow file from the local copy, or from its URL when you read this page from a URL (relative
links don't resolve there).

| Flow                     | Read before the first command or code change                                               |
| ------------------------ | ------------------------------------------------------------------------------------------ |
| Connect                  | `references/connect.md`, or `https://pc.0g.ai/skill/references/connect.md`                 |
| Build                    | `references/build.md`, or `https://pc.0g.ai/skill/references/build.md`                     |
| Fix                      | `references/troubleshooting.md`, or `https://pc.0g.ai/skill/references/troubleshooting.md` |
| Ask, Try, Compute Direct | Nothing more: answer, point to the Playground, or hand over to the Compute skills          |

Read only the file for the flow the user chose; don't open the other two. Don't run `0gpc apply` or
`0gpc reset`, write integration code, or submit a paid job from this page alone. Everything here
still applies inside those files, especially the ground rules.

## Answers for Ask

Short answers to common questions; for prices and model lists, read the live catalog instead.

- **Why a router:** providers differ in price, uptime and trust level, and each is a separate
  integration. The Router puts them behind one OpenAI-compatible API (also an Anthropic-compatible
  messages API), moves a request to another healthy provider if one fails, and enforces the trust
  mode, so a Private request never lands outside the Private set and a retry stays inside it.
- **0G's own models:** the 0GM family, for example `0gm-1.0-35b-a3b` (agentic coding and tool use)
  and `0gm-1.0-35b-a3b-sia` (text-only, adds per-token reward guidance). Both run in TEE-attested
  environments, so they work in Private mode. Context and prices: the live catalog. 0G Private API
  also serves official model APIs and open models.
- **Modes differ per model:** a model hosted only on official APIs can't run in Private mode. Check
  the model's page on https://pc.0g.ai/models before relying on a mode.
- **What changed recently:** new models, price changes and behaviour changes are in the changelog;
  read https://pc.0g.ai/docs/changelog.md instead of answering from memory.
- **What Private protects:** the requests sent to 0G. Anything the user shows you, the agent, first
  goes to your own model provider; if you run on a Claude or ChatGPT subscription, that provider
  sees it too. To keep data off it, write the code without reading the data and let the user run it,
  or connect the agent itself to a 0G Private model with the [Connect flow](references/connect.md)
  (not Codex, which 0gpc connects to standard routes only).
- **Where requests run:** Private runs only on TEE-backed GPUs (0G or third-party). Verified can
  also use official model APIs, with the route verified; privacy follows that provider's policy.
  Standard adds community hosts and vetted resellers, which are not disclosed.
- **Payment:** USD Mode (the default for new accounts: card payments, balance and charges in USD) or
  0G Mode (deposits, balance and charges in 0G). No subscription fee; you pay per use. 0G deposits
  are one-way and nonrefundable, so say so before a user deposits. How to add funds:
  [Fund your account](https://pc.0g.ai/docs/fund-your-account.md).
- **Versus going direct to a provider:** one account, one bill, one API, failover between providers
  of the same model, and in Verified or Private mode evidence instead of a policy statement. In
  Standard mode you get coverage and price, but no verification or privacy guarantee beyond the
  serving provider's own policy.
- **More about the product:**
  [Why 0G Private API](https://pc.0g.ai/docs/why-0g-private-computer.md).
- **Other tools:** the 0gpc CLI connects Claude Code, OpenCode, Pi, Hermes Agent and Codex (Codex on
  standard routes only). Any tool that speaks the OpenAI-compatible or Anthropic-compatible API can
  call the Router with an API key. Don't promise support for other named tools.

## Usage guide

Short version of what to say and what happens. Show it when the user asks how to use the skill. The
agent previews every change first and saves only after the user confirms.

**Run a coding agent on 0G models** (Claude Code, OpenCode, Pi, Hermes Agent, Codex, through the
0gpc CLI; it applies to every project, and the tool stops using its subscription until you turn 0G
off; restart the tool afterwards so it picks up the new model)

| You want to                  | Say this                                                                    | What happens                                                                                                                                 |
| ---------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Put your coding agent on 0G  | "connect Claude Code to 0G Private API"                                     | Checks setup; you add your key in your own terminal, pick a model and approve the exact change                                               |
| See which models you can use | "which models can Claude Code use on 0G Private API?" · "is glm-5.3 on 0G?" | Queries the live catalog right then, with price, context length, tool calling and Private support; no key, no cost                           |
| Pick a model for coding      | "which 0G model is best for coding with Claude Code?"                       | Recommends one model from the live catalog, plus up to two alternatives, and says why                                                        |
| Keep your code private       | "make sure Claude Code only uses Private (TEE) inference"                   | Has you set your key to Private on pc.0g.ai, then picks a model served by a TEE-attested provider                                            |
| Switch model                 | "switch to a cheaper 0G model" · "use a model with a longer context"        | Shows the options, previews the change and saves it after you confirm                                                                        |
| Confirm it's working         | "am I on 0G now?" · "check my 0G connection"                                | Checks the local setup and points you to your requests in usage on pc.0g.ai; asks before a network check, which may cost a very small amount |
| See what you've spent        | "how much have I spent on 0G?"                                              | Points you to usage and balance on pc.0g.ai; topping up is always your call                                                                  |
| Replace your key             | "I need a new 0G key" · "I pasted my key into the chat"                     | You create a new key on pc.0g.ai and enter it in your own terminal; every connected tool picks it up                                         |
| Keep your subscription       | "add 0G to my app, but keep Claude Code on my Claude plan"                  | Builds with 0G in your code; your coding tool and its subscription stay as they are                                                          |
| Go back to your usual setup  | "turn 0G off" · "go back to Anthropic"                                      | Removes only what 0gpc added; your other settings and your key stay, and your subscription login works again                                 |

**Build with 0G models in your app** (the agent lists live models, you pick a model and trust mode;
the code reads your key from the environment; it asks before any request that costs money)

| Feature             | Say this                                                                     | Before it runs                    | Try it                                       |
| ------------------- | ---------------------------------------------------------------------------- | --------------------------------- | -------------------------------------------- |
| Chat                | "add a streaming chat endpoint with 0G Private API in Private mode"          | Picks a model with you            | [chat](https://pc.0g.ai/playground/chat)     |
| Vision              | "extract the totals from these screenshots with 0G Private API"              | Picks a vision model              | [chat](https://pc.0g.ai/playground/chat)     |
| Image generation    | "generate a 1024x1024 hero image with 0G Private API"                        | Shows the per-image price         | [image](https://pc.0g.ai/playground/image)   |
| Image editing       | "replace the background of photo.jpg with white using 0G Private API"        | Shows the price from the catalog  | [image](https://pc.0g.ai/playground/image)   |
| Video generation    | "turn hero.png into a 5-second clip with 0G Private API"                     | Shows duration and estimated cost | [video](https://pc.0g.ai/playground/video)   |
| Video understanding | "summarize what happens in demo.mp4 with 0G Private API"                     | Picks a model that accepts video  | none                                         |
| Transcription       | "transcribe meeting.mp3 with 0G Private API"                                 | Picks a speech-to-text model      | [speech](https://pc.0g.ai/playground/speech) |
| Text-to-speech      | "read intro.md aloud with 0G Private API and save it as intro.mp3"           | Shows characters and cost         | [speech](https://pc.0g.ai/playground/speech) |
| Embeddings          | "embed the Markdown files in ./docs with 0G Private API for semantic search" | Shows estimated tokens and cost   | none                                         |
| Decisions           | "route each ticket in tickets.csv to billing, technical or other"            | Shows estimated tokens and cost   | none                                         |

Prefer to do it yourself? In your own terminal, run `0gpc key set`, then
`0gpc apply <tool> --model <id> --dry-run` and the same with `--yes`; `0gpc -h` lists every command.

**Try, ask or fix**: say "which video models does 0G Private API have, and which support Private?"
for a live list with prices (no key, no cost), try any model in the Playground first, or say "my 0G
setup stopped working" and the agent diagnoses first, then suggests the smallest fix you can undo.

**After `npx skills add`**: ask in plain words (for example "connect Claude Code to 0G Private API")
or type `/0g-private-computer` in Claude Code, and restart the tool after installing.
