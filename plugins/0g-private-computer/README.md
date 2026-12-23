# 0G Private Computer

Helps Claude build with [0G Private Computer](https://pc.0g.ai), an OpenAI-compatible API that
serves models from many providers. Claude can:

- **Build:** add chat, streaming, tool calling, image and video understanding, speech-to-text,
  embeddings or decisions (typed classification with probabilities) to your app or script.
- **Answer:** which models are available now, what they cost in US dollars, and which trust modes
  (Standard, Verified, Private) they offer.
- **Fix:** errors, timeouts and models that seem down.

## Try it

Mention 0G in your request:

- "Which 0G models accept images and run in Private mode, and what do they cost?"
- "Add a streaming chat endpoint to this Express app with 0G Private Computer, in Private mode."
- "Write a script that transcribes meeting.mp3 with 0G, and estimate the cost."
- "My app gets a 401 from router-api.0g.ai. What should I check?"

## Before you start

Asking about models needs no account. To run the code Claude writes, sign in at
[pc.0g.ai](https://pc.0g.ai), create a key under [API keys](https://pc.0g.ai/dashboard/api-keys),
and store it where your app reads its secrets. Requests your app makes are paid from your 0G Private
Computer balance.

**Keep the key out of the chat.** The plugin tells Claude never to ask for it, read it or print it.

## What it runs, fetches and sends

The plugin contains only instructions, in Markdown. It has no MCP server, hooks, scripts or
dependencies, and it collects nothing itself.

| Who                       | What happens                                                                                                                                           | Host               |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------ |
| Claude, while helping you | Fetches the public model and provider lists (for example with `curl`). No key, no cost, and none of your content is sent.                              | `router-api.0g.ai` |
| Your app, when you run it | Sends your key and the content of your requests: prompts, images, video, audio or text. 0G passes the content to the provider that serves the request. | `router-api.0g.ai` |

Claude writes the code and estimates the cost. You run it.

**Who can read what your app sends** depends on the trust mode:

- **Standard**, the default, can use any provider. Its operator or the model company may be able to
  read your content.
- **Verified** uses attested providers. The model company can read content that is relayed to it.
- **Private** uses only providers that run the model inside a hardware enclave. 0G's privacy policy
  says neither 0G nor the provider's operator can read it.

According to the [privacy policy](https://pc.0g.ai/privacy), 0G doesn't keep the content of ordinary
requests on its servers. It keeps usage records such as model, token counts and cost for 90 days,
and then as daily totals. Its logs keep IP addresses and user agents for 7 to 30 days. Providers
follow their own policies. The [terms](https://pc.0g.ai/terms) don't allow health records, payment
card data or children's data without a written agreement.

## What it doesn't do

- Generate or edit images, video or audio.
- Connect Claude Code or another coding tool to 0G models, or change its settings.
- Make payments or add funds. You manage your balance on pc.0g.ai, which accepts cards and also
  digital assets; the plugin has no part in either.
- Run code that uses your key, or install packages.

## Troubleshooting

- **Claude doesn't use the plugin:** mention "0G" in your request, or run
  `/0g-private-computer:build-with-0g` in Claude Code.
- **Claude can't load the model list:** its environment may block `router-api.0g.ai`. Allow that
  host, or open [pc.0g.ai/models](https://pc.0g.ai/models) yourself.
- **`401`:** your app isn't sending a valid key. Check the setting name and that your app loads it.
- **`402`:** your balance is used up. Check it on [pc.0g.ai](https://pc.0g.ai/dashboard/overview).
- **`503`:** no provider is available for that model and trust mode. See
  [model status](https://pc.0g.ai/status), or choose another model.

For anything else, paste the error (never the key) and ask Claude.

## Support

- **Plugin problems:** [GitHub issues](https://github.com/0gfoundation/0g-agent-skills/issues)
- **Account, billing and API problems:** support@pc.0g.ai
- **Security concerns:** support@pc.0g.ai. Please don't open a public issue.
- **Privacy requests:** privacy@pc.0g.ai

[Privacy policy](https://pc.0g.ai/privacy) · [Terms of service](https://pc.0g.ai/terms) · MIT
license
