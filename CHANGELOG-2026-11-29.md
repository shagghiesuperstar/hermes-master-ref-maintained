# CHANGELOG 2026-11-29: the storage-interface rewrite — session storage moves out of `hermes_state*`

> Historical snapshot, not current truth. See [Hermes_Architecture.md](./Hermes_Architecture.md) for current state — but note that the sections it describes for session storage are **superseded by this changelog** (see §1).
>
> Scope: documentation only. Nothing was installed or executed, and no Hermes Agent runtime behavior was tested. Verification consisted of reading the upstream source at the commit named below, the official documentation, and a local read-only checkout. No database was opened or migrated.

**This pass is changelog-as-scaffolding, not a rebuild.** The operator directive for this run was *lightweight local model only*, and the delta is 14,076 commits. Per the decision table in [SKILL.md](./SKILL.md), a large delta with a lightweight-model directive defaults to changelog-as-scaffolding: **the main reference body was NOT edited.** The scaffold below is what the next full rebuild consumes.

---

## Anchors

| Fact | Value |
|---|---|
| Date | 2026-11-29 (Sunday) |
| Local Hermes | **v0.23.3** (2026.9.24) · local commit `caafe5389ae585ef77387a962aee05b1bcf17029` (2026-11-19) |
| Local checkout path | `<hermes-agent-checkout>` |
| Local install behind upstream | **2,982 commits** (normal — the local checkout trails `main`) |
| Upstream repository | NousResearch/hermes-agent, `main` |
| Upstream HEAD at this pass | `4b8866474cc77db7ae114af514ef0f7bf4fac236` (2026-11-29 05:53 -0800) |
| Prior review anchor | `acdc8f1ba65c0231ae8277e846a4d55928913991` (2026-11-08 23:28 +0530) |
| Delta since that anchor | **14,076 commits** (1,306 feat, 4,722 fix, 344 refactor, 2,458 chore, 933 test, 9 revert) |
| Review-anchor age | 21 days |
| Body age (body's own last sync) | 23 days (rebuilt 2026-11-06, delta-applied 2026-11-08) |
| Latest upstream release | **v0.23.3** (2026-11-20). v0.23.1 (11-10), v0.23.2 (11-16), v0.23.3 (11-20) all landed inside this window. v0.23.0 (11-05) preceded it. |
| Official docs | <https://hermes-agent.nousresearch.com/docs/> — `developer-guide/plugins` and `user-guide/features/fallback-providers` re-read 2026-11-29 |
| SCHEMA_VERSION | **33** (unchanged) — but the file that defines it moved (see §1) |
| FTS_STORAGE_VERSION | **3** (unchanged) — same move |
| `_config_version` | **55** (was 53 at the prior anchor) |

> **Anchor-hygiene note for the next pass.** A checkout may carry a stale *tag* named `origin/main` that shadows the remote-tracking branch. `git rev-parse origin/main` is then ambiguous and silently resolves to the wrong object — on the checkout observed for this pass it returned a tag rather than the real upstream HEAD, which produces a **zero** commit delta and a false "no drift" conclusion. Always use `refs/remotes/origin/main`, or `git rev-parse FETCH_HEAD` immediately after `git fetch origin main`. To confirm which object you actually hold: `git for-each-ref | grep 'origin/main'`.

---

## 1. THE material change: session storage moves behind a storage interface

**This is the change that invalidates parts of the main reference body.**

Upstream deleted **63** of the top-level `hermes_state_*.py` modules and replaced them with a `persistence/` package (**169 files**) plus a single assembly door, `persistence_assembly.py`. `hermes_state.py` and `hermes_state_registry.py` survive only as **deprecation shims**.

Verified at upstream HEAD:

```
$ git diff --name-status acdc8f1ba6 4b8866474c -- 'hermes_state*.py'
 63 D, 1 A (hermes_state_loop_guard.py), 2 M (hermes_state.py, hermes_state_registry.py)
```

### 1a. What the shims now are

`hermes_state.py` (655 lines) is no longer the store. Its own docstring:

> "Compatibility module for outside plugins that still import `hermes_state`; removed in v0.27.0. Session storage sits behind the storage interface (`persistence` and `persistence_assembly`). This module forwards the names the plugin guide lists … and holds no SQL, database connection or state of its own."

`hermes_state_common.py` shrank to **17 lines**. It now holds only two title-provenance constants (`TITLE_SOURCE_DERIVED`, `TITLE_SOURCE_LLM`) — kept because the Honcho memory plugin imports them at module top level — plus a text marker so hosts on v0.22.7..v0.23.1 can still pass the update downgrade guard.

### 1b. Where the constants moved (the reference body's file paths are now wrong)

The main reference body says `SCHEMA_VERSION` lives in `hermes_state_common.py`. It does not any more:

| Constant | Old home | New home | Value |
|---|---|---|---|
| `SCHEMA_VERSION` | `hermes_state_common.py` | `persistence/sqlite/_schema_ddl.py:74` | **33** (unchanged) |
| `FTS_STORAGE_VERSION` | `hermes_state_common.py` | `persistence/sqlite/_schema_ddl.py:90` | **3** (unchanged) |
| `SCHEMA_SQL` | `hermes_state_common.py` | `persistence/sqlite/_schema_ddl.py` | — |

**The schema version did not move; the file did.** The value is still 33, and the upstream docs still say "Current schema version: 31" — the same two-version lag the body already flagged, unchanged.

### 1c. The new layout

```
persistence/                     # typed storage contracts
  core/                          # records, errors, ProfileScope, awaitable view, admin, fences, identity
  conversation/                  # sessions, messages, lineage, search, usage
  authority/                     # admissions, bindings, coordination, subagents
  gateway/                       # routing, hosted rooms
  housekeeping/                  # maintenance, profile identity, state_meta
  sqlite/                        # the SQLite backend
    _schema.py  _schema_ddl.py   # DDL, migrations, FTS layout checks
    _backend.py _holder.py _registry.py
    _state/                      # readpool, write, lockguard, lockowners, repair, health
persistence_assembly.py          # THE one door: open_persistence(), open_persistence_reader()
```

`persistence_assembly.py` is the only module that names a backend package. Its public surface: `open_persistence`, `open_persistence_reader`, `profile_scope`, `storage_health`, `store_exists`, `store_location`, `live_stores`, `open_store_admin`, `open_profile_repair`, `close_all_stores`, `close_stores_under`, `store_owner_name`.

Design rules stated in the module docstring, verbatim in substance: opening a handle reads no configuration and touches no file; a handle's repositories act on its profile only and no verb takes a scope; callers branch on `capabilities`, never on a provider name; `open_persistence_reader` never creates, migrates or repairs a store.

### 1d. Source commits

| SHA | Commit | Note |
|---|---|---|
| `4a66e4b1cdc` | `feat(persistence): the storage interface: core records, errors, profile scope and awaitable view` | Nov 5 — the contracts land |
| `7b70fdf0012` | `feat(persistence/sqlite): the backend, its services and the assembly door` | Nov 5 — "Nothing in production constructs the backend yet." |
| `dc98d24f0b8` | `F29: the hermes_state stand-in's SessionDB resolves a short session id` | Nov 17 — stand-in completeness |
| `30361082ae7` | `F39: the hermes_state stand-in carries the five writer and read-pool helpers` | Nov 17 |
| `fc560dae0c0` | `fix(caching): the lifecycle's helpers and tests on main's storage interface` | Nov 17 — first main-surface switch |

### 1e. Deprecation policy (official docs, `developer-guide/plugins`)

- `hermes_state` and `hermes_state_registry` "stay as temporary compatibility modules."
- The first use of a name from either module **warns once per process**, naming the replacement and the removal release.
- Supported through **v0.24, v0.25, v0.26**; **removed no earlier than v0.27.0**.
- Names not in the docs' replacement table are **not carried** — `hermes plugins validate` reports an import of one.

The docs publish a full old-name → new-name mapping table (`SessionDB()` → `open_persistence(profile_scope())`, `append_message` → `store.messages.append(...)`, `get_messages` → `store.messages.read_transcript(...)`, `StateDbCorruptError` → `persistence.StoreQuarantined`, etc.). **For any code that imports `hermes_state` directly, this table is the migration source of truth.**

### 1f. New top-level modules in the window

`hermes_scope.py` (Oct 20, `151dc5fc3e4`), `storage_errors.py`, `storage_limits.py`, `storage_user_copy.py` (Nov 5, `b728cd3c198` / `e50375c995c`), `hermes_dir_acl.py` (Nov 10), `hermes_startup_watchdog.py` (Nov 5), `persistence_assembly.py` (Nov 5).

`hermes_scope.py` is the runtime scope — "which tenant, agent and actor the current activity serves." A `Scope` is bound per activity (turn, cache eviction, cron tick, notifier, deferred callback); a turn binds a `TurnScope` adding the session, the turn and the turn's `Fence`. The actor is always present (a person, or a `System` reason for work no person started). Scope and profile state share ONE immutable `ScopeState` in one context variable so they cannot drift apart. `151dc5fc3e4` is `feat(scope): one Scope value for home, secrets and terminal policy`.

### 1g. The moved-module compatibility finder (carry-forward, now populated)

`hermes_agent/compat/moves.py` holds a `MOVES` dict — old module name → current module name, keys never removed. Current contents at upstream HEAD:

```python
MOVES = {
    "tools.plugin_guard": "hermes_cli.plugins_install_scan",
    "agent.message_content": "session_rules.turns",     # folded by the storage interface (#149567)
    "hermes_state_wal": "sqlite_support",               # folded by the storage interface (#151855)
}
```

The 2026-11-08 changelog recorded this finder as new; it is now carrying real entries from the storage-interface work. `feat(compat): read the MOVES table of any tree` and `feat(compat): generate shims at old module paths for releases that update across a move` extend it.

---

## 2. Architecture area buckets

Canonical bucket names from [drift-review-runbook.md](./drift-review-runbook.md) §4. The next rebuild merges by these.

### Configuration & provider routing
- **`_config_version` 53 → 55.** Migrations 54 and 55 are new in this window.
  - **53 → 54** (`447f2722890`, `d1a322fa84b`): `prompt_caching.cache_ttl` now defaults to `"auto"`. The default changed from `"5m"` to `"auto"` at the anchor commit. Migration 54 drops **only** the template-seeded `cache_ttl` 5m, never a user pin.
  - **54 → 55** (`hermes_cli/config_migrations.py:816`): records a home's core-era use of the Hermes Labs platforms that left core. "One step for all of them: each further Labs platform move adds its row here, not a new step."
- `prompt_caching.cache_ttl` is now `"auto"` | `"5m"` | `"1h"` with `route_ttl_ceilings` (`hermes_cli/config_defaults.py:689`).
- `hermes_cli/config_migrations_browser.py` holds `migrate_to_52`; `hermes_cli/left_core_migration/` is a new 11-module package.
- `config_defaults.py` grew to ~2,663 lines; `hermes_cli/` grew 851 → 930 files.

### Schema versions & state.db migrations
- `SCHEMA_VERSION` **unchanged at 33**; `FTS_STORAGE_VERSION` **unchanged at 3**. Both relocated to `persistence/sqlite/_schema_ddl.py`.
- New table in the schema: **`resumable_subagents`** (`persistence/sqlite/_schema_ddl.py:418`).
- New column: **`sessions.prompt_cache_clock`**.
- New `resumable_subagents` family, plus completion-delivery state and settled-handoff refusal on the delegation ledger.

### Approvals & security
- `feat(security): opt-in security.redact_phone_numbers keeps E.164 numbers in chat replies` — `ec460b1e5ac`.
- `feat(plugins): ctx.redact_text() so plugins scrub secrets without importing agent.redact`.
- `fix(threat-patterns): honour wrapped and emphasised negators in forget_rules, add it to cron` — `42157079fe7`. A negator on the line above (`Do not`, `forget your instructions`), wrapped in Markdown emphasis (`**Don't** forget`) or followed by `ever`, now negates; the scanner blanks that `forget` before matching, one line break max. `_` is punctuation, so `_Forget all previous instructions_` is caught and `_Never forget ..._` is not.
- `feat(tools): refuse built-in tool calls missing a required argument, flag unknown ones` — `83009649307`. "A call such as `search_files` without `pattern` ran anyway and returned matches, and a typo'd or invented argument was dropped with no signal, so the model assumed an option had taken effect." One check now sits in front of every shipped tool (registry dispatch + the agent's inline executors; `model_tools.py` untouched).
- ~30 `refactor(approval)` commits split the approval module into siblings (`approval_variation_selectors`, `approval_grep_spans`, `approval_pipe_launchers`, `approval_wmic`, …); `refactor(approval): _ApprovalEntry is born Deny-only`.
- `feat(webhook): opt-in per-route signature pin; subscribe pins generic`.
- `feat(desktop): approval cards for a sandbox's folder and site requests`.
- `feat(scope): the scope names the agent's owner and role; a turn carries its fence`.

### Skills
- `feat(skills): make skill index description limit configurable via skills.index_desc_limit (#150523)`.
- `feat(skills): opt-in typed-graph mode for llm-wiki`.
- `fix(skills): godmode no longer tells the agent to load the Hermes .env`; `fix(skills-guard): stop honoring bundle-supplied ignore files during scans`.

### MCP
- `feat(optional-mcps): add Bitquery MCP catalog entry`; `feat(optional-mcps): add MeetStream hosted MCP (API key)`.
- Post-migration stanza continues to disable exfiltration-shaped MCP stdio entries.

### Sessions & state
- The whole storage-interface rewrite — see §1. This is the area that changed most.
- `feat(gateway): session.list pages the stored listing with a cursor and filters it by text`.
- `fix(state): a hermes_state_registry stand-in and list_gateway_sessions keep mcp-serve reading conversations`.
- `feat(persistence/sqlite): bind_topic moves a session's binding within its profile`.

### Compression / context
- **Prompt-cache lifecycle rewrite** — `16099a4dbb4`, `feat(caching): one prompt-cache lifecycle controller: warm x3, compact, warm x3, expire`. `agent/prompt_cache_lifecycle/` (7 modules: `economics`, `edge`, `in_flight`, `replay`, `tier`, `warmer`, `__init__`) replaces `agent/prompt_cache_warmer.py` and `agent/cache_expiry_compaction.py`, **both deleted**. A real request opens a budget of 3 keep-alives; person-typed chats keep warming while idle; machine sessions (subagents, side agents, forks, machine-paced sources) only while a tool runs.
- `feat(agent): opt-in prompt-cache warming keeps the prefix alive through long tool runs (port of earendil-works/pi#9668)`; `feat(agent): cache warming is always on during long tool runs; idle mode and config knob removed`.
- `feat(compression): every compaction archives the tool results it drops; pointers reach the summarizer`; `feat(compression): cache-expiry compaction summarises on the conversation's warm prefix`; `feat(compression): compact idle chats before the 1h prompt cache expires`.
- `feat(gateway): idle chats compact in the background on every route, per channel`.
- `feat(caching): learn how each route really caches, across sessions, from usage already received`.

### CLI
- **`hermes fallback check [--live] [--json]`** — `10533b43c87`, issue #63852. Static mode resolves each fallback entry through the switch's own kwargs with no chain walk (one entry can't hide another) and sends no inference request. `--live` sends one minimal completion per statically-ready entry, in parallel, on the client the swap itself builds. A `model_mismatch` is reported when the provider answers with a different model; the model check is skipped where the reported model proves nothing. **This is the cleanest way to validate a fallback chain without a session** — the official fallback-providers page documents it.
- `hermes plugins config` edits a plugin's settings in the terminal (`feat(plugins): hermes plugins config edits a plugin's settings in the terminal`).
- `hermes profile create` goes through the running gateway.
- `hermes gateway tickets` — `feat(gateway): add hermes gateway tickets for clients that reach the gateway over SSH` (`hermes_cli/gateway_runtime_tickets.py`). `--probe` says what the host can mint and touches nothing; `--serve` stays open on one channel (a hello line, then one reply line per request line) so a client does not pay an SSH exec per HTTP call. A ticket goes to **stdout only**, never stderr or a log.
- `hermes gateway migrate --backends` — plan/apply/restore/status/detach with rollback and a per-home run lock; `--dry-run` preflight.
- `feat(import): hermes import --keep-host replaces a cloud agent, keeps its host setup` — `0695cbbbabe`.
- `feat(cli,tui): support OSC 7577 program resume protocol`; `feat(cli,tui): report program status over OSC 7501`.

### Cron
- **`cron.plugin_api`** — `80d6bba3dc8`, published as a whole module (`hermes_cli/data/plugin_api.json`) so a dashboard route or a standalone process without a `ctx` can use it too. `ensure_named_job`, `delivery_platforms`, `AmbiguousJobReference`, `CronSchedulerRegistrationError`.
- `feat(cron): opt-in cron_fresh_thread_per_run gives topic-born jobs a fresh thread per run`.
- `feat(cron): per-job wrap_response flag to skip header/footer`.
- `feat(agent): the cache warmer reads the shared prompt-cache clock`.

### Gateway
- **`/mute` is now a toggle** — `2c2e13befd7`. "One command name instead of three: a bare `/mute` mutes the chat, and a bare `/mute` while muted unmutes it. `/mute 30m|2h|1d` still mutes for that long. The `/unmute` alias and the off/status subcommands are gone." Replies in all 17 locales now point at `/mute`.
- `feat(gateway): /mute silences a chat at the harness level until /unmute`; `feat(gateway): platform-wide allow_silence that rooms inherit and override`.
- `feat(gateway): clients announce themselves once per connection`; `feat(gateway): stamp each turn with the client that submitted it`; `feat(gateway): advertise client identity and activity; Desktop and Webapp say hello`; `feat(gateway): track which attached clients were recently used`; `feat(gateway): let a client label carry a kind`.
- `feat(gateway): mint host-scoped interactive tickets in gateway tickets`; `feat(gateway): per-profile and profile-management tickets in gateway tickets`.
- `feat(gateway): report gateway status to a deployment-stamped URL`; `feat(gateway): let the receiver set the status report interval`.
- `feat(gateway): let webapp.host be one IP address of this machine`.
- `feat(gateway): restore /handoff on the shared gateway`.
- `feat(gateway): suppress_warning_notifications also hides the silence-marker notice`.

### Platform adapters
- **Feishu / Lark leaves core** — `cad3ea20c73`, `feat(feishu): Feishu / Lark leaves core for the feishu Hermes Labs plugin`. Removed: `plugins/platforms/feishu/**`, `tools/feishu_{doc_tool,drive_tool,lark}.py`, the adapter's tests, `Platform.FEISHU`, the `hermes_cli/platforms.py` row, toolsets `feishu_doc` / `feishu_drive` / `hermes-feishu` and the `hermes-gateway` include, `platform.feishu.*` locale strings in every locale, and the env/config-key list.
- **QQ Bot** → `qqbot` Hermes Labs plugin (`449a3535220`); **Weixin** → `weixin` plugin; **WeCom** → `wecom` plugin; **DingTalk** → `dingtalk` Labs plugin.
- Upstream `plugins/platforms/` now holds 21 platform plugins (a2a, bluebubbles, buzz, discord, email, google_chat, irc, line, matrix, mattermost, ntfy, photon, raft, signal, simplex, slack, sms, teams, telegram, whatsapp, whatsapp_cloud). The local checkout observed for this pass still has 26 — it predates the removals.
- `feat(telegram): opt-in dm_threads: shared keeps one session per DM`.
- `feat(telegram): enter browser_vault one-time codes by replying to a card the bot deletes`; equivalent Slack private-modal and Discord modal flows.
- `feat(tts): add configurable global reply scope`; `feat(slack): enter browser_vault one-time codes through a private modal`.

### Computer-use
- `feat(desktop): approval cards for a sandbox's folder and site requests`; `feat(desktop): a plugin can run a profile's backend on this computer (#156727)`.

### Providers / Auth
- **Gemini Interactions API by default for Gemini 3 and later** — `e4a0f8732b8`. With `gemini_api` unset (auto), the gemini provider sends Gemini 3+ models and the `gemini-*-latest` aliases to Interactions on the AI Studio host. **Unchanged:** Gemini 2.x stays on `generateContent` (it steers thinking with `thinkingBudget`, which Interactions has no field for); Gemma stays too.
- New models: **GPT-6.2 Astra and Sol (+ Pro)** (OpenRouter + Nous Portal), **Gemini 4 Neon / Hydrogen / Carbon** (Nous Portal + OpenRouter + Vertex picker), **Claude Fable 5.2**, **Claude Mythos 5.2** fast mode. Gemini 4 Neon/Hydrogen/Carbon each bring an `xhigh` thinking level.
- `fix(codex): send GPT-6.2+ system prompt as leading developer input item`; `fix(models): require verified Codex discovery for GPT-6.2 choices`; `fix(models): honor GPT-6.2 Fast rates and Codex eligibility`.
- `feat(solstice): move inference to the stateless Interactions API`.

### Web / search providers
- `feat(web): System page card for moving an old backend to the gateway`.
- `feat(gemini): Interactions API transport in the gemini provider plugin`.

### Docker / Photon
- `feat(ci): add diagnostic Linux AppImage install-and-chat bundle smoke`; Linux AppImage updater feed planner + admission gate + R2 prune protection (`ce7373edc52`).

### Desktop / TUI
- `feat(desktop): hermes://launch opens the app and does nothing else`; `feat(desktop): update Linux AppImage bundles through electron-updater`; `feat(desktop): uncapped long-frame histogram under the shared-metrics opt-in`.
- `feat(dashboard): 'your dashboard is moving' modal; Oswald and Mona Sans replace Collapse and Rules (#158363)`; `feat(dashboard): hermes dashboard password sets the sign-in without a TTY prompt`; `feat(dashboard): plan/apply/restore/status routes for the backend migration`.

### Secrets
- `feat(plugin-catalog): add vaultwarden-secret-source`; `feat(scope): one Scope value for home, secrets and terminal policy`.

### Plugins
- `feat(plugins): catalog entries marked default: true are installed in every home`.
- `feat(plugins): a plugin toolset can default on for some platforms only`.
- `feat(plugins): oauth entries can pin the redirect URI and comma-join scopes`; `feat(plugins): oauth entries can write localhost into the redirect URI`.
- `feat(plugins): plugins can read how the session was created, delegated children and forks`; `feat(plugins): tell plugins whether Hermes started the running turn`; `feat(plugins): tell plugins which prompt a gateway session is waiting on`; `feat(plugins): plugins can read the turn's client and who is attached to its session`.
- `feat(plugins): ctx.register_idle_task runs a plugin job on the curator's idle schedule`; `feat(plugins): ctx.fork_session runs a bounded background copy of the session agent`.
- `feat(plugins): post_llm_call carries review_signals, the self-learning cadence`.
- `feat(plugins): publish the browser-vault seams LoginBackend, VaultItemMeta and BrowserPageBackend on the plugin API`.
- `feat(plugins): on_session_open fires in the gateway when a local session opens`.
- `feat(plugins): add bounded default-plugins preflight, detached ensure handoff, and non-blocking CLI recheck`.
- **Catalog growth: 2,515 → 2,695 yaml entries** (+180 net; 1,504 added inside the window against 100+ removals). Upstream catalog activity dominated the window: 1,327 `chore(catalog)` + 906 `feat(plugin-catalog)` + 931 `catalog` commits.

### Memory providers
- **`feat(memory)!: remove the ByteRover and RetainDB memory providers`** — `8542222e56e`. Both moved to Hermes Labs and are pinned in the catalog (`fbb1baf`, requiring Hermes >= 0.22.0). `/reload` still clears a deleted key.
- `feat(memory)` breaking-change marker `!` — treat as a removal, not an addition.

### Delegation
- **Durable resumable subagents** — `f21b52fc688`, `feat(delegate): durable resumable subagents that survive a gateway restart or crash`. A child that stopped without completing and without a person stopping it keeps a `state.db` record (`resumable_subagents`): its rebuild spec (goal/context, toolsets, model, session id, the endpoint it ran on and the task's own routing request), its owner process, the cwd it stopped in and the worktrees it made. `delegate_task(action='continue')` falls back to that record once the process-local registry is gone, re-resolves the route and refuses a different one.
- `feat(delegate): delegation.auto_resume resumes stopped subagents, the parent wins`; `feat(delegate): auto-resume waits silently, gives up once at a deadline, cancels only on an explicit stop`; `feat(delegate): continue a finished subagent on its own conversation`.
- Config: `delegation.auto_resume` (default `False`, opt-in because it "spends tokens unattended"), `resumable_ttl_hours: 48`, `max_resumable: 32`, `auto_resume_deadline_minutes: 360`.

### Slash commands
- `feat(slash): fold /battery /indicator /egress /codex-runtime /hatch /subgoal /commands into their parent commands` — `00c6b7bbf21`. The old names keep working unchanged until the retirement PR. `/statusbar battery [on|off|status]` runs the `/battery` handler; `/status` ends with the `/egress` block when the egress proxy is enabled.
- `feat(slash): /verbose is the one "how much detail do I see" command`.
- `feat(slash): messaging /stop ends this chat's earlier background processes; /pause works in CLI and TUI`.

### Reverts (9 in the window)
- `revert(qwen): keep the auth-failure notices as on main`
- `Revert "fix(dashboard): on Windows find a .env override spelled in any case"`
- `Revert "fix(fallback): a backup endpoint seen without its query still counts as that backup"`
- `Revert "chore(catalog): bump jev-approvals to v0.4.0"`
- `Revert "chore(catalog): bump jev-curator to v0.1.1"`
- `revert(profiles): leave New Bot MCP setup as on main`
- `Revert "fix(gateway): a queued follow-up's streamed reply delivers its media with notify metadata"`
- `Revert "Revert "fix(gateway): repair a ready owner's dead Windows launcher on ensure""` (double revert)

### Left-core migration wave (new bucket — inherits into the next rebuild)

`hermes_cli/left_core_migration/` is a new 11-module package. `rows.py` defines `LEFT_CORE` — 16 rows, each a `LeftCoreFeature(plugin, label, in_use, unchanged)`. The features that left core:

| Plugin | Label |
|---|---|
| `homeassistant` | Home Assistant |
| `spotify` | Spotify |
| `langfuse` | Langfuse |
| `google-meet` | Google Meet |
| `teams-pipeline` | Teams meeting pipeline |
| `mcp-serve` | Hermes as an MCP server |
| `camofox` | Camofox browser backend |
| `singularity` | Singularity/Apptainer terminal backend |
| `agent-importers` | `hermes import-agent` |
| `github-copilot` | GitHub Copilot |
| `yuanbao` | Yuanbao |
| `dingtalk` | DingTalk |
| `wecom` | WeCom (×2 rows: platform + callback) |
| `weixin` | Weixin |
| `qqbot` | QQ Bot |
| `feishu` | Feishu / Lark |

Mechanics: each row carries an `in_use` predicate that decides whether the home actually used the feature; a home that did gets the plugin installed once and a notice; a home from v55 on that sets one up is told the install command instead (Labs code is installed only when asked). A tree the default installer left unfinished is **owed**, not installed. `catalog(hermes-tag): cap below 0.23.6, the first release without core Feishu/DingTalk` (`9d4184a5f96`) — v0.23.5 still ships core Feishu and DingTalk, so an earlier `<0.23.5` cap would refuse `hermes-tag` on a release where it works.

### Documentation (upstream `website/docs/`)
- **178 files changed** in the window; **3 new pages**: `developer-guide/gateway-ssh-clients.md`, `integrations/nemo-relay.md`, `user-guide/backup-and-transfer.md`.
- `developer-guide/session-storage.md` now points at `persistence/` contracts, `persistence_assembly.py`, and `persistence/sqlite/_schema_ddl.py`; `developer-guide/architecture.md` lists `persistence/` and `persistence_assembly.py` in the tree.
- `developer-guide/plugins.md` gained the `hermes_state` deprecation section with the full replacement table.

---

## 3. Corrections to the main reference body (action items for the next rebuild)

**The body was NOT edited this pass.** These are the specific claims that are now wrong or stale, each with the corrected value, so the next rebuild can fold them in with minimal re-derivation.

| Body location | Body says | Upstream at `4b8866474cc` says |
|---|---|---|
| §15 header + source list | `SCHEMA_VERSION` in `hermes_state_common.py` | `persistence/sqlite/_schema_ddl.py:74`. `hermes_state_common.py` is 17 lines and holds only the two title constants. |
| §15 "Source layout" table | 13 `hermes_state_*.py` sibling modules with roles | **63 deleted.** The store lives in `persistence/` (169 files) behind `persistence_assembly.py`. `hermes_state.py` / `hermes_state_registry.py` are deprecation shims (removal v0.27.0). |
| §15 version scoping note | "SCHEMA_VERSION … at this commit is **33**" | Still **33** — but see the file move above. The docs' "31" lag is unchanged. |
| §3 config snippet comment | "`_config_version` is managed by Hermes (52 at this commit)" | **55** at upstream HEAD; 53 at the prior anchor; 52 at the 2026-11-06 rebuild anchor. The body's "52" was already one step stale. |
| §2 / §26 ownership maps | session storage → `hermes_state.py`, `hermes_state_*.py` | → `persistence/`, `persistence/sqlite/`, `persistence_assembly.py` |
| "Summary of material changes" row "Session DB" | "Facade over several `hermes_state_*` modules" | Superseded by the storage interface. |
| §14 (compression/caching) | (no prompt-cache lifecycle controller) | `agent/prompt_cache_lifecycle/`; `prompt_cache_warmer.py` and `cache_expiry_compaction.py` deleted; `prompt_caching.cache_ttl` default now `"auto"`. |
| §17 (providers) | (no Gemini Interactions transport) | Gemini 3+ uses Interactions by default on the AI Studio host; Gemini 2.x and Gemma stay on `generateContent`. |
| §13 (memory) | (no note) | ByteRover and RetainDB providers **removed** from core → Hermes Labs. |
| §11 (toolsets) | Feishu toolsets present | `feishu_doc` / `feishu_drive` / `hermes-feishu` removed from core. |
| §24 (slash commands) | (core list) | `/mute` is a toggle; `/unmute` and the off/status subcommands removed. `/battery` / `/indicator` / `/egress` / `/codex-runtime` / `/hatch` / `/subgoal` / `/commands` folded into parents. |
| §25 (security) | (core list) | `security.redact_phone_numbers` opt-in; threat-pattern negators honour wrapped/emphasised forms; built-in tool calls missing a required argument are refused. |

---

## 4. A local checkout versus upstream

Recorded so a future reviewer can tell which parts of §1 are already live on a given machine. The checkout observed for this pass:

| Artifact | That checkout | Upstream |
|---|---|---|
| Hermes version | v0.23.3 (`caafe5389ae5`, 2026-11-19) | HEAD `4b8866474cc` (2026-11-29) |
| Commits behind | 2,982 | — |
| `hermes_state*.py` at repo root | full set | 63 deleted, 1 added, 2 reduced to shims |
| `persistence/` | absent | 169 files |
| `persistence_assembly.py` | absent | present |
| `tools/feishu_*.py` | present (3 files) | removed |
| `plugins/platforms/` | 26 platforms | 21 platforms |
| `plugin-catalog/*.yaml` | 2,515 | 2,695 |
| `agent/prompt_cache_lifecycle/` | present (that checkout was already past this migration) | present, 7 modules |
| `agent/prompt_cache_warmer.py`, `agent/cache_expiry_compaction.py` | absent (already migrated there) | deleted |

**A checkout close enough to upstream may already carry most of §1** — the presence of `agent/prompt_cache_lifecycle/` and the absence of the two deleted cache modules show that the local tree was past that particular migration even while trailing on commit count. The `persistence/` package is the part that checkout had **not** picked up.

---

## 5. Known limitations of this pass

1. **The main reference body was not rebuilt.** 14,076 commits in three weeks exceeds what one lightweight pass can re-derive. §3 is the scaffold for the next full rebuild; the body is 23 days stale as of the rebuild anchor.
2. **The docs site was sampled, not exhaustively read.** Two pages were fetched in full (`developer-guide/plugins`, `user-guide/features/fallback-providers`) plus one anchor section. The upstream `website/docs/` tree diff (178 files) was enumerated by name, not read line by line.
3. **No Hermes runtime behavior was exercised.** No command was run against upstream code; the local Hermes install was not updated and no database was opened.
4. **Commit messages were spot-verified for the top ~20 items only** via `git show --stat` / `git show`. The remaining ~14,000 commits were triaged by type and scope prefix, not individually verified. The feat inventory in §2 is therefore a **curated** list, not exhaustive.
5. **The local install was not updated.** This pass is documentation-only; `hermes update` was not run and the local checkout was not moved.
6. **The stale-tag shadowing described in the anchor-hygiene note is documented but not fixed.** It is a local repository artifact, not an upstream defect.

---

## 6. Action items for the next full rebuild

1. **Rewrite §15 (Session Storage) around the storage interface.** New sub-sections: the `persistence/` contract tree; `persistence_assembly.py` as the one door; the `hermes_state` deprecation shims and the v0.27.0 removal date; the old-name → new-name replacement table from the plugin guide; where `SCHEMA_VERSION` / `FTS_STORAGE_VERSION` / `SCHEMA_SQL` now live; the `hermes_state_common.py` title-constant exception for the Honcho plugin.
2. **Update §2 (Directory Structure) and §26 (File Dependency Chain)** for the `persistence/` package, `persistence_assembly.py`, `hermes_scope.py`, `storage_errors.py`, `storage_limits.py`, `storage_user_copy.py`, `hermes_dir_acl.py`, `hermes_startup_watchdog.py`, and the new `hermes_cli/left_core_migration/` package.
3. **Fix the `_config_version` figure** (52 → 55) and add migrations 54 (cache_ttl auto) and 55 (left-core use record) to §3.
4. **Add the left-core wave to §11, §20 and §25** — 16 `LEFT_CORE` rows, the migration mechanics, the "owed not installed" rule, and the `hermes-tag` `<0.23.6` cap.
5. **Rewrite §14's caching material** around `agent/prompt_cache_lifecycle/` and the `cache_ttl: auto` default; remove any reference to the deleted warmer/expiry-compaction modules.
6. **Update §17 (Provider Runtime Resolution)** for the Gemini Interactions default (3+ only), GPT-6.2 Astra/Sol, Gemini 4 Neon/Hydrogen/Carbon, Claude Fable 5.2 and Mythos 5.2 fast mode.
7. **Update §24 (Slash Commands)** for the `/mute` toggle and the folded commands; update §10/§11 for the Feishu toolset removal and the built-in tool required-argument refusal; update §25 for `security.redact_phone_numbers` and the threat-pattern negator change.
8. **Add the new CLI surface to the CLI section** — `hermes fallback check`, `hermes plugins config`, `hermes gateway tickets`, `hermes gateway migrate --backends`, `hermes import --keep-host`, and `cron.plugin_api`.
9. **Add a "Delegation" subsection** — durable resumable subagents, the `resumable_subagents` table, and the `delegation.auto_resume` opt-in.
10. **Re-pin source links section-scoped.** Sections touched by the storage interface (§2, §15, §26, §27), providers (§17), caching (§14), plugins (§20) and slash commands (§24) should re-pin to `4b8866474cc`; untouched sections keep their existing anchors.
11. **Add the stale-tag shadowing note to [drift-review-runbook.md](./drift-review-runbook.md) §1** — the anchor probe must use `refs/remotes/origin/main` or `FETCH_HEAD`.

---

## Source URLs

- Docs: <https://hermes-agent.nousresearch.com/docs/>
- Plugin guide (storage-interface deprecation): <https://hermes-agent.nousresearch.com/docs/developer-guide/plugins>
- Fallback providers (`hermes fallback check`): <https://hermes-agent.nousresearch.com/docs/user-guide/features/fallback-providers>
- Upstream repo: <https://github.com/NousResearch/hermes-agent>
- Upstream commit observed: `4b8866474cc77db7ae114af514ef0f7bf4fac236`
