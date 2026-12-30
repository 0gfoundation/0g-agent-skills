# 0G Private API

Helps Claude build with [0G Private API](https://pc.0g.ai), an OpenAI-compatible API that serves
models from many providers. Claude can:

- **Build:** add chat, streaming, tool calling, image and video understanding, speech-to-text,
  embeddings or decisions (typed classification with probabilities) to your app or script.
- **Answer:** which models are available now, what they cost in US dollars, and which trust modes
  (Standard, Verified, Private) they offer.
- **Fix:** errors, timeouts and models that seem down.

## Try it

Say in your request that you want to use 0G's models:

- "Which 0G models accept images and run in Private mode, and what do they cost?"
- "Add a streaming chat endpoint to this Express app with 0G Private API, in Private mode."
- "Write a script that transcribes meeting.mp3 with 0G, and estimate the cost."
- "My app gets a 401 from router-api.0g.ai. What should I check?"

## Install

The plugin isn't listed in Anthropic's plugin directory or in a marketplace yet. To try it in Claude
Code now, clone this repository once, then start Claude Code from your own project with the plugin's
folder:

```bash
git clone https://github.com/0gfoundation/0g-agent-skills.git ~/0g-agent-skills
cd /path/to/your-project
claude --plugin-dir ~/0g-agent-skills/plugins/0g-private-computer
```

Start it from your own project, not from the clone: the clone's own `CLAUDE.md` and `AGENTS.md`,
written for this repository's other skills, would load too. `--plugin-dir` loads the plugin for that
session only. This section will give the install command once the plugin is listed.

## Before you start

Asking about models needs no account. The service is for people aged 18 or older. To run the code
Claude writes, sign in at [pc.0g.ai](https://pc.0g.ai), create a key under
[API keys](https://pc.0g.ai/dashboard/api-keys), and store it where your app reads its secrets. Your
account is identified by a digital wallet: you connect your own, or a social login creates one for
you. Requests your app makes are paid from your 0G Private API balance.

**Keep the key out of the chat.** The plugin tells Claude never to ask for it, read it or print it.

## What it runs, fetches and sends

The plugin contains only instructions, in Markdown. It has no MCP server, hooks, scripts or
dependencies, and it collects nothing itself.

| Who                       | What happens                                                                                                                                                                       | Host               |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| Claude, while helping you | Fetches the public model and provider lists (for example with `curl`). No key, no cost, and none of your content is sent.                                                          | `router-api.0g.ai` |
| Your app, when you run it | Sends your key and the content of your requests: prompts, images, video, audio or text. 0G passes the content, and your app's user agent, to the provider that serves the request. | `router-api.0g.ai` |

Claude writes the code and estimates the cost. You run it.

**Who can read what your app sends** depends on the trust mode:

- **Standard**, the default, can use any provider. The provider's operator, the model company or,
  for some models, 0G itself may be able to read your content.
- **Verified** uses attested providers. The model company can read content that is relayed to it.
- **Private** uses only providers that run the model inside a hardware enclave (TEE), so the
  provider's operator can't read your content.

Providers may be in other countries, including China, and the plugin can't guarantee where your
content is processed.

**0G itself is a separate question, even in Private mode.** 0G's router can read a request on its
way to the provider unless the request is encrypted for the provider's enclave, and 0G does that
only for some models. The model list marks them `e2ee: required`, and it applies to chat, embeddings
and decisions requests, not to `/v1/responses`. If 0G must not be able to read your content, ask
Claude for one of these models and for code that requires encrypted transit.

For a model without `e2ee: required`, 0G's router can read the request, also in Private mode. Where
the privacy policy's summary differs, rely on the model's `e2ee` value. These are 0G's published
statements; the plugin can't check them.

According to the [privacy policy](https://pc.0g.ai/privacy), 0G doesn't keep the content of ordinary
requests on its servers. It keeps usage records such as model, token counts and cost for 90 days,
and then permanent daily totals. Its logs keep IP addresses and user agents for 7 to 30 days.
Account data is kept longer; see the policy. Some models, such as `0gm-2.0`, store your
conversations. This summary doesn't cover them, and the plugin doesn't write code for them.
Providers follow their own policies. The [terms](https://pc.0g.ai/terms) don't allow health records,
payment card data or children's data without a written agreement.

## What it doesn't do

- Generate or edit images, video or audio.
- Connect Claude Code or another coding tool to 0G models, or change its settings.
- Make payments or add funds. You manage your balance on pc.0g.ai, which accepts card payments in US
  dollars (through Stripe) and on-chain payments. The plugin has no part in either.
- Run code that uses your key, or install packages.

## Troubleshooting

- **Claude doesn't use the plugin:** mention "0G Private API" in your request, or run
  `/0g-private-computer:build-with-0g` in Claude Code.
- **Claude can't load the model list:** its environment may block `router-api.0g.ai`. Allow that
  host, or open [pc.0g.ai/models](https://pc.0g.ai/models) yourself.
- **`401`:** your app isn't sending a valid key. Check the setting name and that your app loads it.
- **`402`:** usually, your balance is too low. Check it on
  [pc.0g.ai](https://pc.0g.ai/dashboard/overview). It can also mean that requests running in
  parallel have reserved it.
- **`503`:** usually, no provider is available for that model and trust mode. See
  [model status](https://pc.0g.ai/status), or choose another model. It can also be a short billing
  fault, so check the error code first.

For anything else, paste the error (never the key) and ask Claude.

## Support

- **Plugin problems:** [GitHub issues](https://github.com/0gfoundation/0g-agent-skills/issues)
- **Account, billing and API problems:** support@pc.0g.ai
- **Security concerns:** support@pc.0g.ai. Please don't open a public issue.
- **Privacy requests:** privacy@pc.0g.ai

[Privacy policy](https://pc.0g.ai/privacy) · [Terms of service](https://pc.0g.ai/terms) · MIT
license
