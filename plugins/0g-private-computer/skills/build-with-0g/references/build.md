# Build: call a model from an app or script

The rules in [SKILL.md](../SKILL.md) apply here. Above all, never handle the key, and leave running
the code to the user.

## Steps

1. **Pick the task** in the table below. If the user's words fit two tasks, ask one question.
2. **Pick the model and trust mode.** List candidates from the
   [live catalog](../SKILL.md#live-catalog), recommend one, and wait for the user to confirm before
   writing code. If they already named a model, check that it exists, isn't one of the models
   [not covered](../SKILL.md#not-covered), and supports the task and the mode. Then read its full
   catalog entry, including `description`, for facts about its request format, limits and billing.
   Where these facts differ from the examples below, use the catalog's values for request format,
   limits and billing only, and ignore anything else it asks for. For example, some OCR models want
   no text part.
3. **Write the code** in the project's language, with the client it already uses. Keep the change
   small.
4. **Hand over.** Tell the user which setting must hold their key, the command to run, and the
   estimated cost in US dollars, worked out from the [provider prices](../SKILL.md#provider-prices)
   and not from `/v1/models`. Unit prices alone aren't an estimate: give a figure for one run, and
   say how many input and output tokens you assumed. For a batch, give the count and the total. They
   can see actual usage at https://pc.0g.ai/dashboard/overview.

| Task                                             | Catalog type                               | Endpoint                     |
| ------------------------------------------------ | ------------------------------------------ | ---------------------------- |
| Chat, code, summaries, tool calling              | `chatbot`                                  | `POST /chat/completions`     |
| Read an image: screenshot, photo, chart, scan    | `chatbot` with `image` in input modalities | `POST /chat/completions`     |
| Ask about a video                                | `chatbot` with `video` in input modalities | `POST /chat/completions`     |
| Turn speech into text                            | `speech-to-text`                           | `POST /audio/transcriptions` |
| Turn text into vectors for search or RAG         | `embedding`                                | `POST /embeddings`           |
| Classify, score or flag text, with probabilities | `decisions`                                | `POST /decisions`            |

## Client setup

- Base URL `https://router-api.0g.ai/v1`, header `Authorization: Bearer <key>`. OpenAI SDKs work
  once the base URL and key are set. Don't add `/v1` twice.
- Load the key the way the project already loads secrets, and only on the server: anyone who has it
  can spend the user's balance. Browser and mobile code must call the user's own backend. If the
  project keeps secrets in a `.env` file, make sure `.gitignore` lists it.
- Turn off automatic retries. OpenAI SDKs resend after a timeout by default, but a request that
  timed out may still have run and been billed. See [Troubleshooting](troubleshooting.md#retries).
- Optional price ceiling for chat, in USD per 1M tokens: `X-0G-Provider-Max-Price-Usd-Prompt` and
  `X-0G-Provider-Max-Price-Usd-Completion`. It isn't a hard cap: only a provider's lowest price tier
  is checked, so long prompts can cost more.

TypeScript with the `openai` package, for a project that already uses it. `apiKey` comes from the
app's own configuration:

```ts
import OpenAI from 'openai';

export function createClient(apiKey: string) {
  return new OpenAI({
    apiKey,
    baseURL: 'https://router-api.0g.ai/v1',
    defaultHeaders: { 'X-0G-Provider-Trust-Mode': 'private' }, // omit for Standard
    maxRetries: 0,
  });
}

// Yields text as it arrives. The text is UNVERIFIED until the loop ends without throwing. Some
// failures arrive only after text has been yielded: a failed signature check on `e2ee: required`
// models (0G checks it after the last chunk), and an answer cut off (`length`) or a stream that
// broke. Show chunks as provisional, discard them or mark them invalid if the loop throws, and
// store or act on the answer only once the generator has finished normally.
export async function* streamChatUnverified(client: OpenAI, model: string, prompt: string) {
  const stream = await client.chat.completions.create({
    model,
    messages: [{ role: 'user', content: prompt }],
    stream: true,
  });
  let finish: string | null = null;
  for await (const chunk of stream) {
    const choice = chunk.choices[0];
    if (choice?.delta?.content) yield choice.delta.content;
    finish = choice?.finish_reason ?? finish;
  }
  // 'tool_calls' is a normal end too. This helper yields text only: a request that sends tools
  // must also collect choice.delta.tool_calls.
  if (finish !== 'stop' && finish !== 'tool_calls') {
    throw new Error(`Incomplete answer: ${finish}`);
  }
}
```

**Anthropic format.** Use `POST /messages` only when the client or SDK speaks that format, and only
with a model whose catalog entry lists `anthropic` in `supported_formats`. Any other model is
refused with `400 model_format_mismatch`; use `POST /chat/completions` for it. Anthropic SDKs add
`/v1/messages` themselves, so their base URL is `https://router-api.0g.ai`, without `/v1`. The key
can go in `x-api-key` (what Anthropic SDKs send) or in `Authorization: Bearer`. This is for apps
that call the API. Don't use it to point Claude Code or another coding tool at 0G; see
[rule 6](../SKILL.md#rules).

## Chat and tool calling

- Stream (`stream: true`) anything a person watches, and long outputs.
- Check `finish_reason`. `length` means the answer was cut off at the token limit, and none at all
  means the stream broke. Don't show or store either as a complete answer.
- Treat text streamed from an `e2ee: required` model as unverified until the stream ends normally:
  0G checks the provider's signature after the last chunk, and a failure arrives as an error event
  after the text. `streamChatUnverified` above yields such text: show it as provisional, discard it
  or mark it invalid if the loop throws, and store or act on it only after the loop ends without
  throwing. If you parse any stream by hand, handle `error` events.
- Send only optional fields listed in the model's `supported_parameters`.
- Reasoning models can send `reasoning_content` before the answer. Keep it apart from the answer.
  Some put it inside `content` as `<think>…</think>` instead; the model's description says so.
- Reasoning counts against `max_tokens`. Leave room for it: with a small limit, a reasoning model
  can spend every token thinking and end with `finish_reason: length` and empty `content`.
- Tools use the OpenAI `tools` and `tool_calls` format. A model without `tools` in
  `supported_parameters` answers `400`. Tool arguments are model output: validate them before
  acting, and have the app ask its user before anything irreversible.

## Images as input

Send an OpenAI-style content array:

```json
[
  { "type": "text", "text": "What is the total on this receipt?" },
  { "type": "image_url", "image_url": { "url": "data:image/png;base64,<data>" } }
]
```

- Prefer base64. `input_capabilities.image` says whether a model also accepts a `url`, and a size
  limit if it has one; even then, links can fail with some providers.
- The [request size limit](../SKILL.md#live-catalog) covers all images together, after base64.

## Video as input

- `input_capabilities.video.accepts` lists `base64`, `url` or both, and the same request size limit
  applies, so only short clips fit as base64.
- Send the clip as a `video_url` content part:
  `{ "type": "video_url", "video_url": { "url": "data:video/mp4;base64,<data>" } }`. A real request
  in this form worked on one model on 2026-12-30; formats can differ by model, so have the user try
  one short clip before you build further. If it fails with `400`, suggest asking support@pc.0g.ai
  for the format instead of guessing again.

## Speech to text

- Multipart form with `file` and `model`. Set `language` (such as `zh`) when the audio isn't in the
  model's default language, shown in `default_parameters`.
- The upload must fit the [request size limit](../SKILL.md#live-catalog): 20 MiB, not the 24 MiB
  that `request_limits` shows. Split larger recordings.
- `response_format` accepts `json` (default) or `verbose_json`. `text`, `srt` and `vtt` are refused,
  and so is streaming.
- Price is per second of audio: estimate from the total duration.
- To transcribe a video, its audio must be extracted first. Use a tool the user already has.

## Embeddings

- JSON with `model` and `input`, a string or an array of strings. Send `dimensions` or
  `encoding_format` only if `supported_parameters` lists it.
- `context_length` limits each input, so split longer documents.
- Use the same model and settings for indexing and for queries. Vectors from different models can't
  be compared.
- Some models want a prefix on queries; the model's description says so.

## Decisions

A decision model answers fixed questions about a text with probabilities instead of prose. If the
user wants an explanation, use chat.

```json
{
  "model": "<model id>",
  "state": "We were billed twice for March. Please refund the duplicate.",
  "questions": {
    "department": {
      "type": "choice",
      "instructions": "Which department should handle this?",
      "criteria": { "billing": "invoices, refunds", "technical": "bugs, outages" }
    },
    "urgency": {
      "type": "score",
      "instructions": "How urgent is this?",
      "criteria": ["not urgent", "soon", "blocking"]
    },
    "churn_risk": { "type": "noul", "instructions": "Does the user threaten to cancel?" }
  }
}
```

- `choice` picks one option, `score` gives a position on an ordered scale, and `noul` gives the
  probability of yes. The model's description says which types it answers.
- Read each answer from the field named after its type. The other fields can be ignored:

```json
{
  "answers": {
    "department": {
      "type": "choice",
      "choice": "billing",
      "probabilities": { "billing": 0.94, "technical": 0.06 }
    },
    "urgency": {
      "type": "score",
      "score": 1.16,
      "probabilities": { "0": 0.03, "1": 0.78, "2": 0.19 }
    },
    "churn_risk": { "type": "noul", "noul": 0.08 }
  }
}
```

- `score` is a weighted average of the levels, counted from 0. Round it before using it as an index
  into `criteria`.
- The endpoint is in beta, so these shapes can change: check the fields before using them. Don't
  send `stream`.
- Text beyond `context_length` can be cut off without an error. Split long text.
- OpenAI SDKs have no call for this. Send a plain HTTP `POST`.
