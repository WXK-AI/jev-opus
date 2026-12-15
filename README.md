<h1 align="center"><img src="assets/banner.svg" width="860" alt="jev-opus: Claude Opus 5.5 with effort re-picked by Jev at every step (medium, then high after a failing test, back to medium once it passes) over one unbroken prompt cache"></h1>

**Claude Opus 5.5 in Claude Code, with the effort level re-decided at every step, without breaking the prompt cache.**

[![npm](https://img.shields.io/npm/v/jev-opus)](https://www.npmjs.com/package/jev-opus) [![ci](https://github.com/WXK-AI/jev-opus/actions/workflows/ci.yml/badge.svg)](https://github.com/WXK-AI/jev-opus/actions/workflows/ci.yml)

```bash
npm install -g jev-opus && jev-opus init && jev-opus claude
```

<p align="center"><img src="assets/demo.svg" width="860" alt="Effort switches medium → high → medium inside one Claude Code prompt while the prompt cache keeps growing"></p>

jev-opus runs Claude Code on `claude-opus-5-5`. When a prompt arrives, the [TypeSafe Jev](https://typesafe.ai) System-1 reflex (or local heuristics, if you have no Jev key) picks an effort level. It picks again after every tool batch, before Claude's next API call. A failing test raises the effort for the next step, and once the same check passes, effort steps back down. All of this happens inside one prompt, over one prompt cache.

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Install and setup](#install-and-setup)
- [Usage](#usage)
  - [Your normal Claude Code (gateway mode)](#your-normal-claude-code-gateway-mode)
  - [Other Claude Code surfaces](#other-claude-code-surfaces)
  - [Let jev-opus drive the session (driver mode)](#let-jev-opus-drive-the-session-driver-mode)
  - [Claude Code plugin](#claude-code-plugin)
  - [Audit history](#audit-history)
  - [Library](#library)
- [Effort range](#effort-range)
- [Seeing the effort change](#seeing-the-effort-change)
- [Configuration](#configuration)
- [How the effort is chosen](#how-the-effort-is-chosen)
- [Transcript integrity, privacy and accounting](#transcript-integrity-privacy-and-accounting)
- [Credentials and isolation](#credentials-and-isolation)
- [Files jev-opus writes](#files-jev-opus-writes)
- [Project structure](#project-structure)
- [Development](#development)
- [License](#license)

## Features

- **Per-step effort.** Effort is chosen at task start and re-chosen after every tool batch, within a range you set (`low` to `high` by default).
- **Cache-safe.** Effort changes are sent as per-message effort statements and replayed byte-identically on later requests, so the cached prefix stays valid.
- **Two ways to run:**
  - `jev-opus claude` opens your normal interactive Claude Code with an **Opus 5.5 · Jev** entry in `/model`.
  - `jev-opus "task"` drives a headless Claude Code session through the Agent SDK.
- **Works without a Jev key.** If no key is configured, routing falls back to local heuristics.
- **Visible decisions.** A live status line and inline badges show the effort path and the reason for each change.
- **Audit trail.** An append-only journal records every gateway decision, and `jev-opus audit` lets you inspect why effort was held or changed.
- **Claude Code plugin.** `/jev-opus:jev` hands a task to a Jev-steered run from any chat, including the desktop app.

A real run in Claude Code 2.1.281, fixing two bugs in a date library (`jev-opus audit` output):

```
D-fda4d1c7 · MEDIUM · 1 attempts (completed) · 808 observed output tokens
  difficulty 1.1/4 → low; debugging floor medium
D-aeab8b84 · MEDIUM → HIGH · 1 attempts (completed) · 381 observed output tokens
  failing checks → recovery effort; diagnosing → +1
D-b73cb943 · HIGH → MEDIUM · 1 attempts (completed) · 175 observed output tokens
  failing check now passes → release hold; verifying → -1
```

## How it works

Normally, changing `effort` between requests changes the request prefix, which throws away the prompt cache. Opus 5.5 also accepts effort as a **per-message statement** inside the conversation. jev-opus only ever changes effort that way. It also keeps every earlier statement in place on later requests, so the history the model saw never changes.

The two modes give the same guarantee:

- **Gateway (`jev-opus claude`, `jev-opus gateway`).** Claude Code sends its requests to a local gateway. Jev decides the effort, and the gateway inserts the effort statement before the turn it governs, then forwards the request to the Anthropic API.
- **Driver (`jev-opus "task"`).** jev-opus runs Claude Code headless through the Agent SDK. After each tool batch, a hook calls `applyFlagSettings({ effortLevel })`, and Claude Code sends that as a per-turn statement.

## Requirements

- Node.js 22.18 or newer.
- [Claude Code](https://code.claude.com) 2.1.280 or newer, logged in (`claude auth login`).
- Optionally, a Jev key. That is either a [TypeSafe](https://typesafe.ai) key (`apikey_…`) or an [OpenRouter](https://openrouter.ai/keys) key (`sk-or-…`), which reaches the same Jev model through TypeSafe. Without a key, jev-opus uses local heuristics.

## Install and setup

```bash
npm install -g jev-opus      # or run without installing: npx jev-opus …
jev-opus init                # asks for your Jev key and writes ~/.config/jev-opus/.env
jev-opus doctor              # checks Claude Code, your credential, Jev, and a real Opus 5.5 call
```

`jev-opus init` writes the config file with owner-only permissions. It refuses to overwrite an existing file. If you skip `init`, the first interactive run asks for the key once.

`jev-opus doctor` checks four things:
- that a new-enough `claude` binary can be found;
- which Claude credential will be used;
- one Jev classification;
- one minimal Claude call at effort `low`. This call is billed.

## Usage

| Command | What it does |
| --- | --- |
| `jev-opus claude [args…]` | Your normal interactive Claude Code, with "Opus 5.5 · Jev" selected in `/model` |
| `jev-opus gateway [--port n]` | A standalone gateway for VS Code, JetBrains or Agent SDK apps (default port 47821) |
| `jev-opus "prompt"` | Driver mode: run one prompt in the current directory, then exit |
| `jev-opus` | Driver mode: interactive session |
| `jev-opus --route-only "prompt"` | Show Jev's effort decision for a prompt without calling Claude |
| `jev-opus audit [D-id] [--json] [--holds]` | Inspect gateway decisions, attempts and usage |
| `jev-opus doctor` | Check Claude Code, credentials and the Jev API |
| `jev-opus init` | Create the config file (asks for your Jev key) |
| `jev-opus statusline` | The Claude Code `statusLine` command that jev-opus installs; not meant to be run by hand |
| `jev-opus --help` / `--version` | Help text / package version |

### Your normal Claude Code (gateway mode)

```bash
jev-opus claude                 # any `claude` arguments work: jev-opus claude -c, jev-opus claude -p "…"
```

This opens the regular interactive Claude Code, with the same interface, tools and approvals. It adds a model entry, **Opus 5.5 · Jev**, and selects it for you. While that model is selected, Jev re-picks the effort before every API call. Pick any other model in `/model` and requests pass through untouched.

Under the hood, `jev-opus claude` starts a small local gateway on `127.0.0.1` and points Claude Code at it through `ANTHROPIC_BASE_URL`. This is an officially supported setup, and it keeps your claude.ai login. For each request on the Jev model, the gateway asks Jev and inserts a per-message effort statement at the turn it governs. It replays every earlier insertion on later requests, so the cached prefix and preserved-thinking blocks stay valid. In a live test, effort went medium → low → high → high → low inside one prompt while cache reads grew on every call.

- **Manual changes win.** Running `/effort <level>` yourself pauses Jev until your next prompt.
- **Subagents** are routed as their own threads.
- **Side requests are never routed.** This covers token counting (`/v1/messages/count_tokens`), short requests without tools (titles, summaries) and Claude Code's next-prompt suggestion. They still carry their own branch's earlier statements, so they share the cache and count the same transcript the model sees. They create no decision, journal entry or status change. If journal recovery fails, the gateway returns an error instead of forwarding a transcript with missing statements.

Arguments after `jev-opus claude` go to Claude Code itself, so this mode takes its effort range only from environment variables (see [Effort range](#effort-range)).

### Other Claude Code surfaces

Start a long-running gateway, then point the surface at it:

```bash
jev-opus gateway                # http://127.0.0.1:47821; decisions are logged to ~/.config/jev-opus/gateway.log
```

The gateway prints the environment variables for Claude Code: `ANTHROPIC_BASE_URL`, `ANTHROPIC_CUSTOM_HEADERS` and the custom model option. Both of the first two are required, because the custom header carries a random token that the gateway checks before it accepts API traffic. Treat the token as a temporary secret, and pass the `x-jev-gateway-token` header with direct HTTP clients.

The gateway also prints hook settings for inline badges. Merge them into the client's Claude Code settings while that gateway is running. Restarting the gateway generates a new token and hook URL. `jev-opus claude` wires both up automatically on each launch.

| Surface | How | Works with a claude.ai subscription? |
| --- | --- | --- |
| Terminal `claude` | `jev-opus claude`, or export the printed env before `claude` | **Yes** (tested) |
| VS Code extension | Put the printed env in `claudeCode.environmentVariables` | Yes (same mechanism; not yet tested) |
| JetBrains plugin, Agent SDK apps | Set the printed env for the process | Yes (same mechanism; not yet tested) |
| Claude desktop app, Code tab | The app ignores `ANTHROPIC_BASE_URL`. It uses gateways only in its "Claude Desktop on 3P" mode (Developer → Configure Third-Party Inference → Gateway), which replaces your claude.ai account with an **Anthropic API key**. | **No.** Use `jev-opus claude` in the app's terminal panel instead. |
| claude.ai web, mobile, cloud sessions | Not routable | No |

Set `JEV_GATEWAY_DEBUG=1` to log each request's model and message layout. Credentials are never logged.

### Let jev-opus drive the session (driver mode)

```bash
jev-opus "fix the failing date tests"            # one prompt in the current directory
jev-opus                                          # interactive session
jev-opus --route-only "design our billing queue"  # see Jev's decision; no Claude call
jev-opus -v -w ../repo "…"                        # routing reasons, every tool result, per-call effort and cache
echo "fix the build" | jev-opus                   # the prompt can also come from stdin
```

This mode runs Claude Code headless through the Agent SDK and switches effort with `applyFlagSettings` from a hook that runs after every tool batch. After each prompt it prints a summary: the cost (Claude and Jev), the effort path and the cache hit rate.

| Flag | Default | Meaning |
| --- | --- | --- |
| `-w`, `--workspace <dir>` | current directory | Directory Claude works in |
| `-m`, `--model <id>` | `claude-opus-5-5` | Model to run |
| `--min <effort>` / `--max <effort>` | `low` / `high` | Effort range Jev may use; see [Effort range](#effort-range) |
| `--effort <level>` | none | Pin one level; no routing |
| `--no-jev` | off | Use local heuristics only |
| `--permission-mode <mode>` | `acceptEdits` | `default`, `acceptEdits`, `auto`, `plan`, `dontAsk` or `bypassPermissions`. In a terminal, anything not auto-allowed is asked for interactively. |
| `--yolo` | off | Same as `--permission-mode bypassPermissions` |
| `--settings <list>` | `project,local` | Claude Code settings sources to load; add `user` to load `~/.claude/settings.json` |
| `--max-turns <n>` | unlimited | Stop after `n` agent turns |
| `-v`, `--verbose` | off | Show routing reasons, every tool result and per-call cache stats |
| `--json` | off | Print the full report as JSON on stdout (decisions, effort per API call, usage); notices go to stderr |

Commands inside the interactive session:

| Command | Effect |
| --- | --- |
| `/pin <effort>` | Lock one effort level |
| `/auto` | Return to adaptive switching |
| `/bounds <min> <max>` | Change the effort range on the fly |
| `/status` | Show the current effort, range and routing mode |
| `/exit` or `/quit` | Leave the session |

Every run writes a JSONL trace to `~/.config/jev-opus/traces/`. With `-v`, the trace path is printed at the end.

### Claude Code plugin

The repository is also a Claude Code plugin marketplace. In Claude Code (CLI or desktop app):

```
/plugin marketplace add WXK-AI/jev-opus
/plugin install jev-opus@jev-opus
```

- `/jev-opus:jev <task>` hands the task to a separate Jev-steered Opus 5.5 run (`npx -y jev-opus@latest`). It reports back the result, the effort path and the cache stats. This works inside any chat, desktop app included.
- `/jev-opus:jev-route <task>` shows the effort Jev would pick, and why, without running the task.

A plugin can't retune the chat it runs in, because Claude Code hooks can't set effort and the desktop app does not let a session change its own effort. For that, use `jev-opus claude`.

### Audit history

```bash
jev-opus audit                     # list decisions, attempts, and observed output usage
jev-opus audit D-a3e014f2          # inspect one decision reference
jev-opus audit D-a3e014f2 --json   # export matching decisions and raw events
jev-opus audit --json              # export all gateway journals
jev-opus audit --holds             # only decisions where open failures kept effort from stepping down
```

Each step decision records its failure evidence:
- every open issue, with the cause code that opened it (`tool-error`, `check-summary`, `check-output`, …);
- the originating tool-use ID;
- its age in steps;
- the efforts already tried;
- what clears it: the same check passing, or the same command succeeding.

It also records whether clearing those issues would have allowed a step down. `--holds` lists just those decisions, with a summary by cause. No command or output text is stored.

Older journals have no recorded evidence. For them, holds are inferred from the saved reasons, and issues are explained from the router snapshot, with cause and tool ID unrecorded.

### Library

The package also exports its building blocks:

```ts
import { JevOpusSession, EffortRouter, JevClient, childEnv } from 'jev-opus';

const router = new EffortRouter({ jev: new JevClient(), bounds: { min: 'low', max: 'high' } });
const session = new JevOpusSession({
  router, cwd: process.cwd(), model: 'claude-opus-5-5', env: childEnv().env,
  permissionMode: 'acceptEdits', settingSources: ['project', 'local'],
});
const report = await session.send('fix the failing tests');
console.log(report.callEfforts, report.usage);
await session.close();
```

## Effort range

jev-opus only moves Claude between the levels you allow. The levels, weakest to strongest, are `low`, `medium`, `high`, `xhigh` and `max`. The default range is **`low` to `high`**, so `xhigh` and `max` are never used unless you raise the ceiling.

| Range | Good for |
| --- | --- |
| `low`…`high` (default) | Everyday coding; keeps costs in check |
| `low`…`medium` | Cheapest; simple tasks |
| `medium`…`xhigh` | Harder work; never drops to `low` |
| `low`…`max` | Everything allowed; `max` is used only for extreme, critical work or after repeated failed fixes |

**Gateway mode (`jev-opus claude`, `jev-opus gateway`).** Set the range in `~/.config/jev-opus/.env`:

```
JEV_OPUS_MIN_EFFORT=low
JEV_OPUS_MAX_EFFORT=high
```

or for a single session, before the command:

```bash
JEV_OPUS_MAX_EFFORT=max jev-opus claude
```

**Driver mode.** Use flags, or `/bounds`, `/pin` and `/auto` inside the interactive session:

```bash
jev-opus --min medium --max xhigh "fix the failing tests"   # set the range
jev-opus --effort high "…"                                  # pin one level: no adaptive switching
```

Within the range, Jev picks the starting level from the task's difficulty, raises it when checks fail, and lowers it once they pass.

## Seeing the effort change

In gateway mode, effort shows up in two places by default:

- **Status line (live).** It shows the current prompt's whole path as it happens, and resets at your next prompt:
  ```
  ◆ Jev · MEDIUM · debugging
  ◆ Jev · medium → HIGH · diagnosing
  ◆ Jev · medium → high → MEDIUM · verifying
  ```
- **Badges above Claude's text.** A badge appears on the first response of each prompt and wherever the level changed, with the reason for the change:
  ```text
  ◆ Jev · MEDIUM → HIGH · failing checks
  ◆ Jev · HIGH → MEDIUM · matching checks passed
  ```

A change can happen on a step where Claude writes no text. There, Claude Code only allows a notice at the tool call, and it adds the prefix `PreToolUse:Bash says:` itself.

Badges show the effort Jev **selected**. They don't measure how much the model actually reasoned.

Badges use [MessageDisplay](https://code.claude.com/docs/en/hooks#messagedisplay) hooks, which change only the display and never enter the stored conversation. Picking another model in `/model` turns the status line off. Switching back shows the next Jev decision, never a stale one. The display variables are listed under [Configuration](#configuration).

## Configuration

jev-opus reads settings from three places, in this order of precedence:
1. the process environment;
2. a `.env` in the package root (useful in a repo clone);
3. `~/.config/jev-opus/.env`.

Run `jev-opus init` to create the config file, or copy [`.env.example`](.env.example) there.

**Jev evaluator**

| Variable | Default | Meaning |
| --- | --- | --- |
| `JEV_API_KEY` (or `TYPESAFE_API_KEY`) | none | TypeSafe key (`apikey_…`) |
| `OPENROUTER_API_KEY` | none | OpenRouter key (`sk-or-…`). Used when `JEV_API_KEY` is unset. |
| `JEV_PROVIDER` | auto | `typesafe` or `openrouter` |
| `JEV_BASE_URL` | `https://api.typesafe.ai/v1/systemone` | TypeSafe endpoint |
| `JEV_MODEL` | `jev-latest` | TypeSafe model |
| `JEV_OPENROUTER_URL` | `https://openrouter.ai/api/alpha/decisions` | OpenRouter endpoint |
| `JEV_OPENROUTER_MODEL` | `typesafe/jev-1.13` | OpenRouter model |
| `JEV_DEADLINE_MS` | `2500` | One overall deadline per Jev decision, retries included |
| `JEV_RETRIES` | `0` | Extra attempts inside the same deadline |
| `JEV_BREAKER_THRESHOLD` | `3` | Consecutive failures before the circuit breaker opens |
| `JEV_BREAKER_COOLDOWN_MS` | `30000` | Cooldown before one recovery probe is allowed |
| `JEV_OPUS_EVALUATOR_CONTENT` | summary only | Set to `full` to send raw prompt and tool excerpts to Jev (see [privacy](#transcript-integrity-privacy-and-accounting)) |

**Model and effort**

| Variable | Default | Meaning |
| --- | --- | --- |
| `JEV_OPUS_MODEL` | `claude-opus-5-5` | Model for driver mode and `doctor` |
| `JEV_OPUS_MIN_EFFORT` / `JEV_OPUS_MAX_EFFORT` | `low` / `high` | Effort range; the only way to set it in gateway mode |

**Claude Code child process**

| Variable | Default | Meaning |
| --- | --- | --- |
| `JEV_OPUS_CLAUDE_PATH` | first new-enough `claude` on `PATH` | Claude Code binary to run |
| `JEV_OPUS_ANTHROPIC_API_KEY`, `JEV_OPUS_CLAUDE_OAUTH_TOKEN`, `JEV_OPUS_ANTHROPIC_AUTH_TOKEN` | none | Claude credential for the child (see [Credentials and isolation](#credentials-and-isolation)) |
| `JEV_OPUS_ANTHROPIC_BASE_URL` | none | API base URL for the child in driver mode. In gateway mode the gateway forwards to `JEV_GATEWAY_UPSTREAM` instead. |
| `JEV_OPUS_INHERIT_CREDENTIALS` | off | `1` allows an inherited `ANTHROPIC_API_KEY` / `CLAUDE_CODE_OAUTH_TOKEN` |
| `JEV_OPUS_CLAUDEAI_CONNECTORS` | off | `1` lets the driver-mode child load your claude.ai connectors |

**Gateway and display**

| Variable | Default | Meaning |
| --- | --- | --- |
| `JEV_GATEWAY_UPSTREAM` | `https://api.anthropic.com` | Where the gateway forwards requests |
| `JEV_GATEWAY_DEBUG` | off | `1` logs each request's model and message layout |
| `JEV_OPUS_DISPLAY` | `changes` | `changes`, `every-response` (badge every response, including tool-only steps), or `off` (no inline annotations; the status line stays) |
| `JEV_OPUS_TOOL_NOTICES` | on | `0` turns off the notices at tool calls |
| `JEV_OPUS_SHOW_DECISION_IDS` | off | `1` adds short `D-…` references to badges, matching `jev-opus audit` |
| `JEV_OPUS_NARRATION` | off | `1` asks Claude for a short line before each tool call. This adds output tokens, and Opus 5.5 often hides these lines. |
| `JEV_OPUS_NO_INLINE_EFFORT` | off | `1` turns off all badges and notices |
| `JEV_OPUS_NO_STATUSLINE` | off | `1` turns off the Jev status line |

**Paths and networking**

| Variable | Default | Meaning |
| --- | --- | --- |
| `JEV_OPUS_CONFIG_DIR` | `$XDG_CONFIG_HOME/jev-opus`, else `~/.config/jev-opus` | Config, journal, log and status directory |
| `JEV_OPUS_TRACE_DIR` | `<config dir>/traces` | Where JSONL traces are written |
| `JEV_OPUS_CONNECT_ATTEMPT_MS` | `2000` | Per-address connect timeout for outbound requests (Node's Happy Eyeballs) |
| `NO_COLOR` | unset | Disable colored terminal output |

## How the effort is chosen

One controller (`src/router/`) serves both modes. It estimates the reasoning the **next** step needs from evidence, not from the last tool's name.

**At task start,** Jev (or the local heuristics) classifies the task by type, difficulty (0 to 4) and stakes. That sets the base level:
- difficulty below 1.25 → `low`, below 2.25 → `medium`, below 3.1 → `high`, above that `xhigh`;
- chat and factual questions cap at `medium`;
- non-trivial debugging and design work starts at least at `medium`;
- high stakes add a level.

**During the task,** a reducer tracks evidence across tool calls:

- **What counts as a failure.** A tool error (non-zero exit, hook failure, interrupt) always counts, including a failed `cmp`/`diff` comparison.

  Output text counts only when the command runs a recognized check: tests, type checks, builds, linters, `make test`, `./scripts/test.sh` and similar. This catches failures that a pipeline hides, such as `npm test 2>&1 | tail`.

  Commands are classified from every simple command in the full script, including `$(…)`, `bash -c` strings and heredocs fed to a shell. Reading source, diffs or old logs never counts as a failure.

  Ambiguous evidence is marked *suspect*. That covers failure words from an ad-hoc script, or mixed output from a check plus a file read. Suspect evidence goes to the evaluator but never opens or clears an issue.
- **Unresolved failures** are tracked by a stable fingerprint. A later pass of the same command or test clears them, even when it is rerun with output plumbing such as `| tail`. A passing subset or another package cannot clear the original suite. A successful read in between does **not** clear them.
- **Recovery history.** A repeated failure goes one level above the highest effort already tried on it, up to your ceiling, so `max` is reachable when you allow it.
- **Environment blockers** (network, registry, permissions, credentials, missing commands) hold the current effort instead of raising it.
- **Lowering effort** needs positive evidence: no unresolved issues and a clearly routine next step. Without that, the level holds.
- **Anti-flapping.** After a raise, the level holds for a step. Bounds are applied **last**, so tightening them takes effect at once.

**Selective Jev.** Jev is asked at task start. On a later step, it is asked only when its answer could change the decision: a failure, a proposed downgrade, or unclear local evidence. Other steps are decided locally (shown as `local` in the log).

Jev answers are schema-validated, and a missing or malformed field keeps the local estimate. Each decision has one 2.5 s deadline (`JEV_DEADLINE_MS`), and a circuit breaker skips Jev during outages.

This is a policy, not a proven optimum. Whether it beats fixed `medium` or `high` on cost at equal quality has to be measured on real tasks; see [Compare effort modes](#compare-effort-modes) and `docs/architecture-review.md`.

## Transcript integrity, privacy and accounting

Inserted effort statements become part of the history the model has seen, so the gateway must replay them exactly on every later request:

- **Journal.** Every decision is written to an append-only journal in `~/.config/jev-opus/journal/` (owner-only files) **before** the request is forwarded. If that write fails, the request is not sent. Later records (dispatch, completion, annotations) are telemetry: if they fail to write, a visible degraded-logging notice appears, and they never block a request.
- **Eviction and restart.** After a cache eviction or a gateway restart, the conversation is rebuilt from the journal.
- **Retries.** Identical concurrent requests share one prepared decision. Each upstream dispatch gets its own attempt ID.
- **Edited history.** A request whose earlier content changed is re-routed from the common ancestor.
- **Crash safety.** A partial last line left by a crash is skipped on read and removed before the next append. Corruption anywhere else stops replay for that conversation with an explicit error, so keep the JSONL files intact when you back them up.

**Privacy.** The journal holds hashes, effort levels, routing reasons and usage numbers. It never holds prompts, tool output or credentials.

When Jev is enabled, it receives a summary made of fixed task cues, local difficulty estimates, tool names, and success or failure flags. Raw prompts, commands, assistant notes and tool results stay out of evaluator requests by default. Set `JEV_OPUS_EVALUATOR_CONTENT=full` only if you explicitly want the more detailed routing context sent to the configured TypeSafe or OpenRouter endpoint. `--no-jev` keeps all routing local.

**Accounting.** Driver-mode task costs are differences between Claude Code's cumulative session totals, subagents included. Per-call output tokens in driver mode are the SDK's streamed values and can undercount, so use task totals, or the gateway audit export for observed per-attempt usage.

Missing final usage is marked incomplete, never silently treated as zero. A response counts as completed only after protocol completion. Very large non-streaming bodies (over 1 MiB) are forwarded unchanged but marked unknown.

## Credentials and isolation

The Claude Code child process never inherits a parent session's `ANTHROPIC_*` / `CLAUDE_*` variables, or the Jev and OpenRouter API keys. That matters when jev-opus is launched from inside Claude Code: without this, it would reuse the parent's token and its pinned `CLAUDE_CODE_EFFORT_LEVEL`.

The Claude credential passed to the child is resolved as follows:
- an API key is preferred over an OAuth token, which is preferred over an auth token;
- for each, a `JEV_OPUS_*` variable (`JEV_OPUS_ANTHROPIC_API_KEY`, `JEV_OPUS_CLAUDE_OAUTH_TOKEN`, `JEV_OPUS_ANTHROPIC_AUTH_TOKEN`) wins over an `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN` written in a jev-opus `.env` file;
- the chosen value is passed to the child under Claude's standard variable name;
- with none of these set, your `claude` login is used.

A plain `ANTHROPIC_API_KEY` inherited from the launching environment is **not** used unless you set `JEV_OPUS_INHERIT_CREDENTIALS=1`. `jev-opus doctor` shows which source was picked.

In driver mode, the child also skips `~/.claude/settings.json` by default, so a proxy configured there can't redirect it, and your claude.ai connectors aren't loaded.

## Files jev-opus writes

All paths are under the config directory (`~/.config/jev-opus/` by default):

| Path | Contents |
| --- | --- |
| `.env` | Your configuration, written by `jev-opus init` (mode 0600) |
| `traces/*.jsonl` | One JSONL trace per run: decisions, API calls, results |
| `journal/*.jsonl` | Gateway decision journal, one file per conversation (hashed names, owner-only) |
| `gateway.log` | Gateway decisions and notices |
| `status/<session>.json` | Current effort path for the status line |

Nothing is pruned automatically, so delete old traces and logs when you no longer need them.

## Project structure

```
src/
  cli.ts            command-line entry point (bin: jev-opus)
  config.ts         .env loading, defaults and credential resolution
  claude/           driver mode: Agent SDK session, child environment, tool-result classification
  gateway/          gateway mode: HTTP gateway, journal, transcript rewriting, display hooks, audit
  router/           effort policy, evidence reducer, heuristics and Jev question sets
  jev/client.ts     TypeSafe / OpenRouter Jev client with deadline and circuit breaker
plugin/             Claude Code plugin (skills: jev, jev-route)
.claude-plugin/     plugin marketplace manifest
evals/run.ts        effort-mode comparison runner
tests/              node:test suite
docs/               design and review notes
dist/               compiled output (committed; CI checks it is up to date)
```

## Development

```bash
git clone https://github.com/WXK-AI/jev-opus && cd jev-opus && npm install
node src/cli.ts doctor      # runs the TypeScript directly (Node 22.18+); `npm start` does the same
npm test                    # offline tests, including a scripted fake Claude Code that fires the real hooks
npm run typecheck && npm run build
npm run validate:plugin     # needs the claude CLI
```

`dist/` is committed. CI rebuilds it and fails if it differs, so run `npm run build` and commit the result with your changes.

### Compare effort modes

`evals/run.ts` runs each task in a fresh Git worktree at a pinned commit. It compares fixed `medium`, fixed `high`, local adaptive routing (`heuristic`) and Jev routing (`jev`), then runs the same independent verification commands for each result. Each trial records task success, total agent and evaluator cost, and elapsed time in JSONL. It makes paid Claude calls, and `jev` mode needs a configured Jev key.

Create a manifest with representative tasks. For a credible quality comparison, make `verify` call acceptance tests kept outside the target worktree, so the agent cannot change their expected results. A repository's own `npm test` is useful as a smoke check but is not sufficient on its own.

```json
{
  "trials": 3,
  "maxTurns": 20,
  "tasks": [{
    "id": "date-parser-regression",
    "repository": "/absolute/path/to/date-library",
    "ref": "the-same-base-commit-for-every-mode",
    "prompt": "Fix the date parser regression described in issue 123",
    "setup": ["npm ci"],
    "verify": ["/absolute/path/to/independent-checks.sh"]
  }]
}
```

Optional manifest fields are `modes` (a subset of `medium`, `high`, `heuristic`, `jev`) and `timeoutMs` (default 30 minutes per command).

```bash
node evals/run.ts manifest.json results.jsonl --dry-run   # check the task count and pinned commits
node evals/run.ts manifest.json results.jsonl             # run
```

The runner rotates mode order across trials and writes results after every run. Failed or missing usage counts as incomplete coverage, not zero cost. Review the individual records as well as the summary: a small sample is useful for finding failures, not for proving a savings rate.

### Releasing

1. Bump `version` in `package.json` and `plugin/.claude-plugin/plugin.json`, run `npm run build`, then commit and push.
2. Run `npm publish --access public`; npm asks for two-factor approval in the browser.
3. Once npm shows the version, push a matching tag: `git tag vX.Y.Z && git push origin vX.Y.Z`.

The release workflow (`.github/workflows/release.yml`) runs the tests, checks that the tag matches `package.json`, skips publishing when the version is already on npm, and creates the GitHub release. With npm trusted publishing configured for `release.yml`, you can drop step 2: the workflow then publishes itself, with provenance.

## Acknowledgements

Inspired by [miuuyy/Astra-Ares](https://github.com/miuuyy/Astra-Ares), which brings Jev-chosen reasoning effort to Codex through a patched Codex build. jev-opus gets the same model-picker experience in Claude Code without patching it, through the supported gateway setup.

## License

[MIT](LICENSE) © WXK-AI. Not affiliated with Anthropic, TypeSafe, or Astra-Ares.
