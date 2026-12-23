# Fix: errors, timeouts and models that seem down

The rules in [SKILL.md](../SKILL.md) apply here. Find the cause before changing code, and change as
little as possible. Ask for the status code, the error body and the `request_id`, never the key.

## Errors

Most error bodies have `error.type`, `error.code` and `error.message`. A rejection at the gateway
can have only a message, with type `gateway_error`.

| Status | Common `error.code`                                           | Meaning and fix                                                                                                     |
| ------ | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `400`  | `invalid_body`, `invalid_provider_header`                     | Malformed body or header, or a feature the model lacks. Compare the request with the model's catalog entry.         |
| `400`  | `invalid_trust_mode`                                          | The trust mode must be `standard`, `verified` or `private`.                                                         |
| `400`  | `no_provider_within_max_price`                                | The price ceiling is below every provider's price. The user decides whether to raise it.                            |
| `400`  | `model_not_capable`                                           | No provider of this model accepts that input on this endpoint. Pick another model.                                  |
| `401`  | `missing_authorization`, `invalid_api_key`, `api_key_revoked` | See [401](#401).                                                                                                    |
| `402`  | `insufficient_balance`                                        | The balance is used up. The user checks it on https://pc.0g.ai/dashboard/overview and decides what to do.           |
| `403`  | `access_denied`, `insufficient_scope`                         | The key isn't allowed to do this. Model calls need an `sk-` key, not an `mk-` management key.                       |
| `404`  |                                                               | Wrong path or unknown model id. Check for a doubled `/v1`, and look the id up in the live catalog.                  |
| `413`  |                                                               | The request is too large. See `request_limits` in `/v1/models`.                                                     |
| `429`  | `rate_limit_exceeded`                                         | Too many requests. Wait for `Retry-After` (seconds). The `X-RateLimit-*` response headers show the limit.           |
| `500`  | `internal_error`                                              | A problem at 0G. Report it with the `request_id`.                                                                   |
| `502`  | `provider_error`                                              | Every provider tried has failed. One retry may help.                                                                |
| `503`  | `no_available_provider`                                       | No healthy provider for this model. See [Model status](#model-status).                                              |
| `503`  | `no_provider_for_trust_mode`                                  | No provider offers the requested mode now. Wait, or let the user pick another model. Don't lower the mode for them. |

## Retries

| Situation                  | Rule                                                                                                                                                 |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `400`, `401`, `402`, `403` | Don't retry until something has changed.                                                                                                             |
| `429`                      | Wait for `Retry-After`, then retry.                                                                                                                  |
| `502`                      | Retry once.                                                                                                                                          |
| `500`, `503`               | Don't loop. Wait or switch model.                                                                                                                    |
| The client timed out       | The request may have run and been billed. The user checks https://pc.0g.ai/dashboard/overview before resending. Use `stream: true` for long outputs. |

## 401

Check these in the code, without looking at the key's value:

1. The header is `Authorization: Bearer <key>` and the base URL is `https://router-api.0g.ai/v1`.
2. The setting name in the code matches the one the user filled in, and the app loads that file or
   secret store in the environment where it fails.
3. No other credential overrides it, such as a different key already set for the same SDK.

If all three are right, the key may be mistyped or revoked. The user checks it, or creates a new
one, at https://pc.0g.ai/dashboard/api-keys.

## Model status

The user can open https://pc.0g.ai/status to see model health over the last 2 hours. You can read
`is_healthy` for each provider in `/v1/providers?canonical_id=<model id>`.

- **Unhealthy:** the user's code is probably fine. Suggest another model, or waiting.
- **Healthy:** look at the request instead. One user's request can still fail on a healthy model.

A model's own statement about which model it is proves nothing. Check the `model` value the code
sends, and the usage page.

## Getting help

Point the user to support@pc.0g.ai, with the model id, the time and the `request_id`, but never the
key. Problems with this plugin go to https://github.com/0gfoundation/0g-agent-skills/issues.
