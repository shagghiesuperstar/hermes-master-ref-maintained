# CHANGELOG 2026-12-06: MCP restructured into a package, the CLI surface collapses, schema v34→v35, and the in-tree MCP catalog is deleted

> Historical snapshot, not current truth. See [Hermes_Architecture.md](./Hermes_Architecture.md) for the reference body — but note that the sections it describes for **MCP**, **tools**, **CLI**, **session storage**, and **config** are **superseded by this changelog** (see §3).
>
> Scope: documentation only. Nothing was installed or executed against upstream code; no Hermes Agent runtime behavior was tested. Verification consisted of reading the upstream source at the commit named below, the official documentation, and the local checkout. No database was opened or migrated.

**This pass is changelog-as-scaffolding, not a re-compile.** The operator directive for this run was *lightweight local model only*, and the delta is 5,099 commits. Per the decision tree in `SKILL.md`, a delta over 500 commits with an operator "lightweight" directive defaults to changelog-as-scaffolding: **the main reference body was NOT edited.** The scaffold below is what the next full re-compile consumes.

---

## Anchors

| Fact | Value |
|---|---|
| Date | 2026-12-06 (Sunday) |
| Local Hermes | **v0.23.6** (2026.9.24) · local commit `a6d60eda2aa6d0bf59189a79647ca8e35600a141` (2026-12-01) |
| Local checkout path | `<hermes-agent-checkout>` (detached HEAD at `a6d60eda2aa6`) |
| Local install behind upstream | **3,116 commits** (normal — the local checkout trails `main`) |
| Upstream repository | NousResearch/hermes-agent, `main` |
| Upstream HEAD at this pass | `7e39facb66f32a81d68f943ab3c033ee5f9909de` (2026-12-06 22:43 +0530) — *"perf(state): build session row dicts in one pass"* |
| Prior review anchor | `4b8866474cc77db7ae114af514ef0f7bf4fac236` (2026-11-29 05:53 -0800) |
| Delta since that anchor | **5,099 commits** (389 feat, 2,634 fix, 228 refactor, 529 chore, 446 test, 105 merge, 768 other) |
| Review-anchor age | 7 days |
| Body age (body's own last sync) | **28 days** (rebuilt 2026-11-06, delta-applied 2026-11-08) |
| Latest upstream release | **v0.23.6** (2026-12-01). v0.23.4 (11-23), v0.23.5 (11-27), v0.23.6 (12-01) all landed inside this window. v0.23.3 (11-20) preceded it. |
| Official docs | <https://hermes-agent.nousresearch.com/docs/> — `user-guide/features/mcp` and the docs index re-read 2026-12-06 |
| SCHEMA_VERSION | **35** (was 33) — **two** bumps in this window |
| FTS_STORAGE_VERSION | **3** (unchanged) |
| `_config_version` | **57** (was 55) — **two** migrations in this window |

> **Anchor-hygiene note for the next pass.** `refs/tags/origin/main` is a stale *tag* (`2bd378ed1b8d`) that shadows the remote-tracking branch. `git rev-parse origin/main` is therefore **ambiguous** and silently resolves to the tag — it returned a **zero** commit delta and a false "no drift" conclusion on the first probe of this pass. Always use `git rev-parse refs/remotes/origin/main` (or `FETCH_HEAD` immediately after `git fetch origin main`). This is the second consecutive pass to hit it; the runbook already documents the fix at §1/§3b.

---

## 1. THE material change: the MCP subsystem is rebuilt as a package, and its CLI is cut down

**This is the change that invalidates the MCP and tools sections of the main reference body.**

In a single day (2026-12-04), upstream collapsed the MCP client from **28 flat `tools/mcp_*.py` modules** into a **`tools/mcp/` package of 16 modules** with a `tools/mcp/auth/` sub-package, and replaced the MCP CLI's verb surface. The body still describes the flat layout.

### 1a. The new package layout (verified at upstream HEAD)

```
tools/mcp/
  __init__.py
  auth/            # __init__, coordinator, flows, storage
  connection.py    elicitation.py   errors.py   events.py
  handlers.py      manager.py       models.py   policy.py
  runtime.py       schema.py        transport.py
```

The five refactor commits that produced it, all on 2026-12-04:

| SHA | Commit |
|---|---|
| `e4a266ea37` | refactor(mcp): add frozen domain models, per-profile MCPManager, parallel parked wake, fold node_abi into errors |
| `61765a9684` | refactor(mcp): replace 20 client.py globals with typed MCPRuntimeStore, delete 7 legacy modules (23→16) |
| `b0f050c201` | refactor(mcp): collapse auth (7→4), elicitation+sampling→elicitation, fold osv_check and liveness |
| `3cb4a70d29` | refactor(mcp): de-mixin server/OAuth core, drop SDK 1.x shims, and fix mTLS custom-CA SSLContext |
| `1810da757a` | refactor(mcp): unify auth under tools/mcp/auth, collapse state+runtime into 2 modules, delete 7 legacy modules, migrate all callers |

**Four legacy flat modules survive at HEAD as generated compatibility shims** (34 lines each, produced by `scripts/move/generate_shims.py`, header *"do not edit"*):

| Shim | Moved to |
|---|---|
| `tools/mcp_elicitation_form.py` | `tools.mcp.elicitation` |
| `tools/mcp_oauth.py` | `tools.mcp.auth.flows` |
| `tools/mcp_tool_agent.py` | `agent.tool_snapshot` |
| `tools/mcp_tool_discovery.py` | `tools.mcp.manager` |

The body's §11 / §16 claims — *"The MCP client is split across `tools/mcp_tool*.py` (config, discovery, registration, schema conversion, transport, handlers, sampling, costs, events, health, lifecycle) … The older single-file `tools/mcp_tool.py` is the facade"* — are now **wrong**: 24 of the 28 flat modules are gone, and the facade's discovery entry point moved to `tools/mcp/manager.py`.

### 1b. The MCP CLI surface collapses

`04cd5a8fd3` — *"feat(mcp): simplify hermes mcp CLI (6 verbs + get/logout/--json), kill --connect-timeout, switch reload.mcp to diff reconcile"*.

Registered `hermes mcp` argparse choices at HEAD:

| Before (prior anchor) | After (HEAD) |
|---|---|
| add, remove, list, test, configure, picker, catalog, install, login, reauth | add, remove, list, **get**, test, configure, login, logout, **enable**, **disable** |

- **`get` is new** (`hermes mcp get <name> [--json] [--probe]`); `test` is now documented as an alias for `get --probe`.
- **`logout` is new** — clears stored OAuth tokens *without* removing the config entry.
- **`enable` / `disable` are new** — a unified toggle covering both configured *and plugin* MCP servers.
- **`--connect-timeout` is gone** from the CLI. The config key `connect_timeout` still exists and is still read (`hermes_cli/mcp_config.py:443`, default 30s) — only the *flag* was killed.
- **`/reload mcp` switched to diff-reconcile** rather than a full reload.

### 1c. The in-tree MCP catalog is deleted (breaking change)

`a789234d31` — *"refactor!: delete the in-tree MCP catalog (#148223)"*, 2026-12-03. This is the single highest-impact removal in the window:

- `optional-mcps/` — **66 manifests deleted** (verified: 66 → 0 at HEAD).
- `hermes_cli/mcp_catalog.py` — **851 lines deleted.**
- `hermes_cli/mcp_picker.py` — **221 lines deleted** (a *different*, smaller `mcp_picker.py` was re-added later on 2026-12-04 by `2efc04f398` for the interactive `/mcp` picker; that is the file present at HEAD).
- Also removed: `get_optional_mcps_dir` / `HERMES_OPTIONAL_MCPS` (a **config write denylist** entry), the nix bundled-mcps check, the shared-metrics catalog loader, `CODEOWNERS` rows, and the classify-changes cases.

**Migration behavior.** The upstream docs carry an explicit note, added by `1af31ca2cb` and present in both the live page and the upstream `website/docs/user-guide/features/mcp.md`:

> "The MCP catalog was removed. Earlier releases shipped a catalog of reviewed MCP servers, installed with `hermes mcp install <name>`. Servers you installed that way are ordinary `mcp_servers` entries in `config.yaml` and keep working unchanged. `hermes mcp install`, `hermes mcp catalog` and `hermes mcp picker` now only print the `hermes mcp add` command to use instead."

**Verified nuance:** the print-only stub behavior was the *intermediate* state (the stub argparse entries — literally `help="Removed; use \`hermes mcp add\`"` — are visible in the diff of `04cd5a8fd3`, and `tests/hermes_cli/test_mcp_catalog_removed.py` asserted them). By HEAD the three verbs are **not registered at all**: `git show <HEAD>:hermes_cli/subcommands/mcp.py` registers only the ten choices in the table above, and `hermes_cli/mcp_config.py:1603`'s dispatcher map contains no `install`/`catalog`/`picker` key. So at HEAD the verbs are gone rather than stubbed. The upstream docs sentence is slightly stale relative to HEAD — worth a note in the next re-compile, not a defect.

MCP install metrics now name every server *custom* rather than catalog-sourced.

### 1d. Fail-closed MCP call policy extracted

`60c82ecbb0` — *"feat(mcp): flip auto protocol to SDK v2 server/discover-first with 2026-07-28 404 handling, extract fail-closed policy.py, warn on deprecated timing knobs, diff-reconcile CLI reload"*.

`tools/mcp/policy.py` (296 lines, new) now owns trust gating, approval formatting, retry safety and a circuit breaker, with a `RetrySafety` enum (`PRE_DISPATCH`, `SAFE_READ_ONLY`, `UNSAFE_NO_REPLAY`). The auto protocol now negotiates **SDK v2 server/discover-first** and handles a **2026-07-28 404** during negotiation. `tools/mcp/handlers.py` shrank by ~300 lines as the policy moved out.

---

## 2. Schema and config version trajectory

### 2a. `SCHEMA_VERSION` 33 → 35 (two bumps)

Read directly from the constant, per the runbook's §1c probe — never inferred from commit messages:

```bash
$ git show refs/remotes/origin/main:persistence/sqlite/_schema_ddl.py | grep -E '^(SCHEMA_VERSION|FTS_STORAGE_VERSION)'
SCHEMA_VERSION = 35
FTS_STORAGE_VERSION = 3
```

| Version | First commit at that value | Subject |
|---|---|---|
| 34 | `1af31ca2cb` (2026-12-03) | fix(gateway): undo the gateway's config write when the move's own write changed nothing |
| 35 | `2af1ff268e` (2026-12-04) | fix(delegation): a continued subagent keeps its own turn lease after its chat compacts |

Both bumps are **delegation/turn-lease** related. v35 fixes a case where a compaction moved a chat to a new session id, and `delegate_task(action='continue')` rebuilt the finished child with that new id as its `_delegate_from` marker — so every reader binding the marker to `parent_session_id` mistook the subagent row for the chat's own compression continuation. v35 was refined three times in the same window (`da943a6378`, `15b0786ecf`, `aadbd976e1`), each narrowing the re-bind rule.

`FTS_STORAGE_VERSION` stays **3**.

### 2b. `_config_version` 55 → 57 (two migrations)

Read from `hermes_cli/config_defaults.py:2663` (`"_config_version": 57`).

| Version | Migration | What it does |
|---|---|---|
| 56 | `_migrate_to_56` (`hermes_cli/config_migrations.py:836`) | The default MoA preset's Codex advisor was `gpt-5.5`, which Codex with ChatGPT sign-in retired on 2026-10-14. Moves it to OpenAI's named replacement. `56` is also in `LEGACY_KEY_STEPS`. |
| 57 | `_rewrite_stale_default` (`:1050`) | `delegation.max_iterations` 250 → unset (unlimited, like `agent.max_turns`). 250 truncated long delegated work mid-task. **A value the user picked themselves is kept.** |

> **Impact on a profile whose config predates v57:** `config.yaml` files stamped at `_config_version: 56` need the v57 step on the next update. That step only rewrites the *stale default* of exactly 250 — a profile that set `delegation.max_iterations` to its own value keeps it, and no action is needed.

### 2c. `LEFT_CORE` row count is unchanged

`hermes_cli/left_core_migration/rows.py` holds **17** `LeftCoreFeature(` rows at HEAD — **the same count as the prior anchor**. The 16-row wave reported in the 2026-11-29 pass (which counted `left_at=` occurrences, i.e. only rows carrying a migration version) is the same set; the count of rows *with* a `left_at` is 4 (Camofox at 52; DingTalk, WeCom and a fourth at 55). `rows.py` is 330 lines at both anchors — unchanged. The left-core wave itself is **not** what moved this window.

---

## 3. Corrections to the main reference body (action items for the next re-compile)

**The body was NOT edited this pass.** These are the specific claims that are now wrong or stale, each with the corrected value.

| Body location | Body says | Upstream at `7e39facb66` says |
|---|---|---|
| §11 / §13 / §16 (MCP layout) | MCP client split across `tools/mcp_tool*.py` (12 named modules) + `tools/mcp_oauth*.py` + `tools/mcp_schema_cache.py`; `tools/mcp_tool.py` is the facade; discovery via `tools.mcp_tool_discovery.discover_mcp_tools()` | **`tools/mcp/` package, 16 modules + `auth/` sub-package.** 24 of the 28 flat modules deleted. Four shims remain (`mcp_elicitation_form`, `mcp_oauth`, `mcp_tool_agent`, `mcp_tool_discovery`). Discovery moved to `tools.mcp.manager`. |
| §10 (tools runtime) | `model_tools.py` = "Tool discovery, schema collection, dispatch" / "Tool schema collection and `handle_function_call()`" | `c81362cc59` split it: **`tools/schemas.py`** (the tool list, cache, per-session description rewrites, strict-backend clean-up, Tool Search deferral) and **`tools/calls.py`** (one model tool call end-to-end: arg repair → hooks/middleware → approval ids → handler → result transform). `model_tools.py` still exists as the facade. |
| §15 version scoping note | "`SCHEMA_VERSION` in `hermes_state_common.py` at this commit is **33**" | **35** at HEAD — and the file is `persistence/sqlite/_schema_ddl.py` (unchanged from the 2026-11-29 correction). `FTS_STORAGE_VERSION` still **3**. |
| §3 config snippet comment | "`_config_version` is managed by Hermes (52 at this commit)" | **57** at HEAD (55 at the prior anchor, 53 at the 2026-11-06 anchor). Add migrations 56 (MoA Codex advisor → replacement) and 57 (`delegation.max_iterations` 250 → unset). |
| §24 (slash commands) | (core list) | `/mcp` gains a **minimal interactive picker** (`2efc04f398`) with unified plugin-MCP enable/disable. |
| §17 (providers) | Codex fallback lists `gpt-5.5` / `gpt-5.3-codex-spark` / `gpt-5.4` | **All four retired.** OpenAI retired `gpt-5.5` (2026-10-14), `gpt-5.3-codex-spark` (2026-09-14) and `gpt-5.4`/`gpt-5.4-mini` (2026-08-31) from Codex with ChatGPT sign-in; the backend answers HTTP 400. Hermes now stops offering them and warns when one is configured. |
| §23 (CLI) | (no note) | `hermes dashboard` and `hermes serve` are **deprecated** (print-only notices to stderr, terminal-only, no behavior change). `dashboard.sessions` now defaults to **`gateway`** (standalone serve/dashboard pipes `/api/ws` to the gateway); `dashboard.sessions: legacy` keeps the in-process dispatcher. |
| §11 (toolsets) | (no note) | The `patch` tool **dropped `mode`** — the edit shape is inferred from the arguments (non-empty patch body → V4A; `path`/`old_string` → find-and-replace). `mode` only breaks a tie and is no longer advertised. |

---

## 4. Architecture area buckets

### Configuration & provider routing
- `_config_version` 55 → **57** (§2b). `hermes_cli/config_defaults.py` was split into a package: `config_defaults.py`, `config_defaults_auxiliary.py`, `config_defaults_env.py`, `config_defaults_voice.py`.
- `hermes_cli/config_version_stamp.py` (new) centralizes the raw on-disk `_config_version` read.
- `1233ebbcab` fix(config): runs that ignore `config.yaml` leave boot migrations owed and never offer setup (plan C1.2, CFG-03).

### Schema versions & state.db migrations
- `SCHEMA_VERSION` 33 → **35** (§2a). `persistence/` grew 169 → **175** files. `persistence/sqlite/_schema_ddl.py` remains the constant home.
- `6b0be23690` fix(state): move the backfill markers into a `_data_migrations` package; pin the same-open retry.
- `7f1ec911fb` perf(persistence): the chain step queries the schema only when an old store lacks the column.
- `0f2710582f` / `15eca1a526`: the continuation-child rule now lives in `_schema_ddl` (both refactors of the same move).

### MCP
- See §1 — this is where the window's weight is. Package restructure (§1a), CLI collapse (§1b), catalog deletion (§1c), fail-closed policy extraction (§1d).
- `d545fe9960` fix(mcp): sign in to MCP servers that never challenge, and accept monday's origin `iss`.
- `ee792c72ce` fix(gateway): keep MCP server names out of a group chat's tool record.
- `8ba51b292d` fix(mcp): migrate plugin/turn/compat/docs refs to `MCPRuntimeStore` and tighten store annotations.
- `57727657c7` refactor(mcp): fold `schema_cache` into `schema`, diff transport identity in reconcile, drop global discovery lock path, use system-reminder notices.

### Plugins
- **221 new catalog entries** in the window: `plugin-catalog/*.yaml` 2,696 → **2,917** (verified by tree diff).
- `699a662228` feat(plugins): host-side callables cross to hosted providers as callable refs — with `plugins.isolation: host`, a callable kwarg (`notice_callback`) reached the hosted provider as an Opaque placeholder, so a provider following the memory-provider contract raised a TypeError reporting out-of-credits. `obj_invoke` now registers host-side callables.
- `ca6c4aaa67` feat(plugins): publish **webhook delivery, cron scheduling policy and platform reconcile seams** — `plugin_session.webhook_delivery_platforms()` / `ctx.webhook_delivery_platforms()`.
- `ad3c2b0d14` feat(plugins): host side-thread plugins on the published plugin API.
- `03c77e22ec` feat(plugins): publish `load_root_config` for reading the root home's config.
- `c1abf8480b` feat(capabilities): open on Plugins and list it first.

### Tools
- `c81362cc59` refactor(tools): the tool list and one tool call become **`tools/schemas.py`** and **`tools/calls.py`**.
- `88a0d6fc06` feat(patch): pick the edit shape from the arguments, drop `mode`. `patch_parser.patch_shape` reads the call's arguments; a non-empty patch body is V4A, `path` or `old_string` is find-and-replace. The handler, ACP edit approval, parallel path reservation, compression summary and metrics all ask `patch_shape` instead of reading `mode`. Closes #156764.
- `1a5f5ec638` feat(lsp): Python and TypeScript edits checked by `ty` and `tsrs`, with fallback to pyright/tsserver (#162852).
- `26287b320a` / `f2c36b5002` feat(code-health): HX018 ratchet — keeps `utils/` free of product code; a new import inside a function under `tools/` fails the ratchet.

### Providers / Auth
- `af7c3a0779` fix(codex): stop offering retired Codex models and warn when one is configured — `gpt-5.5`, `gpt-5.3-codex-spark`, `gpt-5.4`, `gpt-5.4-mini`. Hermes had been synthesizing `gpt-5.5` and Spark from `gpt-5.4` templates and re-offering them from a stale `~/.codex` cache.
- `2f40eb90a2` fix(codex): keep a retired saved model out of the `/model` picker; match `openai:` prefixes.
- `5cbf8f64ee` fix(moa): the default MoA preset's Codex advisor no longer points at retired `gpt-5.5` — every out-of-box MoA fan-out had been losing that advisor.
- `173fd305c8` fix(agent): OpenRouter-relayed key rejections keep the key; native Gemini list-body 400s rotate.
- `1ca3abd431` feat(credential-pool): **agent-CLI providers can pool several logins per profile.** A model-provider plugin with `auth_type: external_process` (e.g. a Claude Subscription DirectSDK plugin) keeps its login outside Hermes, so a profile could hold only one. Pool rows half-worked: the main runtime came from the generic pool rung and dropped the launch command/args (a background review read `rt["command"]` and raised `KeyError`), the auxiliary client got the placeholder key, and a DEAD row printed as healthy in `hermes auth list`. New public `agent.credential_pool_plugin.external_process_pool_key`.

### Models
- `b7585134bc` feat(models): **default MiniMax catalogs to MiniMax-M3.1-Flash only** — `minimax`, `minimax-cn`, `minimax-oauth` resolve to it; MiniMax-M3 and the M2 series are dropped from those curated lists.
- `e2a279fee2` feat(models): **add MiniMax-M4** to the MiniMax catalogs (1M context, always thinks → the OpenAI-compatible route never sends thinking disabled for it).
- `e708e839a4` feat(models): add MiniMax-M3.1-Flash to the minimax catalogs.
- `af7f034aad` / `3721fcf998`: `-900k` opt-in for GPT-6.2 Sol and Astra on Codex, and for gpt-6.1-terra.
- `e9311c1def` fix(models): give gpt-6.1-terra a Codex offline window. `ad1be9603e` fix(codex): fall back to GPT-6.1 Sol's 500K subscription window.
- `ba57d4fa61` feat(models): cost multipliers vs a base model in window-plan pickers.
- `5387b48772` feat(models): add `amazon/ergo-1.0` to the OpenRouter and Nous Portal catalogs.

### Memory providers
- `c0eb5082bf` feat(memory): **pass `notice_callback` to memory providers on every platform.** `warning_callback`/`status_callback` were CLI-only, so a provider that paused (out of credits, rejected credential) could only reach the user off-CLI if the model relayed the warning. `initialize()` now always passes the agent's `AgentNotice` emit channel, late-bound, so gateway/Desktop/TUI turns surface it and unwired sinks no-op.

### Delegation
- `2af1ff268e` + three follow-ups: the v35 continued-subagent turn-lease fix (§2a).
- `1af31ca2cb` (also the v34 bump): gateway config-write undo.

### Gateway
- `196316e1ad` feat(gateway): keep a group chat member's finished tool calls in the room log.
- `c8e16b4d52` fix(gateway): only new input releases a Stop's hold; Resume always runs the held queue.
- `176cdc8021` fix(gateway): rebuild a platform's adapter when the plugin that owns it changes.
- `30cd82e62d` / `53c4361cff` fix(gateway): wake an orphaned CLI loop under its chat's own routing key; fire a CLI-set `/loop` after its CLI is gone.
- `b7cdd7ede0` fix(gateway): one host-wide rebuild lock per worktree, shared by the gateway and CLI resume.
- `d3d6e6045c` feat(gateway,web): structured backend update active-work wait, cancel, and force endpoints.
- `e0316caefc` feat(gateway): warn home channels before a Nous Portal sign-in expires.

### CLI
- `0bcab1caa6` feat(cli): **print-only deprecation notices for `hermes dashboard` and `hermes serve`** — `DASHBOARD_DEPRECATION` / `SERVE_DEPRECATION` constants in `hermes_cli/subcommands/dashboard.py`, used as the `--help` epilog and one stderr line. Printed only when stderr is a terminal and never by Desktop's own backend, so piped output (whose first line is the ready/port-in-use sentinel) is byte-identical.
- `3f6148f45c` / `99fa22df1f` / `f19b33f743` / `e33ac0a056` / `6ac78ed62a` feat(serve): standalone serve/dashboard chats now run **in the gateway by default** (`dashboard.sessions: gateway`); `/api/ws` sockets relay to the gateway (off by default), old request shapes are fixed up, and the relayed gateway stays up and names why it is unreachable.
- `0bcab1caa6` also adds a `DEPRECATED / NO-OP` flag (formerly bypassed auth on a non-loopback interface).
- `2776d1c59` fix(cli): deprecation notice after the ready line; no promised move.

### Cron
- `07846ca542` fix(cron): a run started from a chat keeps that chat's approvals and its own directory.
- `41dbbebbcb` feat(cron): serve each blueprint's default-filled job spec as its prefill.
- `7958eb8589` fix(cron): bind the profile secret scope for receipt recovery delivery (#151918).
- `9359542681` fix(cron): verify Chronos fire tokens against the instance's launch-home settings under multiplexed profiles.
- `4a0894239d` / `cd2bed2472` / `60964d135c` / `b73180a06d` fix(cron): base-URL guard correctness — an exact configured endpoint beats an earlier entry's loopback alias, an accepted loopback alias is sent to the configured endpoint, a loopback alias must take the same proxy path as the configured URL, and `localhost`/`127.0.0.1`/`::1` count as one host.
- `be140eda91` fix(cron): do not retry cron-run-now after a connected control socket times out.

### Approvals & security
- `fad6f21d7c` docs(security): **`force=True` skips the prompt, not the floor** (#157918).
- `be00a2325f` docs(approval): **stacked approval contexts block on any deny** (#156677); `8e1f04b34f` the single-query branch keeps a log line, not a fail-closed escape; `07877ee544` pins the file-write gate under stacked `-q approve` and cron deny.
- `67ebeaa644` fix(plugins): avoid hydrating secrets, catch backend errors, probe target host gateway.
- `9058380185` fix(webapp): anchor SSH and `/api` query redaction scans to prevent quadratic stalls — plus a five-commit browser-log redaction cluster (`2c549d2585`, `68cffd4457`, `8976e8aaab`, `4c339a02b6`, `7d647e406e`).

### Platform adapters
- `fad4a25606` feat(matrix): **opt-in catch-up of messages sent while the gateway was down** (new `plugins/platforms/matrix/catch_up.py`, 106 lines).
- `13d065b107` feat(whatsapp): pin the WhatsApp Web build in `config.yaml`; back off on 405. Previously the bridge reconnected every 3 s forever with no word on which build it sent.
- `d3be551bb8` feat(bot-mode): edit local members of hosted group chats.

### Webapp
- `9d71fb5035` feat(webapp): capture redacted browser client logs for Send Diagnostics.
- `416fe74b83` feat(webapp): browser session pop-outs for relayed gateways.
- `d381136d7c` feat(webapp): scoped ticket auth for browser plugin websockets.
- `3b3ac98cbb` feat(webapp): `/api/fs/stat` endpoint for preview file change detection.

### Reverts (7 in the window)
- `fbf0ad18aa` revert(matrix): drop the reconnect outage-window delivery, keep the startup-skip warning.
- `74da331618` revert(gateway): resume, suspend and yolo flag saves hold the session store lock again.
- `5b0d40a2fa` Revert "fix(docker): heal every root-written PM root on boot, not only cache/uv".
- `8a1311c4df` Revert "fix(desktop): a Capabilities link naming an agent that is not there opens on the active agent".
- `4e723394f5` Revert "feat(desktop): an agent's Screen docks in the redesign's tool panel, with a tile on the tool rail".
- `1f2bd54288` Revert "fix(desktop): a hidden Screen gives its room back to the chat in the redesign".
- `06905adfca` fix(docker): the boot re-seed never reverts a token rotation and leaves no new file behind (revert-adjacent; counted for completeness).

### Desktop / TUI
By far the largest commit cluster — **871 `fix(desktop)` + 142 `feat(desktop)` + 81 `test(desktop)` + 72 `refactor(desktop)` + 26 `perf(desktop)` + 39 `docs(desktop)`** ≈ 1,231 commits, ~24% of the window. The redesign work dominates the commit volume. Specific non-cosmetic items: `4d7225ce74` feat(tui_gateway): profile-fenced live child tasks on `subagent.roster`; `c1abf8480b` capabilities open on Plugins. Most of the rest is Desktop UI churn that does not touch the architecture the reference body documents.

### Windows / releases
- `532c521a51` feat(bundles): emit signed single-arch Windows `.msixbundle` downloads; `c58c0e09b3` promotes the uap13-verified single-arch bundle as the primary stable Windows download; `7b130bc736` gates the primary aliases on reviewed VM proofs.
- `b23d963831` / `be93c8c121` feat(windows/platform): resolve a Store install's app execution alias; tell whether a path lies inside an installed Windows package.

---

## 5. A local checkout versus upstream

Recorded so a future reviewer can tell which parts of §1 are already live on a given machine. The checkout observed for this pass:

| Artifact | That checkout | Upstream HEAD |
|---|---|---|
| Hermes version | v0.23.6 (`a6d60eda2aa6`, 2026-12-01) | `7e39facb66f` (2026-12-06) |
| Commits behind | 3,116 | — |
| `_config_version` | **56** | **57** (the v57 step rewrites only the stale default of exactly 250; a profile that set `delegation.max_iterations` to its own value keeps it) |
| `tools/mcp/` package | absent | 16 modules + `auth/` |
| `tools/schemas.py` / `tools/calls.py` | absent | present |
| `tools/mcp_*.py` flat modules | 28 | 4 shims + `tools/mcp/` package |
| `optional-mcps/` | present (66) | **deleted** (0) |
| `plugin-catalog/*.yaml` | — | 2,917 (2,696 at the prior anchor) |

**The catalog deletion is a breaking change for anyone who installed a server from the bundled catalog** — but it only affects servers that were installed *from that catalog*. Servers already present in a profile's `config.yaml` as ordinary `mcp_servers` entries keep loading unchanged, and a profile whose entries were all added by hand needs no migration at all.

**A checkout close enough to upstream may already carry most of §1** — a tree that already has `tools/schemas.py` and `tools/calls.py` is past the tools split even while trailing on commit count. The `tools/mcp/` package and the `optional-mcps/` removal are the parts that checkout had **not** picked up.

---

## 6. Known limitations of this pass

1. **The main reference body was not re-compiled.** 5,099 commits in one week exceeds what one lightweight pass can re-derive. §3 is the scaffold for the next full re-compile; the body is **28 days** stale as of its own delta-apply date.
2. **The docs site was sampled, not exhaustively read.** `user-guide/features/mcp` was fetched in full (58,428 chars; head + tail read) plus the docs index. The rest of `website/docs/` was enumerated by name via commit messages, not read line by line.
3. **No Hermes runtime behavior was exercised.** No command was run against upstream code; the local install was not updated and no database was opened. The MCP CLI verb table in §1b was read from source, not executed.
4. **Commit messages were spot-verified for the top ~30 items** via `git show --stat` / `git show`. The remaining ~5,000 commits were triaged by type and scope prefix. The feat inventory in §4 is therefore **curated**, not exhaustive.
5. **The local install was not updated.** This pass is documentation-only; `hermes update` was not run and the local checkout was not moved. The 3,116-commit gap remains.
6. **The `refs/tags/origin/main` shadowing bug is documented but not fixed.** It is a local repo artifact, not an upstream defect, and fixing it mutates local git state the operator may want to keep as-is. It cost this pass one wasted probe.

---

## 7. Action items for the next full reference re-compile

1. **Rewrite the MCP subsections (§11 / §13 / §16) around the `tools/mcp/` package.** New sub-sections: the 16-module package and `auth/` sub-package; the four generated compatibility shims and their move targets; `tools/mcp/policy.py` and the fail-closed call policy (`RetrySafety`); `MCPRuntimeStore` replacing the 20 client.py globals; the SDK v2 server/discover-first negotiation and the 2026-07-28 404 handling; per-profile `MCPManager` and parallel parked wake.
2. **Add the MCP catalog removal (§1c) to §11, §16 and §23.** The `a789234d31` breaking change, the 66 deleted `optional-mcps/` manifests, `HERMES_OPTIONAL_MCPS` as a config write denylist entry, and the migration rule (installed servers keep working as ordinary `mcp_servers` entries). Note that upstream's docs sentence describing the three verbs as "print-only" is accurate for the intermediate state but the verbs are **absent** at HEAD — record the actual HEAD behavior.
3. **Update the tools section (§10) for the `tools/schemas.py` / `tools/calls.py` split.** `model_tools.py` survives as the facade; the tool-list construction and the single-tool-call pipeline now live in their own modules.
4. **Fix the `SCHEMA_VERSION` figure (33 → 35) in §15** and record both bump commits and what each fixes (v34 gateway config-write undo; v35 continued-subagent turn lease, with its three refinements).
5. **Fix the `_config_version` figure (52 → 57) in §3** and add migrations 56 (MoA Codex advisor) and 57 (`delegation.max_iterations` 250 → unset, user-set values kept).
6. **Update §17 (Provider Runtime Resolution) for the Codex retirements.** `gpt-5.5`, `gpt-5.3-codex-spark`, `gpt-5.4`, `gpt-5.4-mini` all retired from Codex with ChatGPT sign-in (HTTP 400); Hermes stops offering them and warns when configured. Include the retired-model exclusion from the `/model` picker.
7. **Update §23 (CLI) for the `hermes dashboard` / `hermes serve` deprecations** and for `dashboard.sessions: gateway` becoming the default. Record the print-only, terminal-only nature of the notices.
8. **Update §24 (Slash Commands) for the `/mcp` interactive picker** and the unified plugin-MCP enable/disable.
9. **Update §11 for the `patch` tool's dropped `mode`** — the edit shape is inferred from the arguments, `mode` only breaks a tie.
10. **Add the credential-pool change (§4, Providers/Auth) to the memory/credential section** — agent-CLI providers pooling several logins per profile, and the new `agent.credential_pool_plugin.external_process_pool_key` public API.
11. **Add the memory-provider `notice_callback` change** — now passed on every platform, not CLI-only.
12. **Re-pin source links section-scoped.** Sections touched by MCP (§11, §13, §16), tools (§10), session storage (§15), config (§3), providers (§17) and CLI (§23) should re-pin to `7e39facb66f`; untouched sections keep their existing anchors. **Do not** re-pin the whole document — that would claim a commit verified claims it never checked.
13. **Carry forward the 2026-11-29 pass's outstanding items 1–11** (storage-interface rewrite of §15, `persistence/` in §2/§26, the left-core wave in §11/§20/§25, the caching rewrite in §14, the Gemini Interactions default in §17, the Feishu toolset removal in §10/§11, the `/mute` toggle in §24, and the new CLI surface including `hermes fallback check` / `hermes plugins config` / `hermes gateway tickets` / `hermes gateway migrate --backends` / `hermes import --keep-host` / `cron.plugin_api`).
14. **Add a "Reverts" convention note** — the window's 7 reverts are concentrated in Desktop redesign churn and one gateway lock regression; the next pass should record reverts by PR number as the protocol requires.

---

## Source URLs

- Docs: <https://hermes-agent.nousresearch.com/docs/>
- MCP feature page (live, read 2026-12-06): <https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp>
- Upstream repo: <https://github.com/NousResearch/hermes-agent>
- Upstream commit observed: `7e39facb66f32a81d68f943ab3c033ee5f9909de`
- Prior anchor: `4b8866474cc77db7ae114af514ef0f7bf4fac236`
- Catalog-removal PR: #148223 (`a789234d31`)
- Patch-mode PR: #156764 (`88a0d6fc06`)
- Force-floor PR: #157918; stacked-deny PR: #156677
