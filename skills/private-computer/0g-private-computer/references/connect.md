# 0G Private API: Connect flow

Part of the 0g-private-computer skill. Read [SKILL.md](../SKILL.md) first: its ground rules apply
here, and it decides whether this is the right flow. This flow connects a coding tool to 0G models
through the 0gpc CLI.

## Running the CLI

Wherever this section says `0gpc`, run `npx -y @0gfoundation/0gpc@latest`. A global `0gpc` is fine
too if `0gpc -v` prints 0.4.5 or later. 0gpc 0.4.5 runs only on macOS on Apple silicon, with Node.js
22+; on any other platform npm refuses to install it.

This flow is written for 0gpc 0.4.5. Where a command here fails or `0gpc -h` describes it
differently, follow `0gpc -h`, and never guess a flag. No 0gpc command asks questions, so every
command below can run in your shell; only `key set` needs the user's own terminal, because it reads
the key from a hidden prompt.

| Command                                    | Effect                                       | Ask first?                             |
| ------------------------------------------ | -------------------------------------------- | -------------------------------------- |
| `0gpc -v` / `0gpc -h`                      | Version / help                               | No                                     |
| `0gpc status --json`                       | Connected tools and their models             | No                                     |
| `0gpc doctor --offline`                    | Check local config, no network               | No                                     |
| `0gpc doctor --network`                    | Check key, balance, permissions              | Yes, may cost                          |
| `0gpc apply <tool> --model <id> --dry-run` | Preview only                                 | No                                     |
| `0gpc apply <tool> --model <id> --yes`     | Write config, for every project              | Yes, after preview                     |
| `0gpc reset <tool> --scope user --dry-run` | Preview what disconnecting removes           | No                                     |
| `0gpc reset <tool> --scope user --yes`     | Remove only what 0gpc added; the key is kept | Yes                                    |
| `0gpc key set`                             | Hidden key entry                             | The user runs it in their own terminal |

Tools: `claude`, `opencode`, `pi`, `hermes`, `codex`. `apply` always writes the tool's user-level
configuration, which every project on this machine uses; project-level connections exist only from
older versions. A non-zero exit means stop: don't run the same write again; go to
[Troubleshooting](troubleshooting.md).

To check health, run `status --json` and `doctor --offline` and report; nothing else. To disconnect,
run `status --json`, confirm which tool, run `reset <tool> --scope user --dry-run` and show it, say
that only what 0gpc added is removed and the key stays, then run it with `--yes` after the user
agrees. If `status` shows a connection left over from an older version for this directory, the
`--dry-run` without `--scope user` shows that one.

## Steps

One tool per pass. Each step has a finish line; don't move on until it is met. If the user's message
already fixes a value (tool, scope, model, trust mode), use it without asking again, but still show
it in the preview.

**Step 1: Environment and plan.** Run `0gpc -v`, `0gpc status --json` and `0gpc doctor --offline`.
Note which agent you are running in. If it is one 0gpc cannot configure (see
[Not available](#not-available-in-0gpc-045)), say so now and offer to connect another supported tool
the user has; don't hand-edit your own config. Then tell the user the plan in a few lines: check the
key, confirm the trust mode, choose a model, preview the exact changes, write only after their OK,
verify, restart. Nothing changes before step 6. Done when the CLI runs, you know which tools are
connected and what doctor flags, and the user has seen the plan. If Node.js is missing or older than
22, stop and show the fix: https://nodejs.org/en/download/, or `nvm install 22 && nvm use 22`.

**Step 2: Key.** If there is no saved key, ask the user to create one at
https://pc.0g.ai/dashboard/api-keys if needed, open a separate terminal and run

```
npx @0gfoundation/0gpc@latest key set
```

paste the key at the hidden prompt, and tell you when it is done. Then run `0gpc status --json`
again. Done when status shows a saved key. Creating the key and adding balance happen on pc.0g.ai
and only the user can do them.

**Step 3: Trust mode.** 0gpc cannot set the trust mode; every request from the tool uses the API
key's default. New keys default to **Standard**. For private inference, the usual reason to use 0G
Private API, the user sets the key to **Private** at Dashboard → API Keys → ⋯ → Edit on pc.0g.ai.
Codex is the exception: 0gpc connects it to standard routes only, so it can't run in Private mode;
say so before going on if the user wants Private. Tell them this and ask which mode they are using.
Done when the user has stated the trust mode. Only the user can change it.

**Step 4: Tool and model.**

- Tool: one of the five. If it is not installed, the dry-run in step 5 will say so; stop there.
- Scope: always the tool's user-level configuration, so the change applies to every project on this
  machine. Say so; there is no per-project option.
- Model: list chat models as in [List available models](../SKILL.md#list-available-models): the
  `/v1/models` entries whose `type` is `chatbot`. For coding tools, prefer models with tool calling
  (`tools` in `supported_parameters`) and a long context. Offer one recommendation plus up to two
  alternatives, with price, context length and capabilities. If the user chose Private, pick a model
  served by a TEE-attested provider. Never make up a model id; the dry-run in step 5 rejects a model
  the tool can't use.

Done when tool and model id are both fixed.

**Step 5: Preview.** Run `0gpc apply <tool> --model <id> --dry-run`. Show the full output in a code
block, then one line: which tool, which file(s), which model. Point out that only the listed fields
change and everything else in those files stays, and that it applies to every project.

If the tool signs in with an official subscription today (Claude Code with a Claude plan, Codex with
ChatGPT), say it before asking: after this change the tool sends its requests to 0G with the API key
and stops using the subscription, in every project, until it is reset with
`0gpc reset <tool> --scope user --yes`. The subscription itself is not cancelled; it just isn't
used. If the dry-run exits 7 (`E_CONFLICT`), the fields it lists hold values the user or another
tool set, and 0gpc won't take them over on its own. Show those fields and what they hold now.
`--replace` overwrites them, so offer it only as the user's choice, preview it with
`0gpc apply <tool> --model <id> --replace --dry-run`, and never run the `--replace --yes` command
0gpc suggests without the user's yes to losing those values.

Ask whether to apply exactly this. Done when the user explicitly says yes. A question or a change of
mind goes back to step 4.

**Step 6: Write.** If anything changed since the preview (directory, config, the user's choices), go
back to step 5. Otherwise run the same command with `--yes` in place of `--dry-run`. Done when it
exits 0. On failure, don't retry; troubleshoot.

**Step 7: Verify.** Run `0gpc doctor --offline`. A warning that an official subscription login is
shadowed is expected after step 5's notice; repeat the way back from it. Offer
`0gpc doctor --network` and say it may cost a very small amount. Done when the offline check passes,
and the network check too if the user accepted it.

**Step 8: Report.** Use this template every time, translated into the user's language:

```
0G Private API connected
Tool:        <tool>
Model:       <model id>
Trust mode:  <as stated by the user> (set on the API key)
Changed:     <files listed in the preview>
Check:       offline <pass|fail>, network <pass|fail|skipped>
Applies to:  every project on this machine
Next:        fully quit and restart <tool>
Undo:        0gpc reset <tool> --scope user --yes (your subscription login works again)
```

Then explain how to confirm it works: after restarting, send the tool any prompt. It is working if
the tool answers and a new request shows up in usage at https://pc.0g.ai/dashboard/overview.

If the tool you just configured is the one you are running in, say plainly that this conversation
keeps its current model and the new one applies after restart. Don't claim the switch is already
live.

## Not available in 0gpc 0.4.5

Say so plainly instead of improvising, and don't hand-write config as a workaround: Windows, Linux
and Intel Macs; OpenCode 2.0 to 2.3; Hermes profiles other than the default; a connection for one
project only; setting the trust mode from the CLI; Private mode on Codex. For manual setup, point to
the connection values at https://pc.0g.ai/docs/agent-integrations/overview.md#connection-values.

## Tool reference

| Tool id    | Product                            | Files 0gpc writes (user level)                         |
| ---------- | ---------------------------------- | ------------------------------------------------------ |
| `claude`   | Claude Code                        | `~/.claude/settings.json`                              |
| `opencode` | OpenCode 1.x or 2.4+               | under `~/.config/opencode/`                            |
| `pi`       | Pi                                 | `~/.pi/agent/models.json`, `~/.pi/agent/settings.json` |
| `hermes`   | Hermes Agent, default profile only | `~/.hermes/config.yaml`, `~/.hermes/.env`              |
| `codex`    | Codex, standard trust mode only    | `~/.codex/config.toml` (or `$CODEX_HOME/config.toml`)  |

- Every tool reads its config at startup, so the user has to fully quit and reopen it.
- 0gpc touches only the fields it writes. For Codex it supplies the key through its own auth
  command, so there is no `ZG_API_KEY` to export.
- 0gpc's own files: `~/.config/0gpc/config.toml` (connections), `~/.local/share/0gpc/keys/` (saved
  keys), `~/.local/state/0gpc/` (history and backups). XDG paths are respected; `ZGPC_HOME` moves
  all of them. Never read, print or copy anything from the keys directory, and don't delete the
  state directory: it is what makes undo possible.
