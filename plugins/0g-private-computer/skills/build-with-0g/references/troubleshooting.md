# Fix: errors, timeouts and models that seem down

The rules in [SKILL.md](../SKILL.md) apply here. Find the cause before changing code, and change as
little as possible. Ask for the status code, the error body and the `request_id`, never the key.

## Errors

Most error bodies have `error.type`, `error.code` and `error.message`. A rejection at the gateway
can have only a message, with type `gateway_error`.

| Status | Common `error.code`                                                                          | Meaning and fix                                                                                                                                                                                           |
| ------ | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `400`  | `invalid_request`, `invalid_provider_header`, `invalid_max_price_usd`                        | Malformed body or header. Compare the request with the model's catalog entry.                                                                                                                             |
| `400`  | `invalid_trust_mode`                                                                         | The trust mode must be `standard`, `verified` or `private`.                                                                                                                                               |
| `400`  | `no_provider_within_max_price`                                                               | Every provider is above the price ceiling or lists no price for it. The user decides whether to raise it.                                                                                                 |
| `400`  | `model_not_capable`, `unsupported_parameter`, `model_format_mismatch`                        | No provider of this model accepts that input, parameter or API format (see `supported_formats`). Change the request or pick another model.                                                                |
| `400`  | `sealed_request_file_part`                                                                   | Models with `e2ee: required` refuse file attachments. Extract the text and send that. Don't turn encryption off for the user.                                                                             |
| `401`  | `missing_authorization`, `invalid_api_key`                                                   | See [401](#401).                                                                                                                                                                                          |
| `402`  | `insufficient_balance_inflight`                                                              | Not an empty balance: requests running in parallel have reserved it. Retry briefly with backoff, run fewer at once, or set `max_tokens` close to what is needed.                                          |
| `402`  | `insufficient_balance`, `pay_no_balance`, `pay_insufficient_spendable`, `pay_debt_threshold` | The balance is used up or too low. The user checks it on https://pc.0g.ai/dashboard/overview and decides what to do.                                                                                      |
| `403`  | `insufficient_scope`, `mgmt_key_not_allowed`, `model_not_allowed`, `trust_mode_mismatch`     | The key isn't allowed to do this, or its saved rules refuse it. Model calls need an `sk-` key, not an `mk-` management key.                                                                               |
| `403`  | `encrypted_transit_mismatch`                                                                 | Encryption is required, but this model, endpoint or pinned provider doesn't support it. Pick a model with `e2ee: required`. The Router may already have received the content in plaintext: tell the user. |
| `403`  | `pay_account_cap`, `pay_service_cap`                                                         | A spending cap was reached. The user contacts support.                                                                                                                                                    |
| `404`  | `model_not_found`                                                                            | Wrong path or unknown model id. Check for a doubled `/v1`, and look the id up in the live catalog.                                                                                                        |
| `413`  | `payload_too_large`, or none                                                                 | Over the [request size limit](../SKILL.md#live-catalog): 20 MiB, or 10 MiB for models with `e2ee: required`.                                                                                              |
| `422`  |                                                                                              | The provider refused the content, such as a malformed decisions question. Change the request.                                                                                                             |
| `429`  | `rate_limit_exceeded`, `fair_share_exceeded`                                                 | Too many requests. Wait for `Retry-After` (seconds).                                                                                                                                                      |
| `429`  | `credit_limit_exceeded`                                                                      | The key reached its own spending limit. The user raises it, or waits for its reset, which can be hours away or never.                                                                                     |
| `500`  |                                                                                              | A problem at 0G. Report it with the `request_id`.                                                                                                                                                         |
| `502`  | `provider_error`                                                                             | A provider failed. A short retry may help.                                                                                                                                                                |
| `503`  | `no_available_provider`                                                                      | No healthy provider for this model. See [Model status](#model-status).                                                                                                                                    |
| `503`  | `no_provider_for_trust_mode`                                                                 | No provider offers the requested mode now. Wait, or let the user pick another model. Don't lower the mode for them.                                                                                       |
| `503`  | `no_encrypted_provider`, `no_provider_for_encrypted_transit`                                 | No provider can take an encrypted request now. Wait, or let the user pick another model. Don't turn encryption off for them.                                                                              |
| `503`  | `vault_unavailable`, `pay_gate_unavailable`                                                  | A short billing-service fault, not a model outage. Retry with backoff.                                                                                                                                    |
| `504`  | `non_streaming_timeout`                                                                      | The answer took too long. Send it again with `stream: true`, or ask for a shorter output.                                                                                                                 |

## Retries

Decide by `error.code`, not only by status. Limit every retry to a few attempts.

| Situation                                                                                       | Rule                                                                                                                                                 |
| ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `402 insufficient_balance_inflight`, `502`, `503 vault_unavailable`, `503 pay_gate_unavailable` | Retry a few times with backoff.                                                                                                                      |
| `429`, except `credit_limit_exceeded`                                                           | Wait for `Retry-After`, then retry.                                                                                                                  |
| `429 credit_limit_exceeded`, and any other `400` to `404`, `413` or `422`                       | Don't retry until something has changed.                                                                                                             |
| `504`                                                                                           | Don't resend unchanged; stream instead.                                                                                                              |
| `500`, other `503`                                                                              | Don't loop. Wait or switch model.                                                                                                                    |
| The client timed out                                                                            | The request may have run and been billed. The user checks https://pc.0g.ai/dashboard/overview before resending. Use `stream: true` for long outputs. |

## 401

Check these in the code, without looking at the key's value:

1. The key travels in the header the client uses, with the base URL that client expects:
   - OpenAI clients and plain HTTP: `Authorization: Bearer <key>`, base URL
     `https://router-api.0g.ai/v1`.
   - Apps using Anthropic SDKs: `x-api-key` (what they send) or `Authorization: Bearer`, base URL
     `https://router-api.0g.ai` without `/v1`, because the SDK adds `/v1/messages` itself. Don't add
     `/v1` to fix a `401`: a doubled `/v1` gives `404`. This is for apps that call the API, not for
     setting up a coding tool (see [rule 6](../SKILL.md#rules)).
2. The setting name in the code matches the one the user filled in, and the app loads that file or
   secret store in the environment where it fails.
3. No other credential overrides it, such as a different key already set for the same SDK.

If all three are right, the key may be mistyped or revoked. The user checks it, or creates a new
one, at https://pc.0g.ai/dashboard/api-keys.

## Model status

The user can open https://pc.0g.ai/status to see model health over the last 2 hours. You can read
`is_healthy` for each provider in `/v1/providers?canonical_id=<model id>`.

- **Unhealthy** (`false`; `null` means unknown): the user's code is probably fine. Suggest another
  model, or waiting.
- **Healthy:** look at the request instead. One user's request can still fail on a healthy model.

A model's own statement about which model it is proves nothing. Check the `model` value the code
sends, and the usage page.

## Getting help

Point the user to support@pc.0g.ai, with the model id, the time and the `request_id`, but never the
key. Problems with this plugin go to https://github.com/0gfoundation/0g-agent-skills/issues.
