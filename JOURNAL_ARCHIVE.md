# MoshPit Session Journal — Archive

Older entries rotated out of JOURNAL.md. Read only when you need history that the current journal doesn't cover.

## Session Handoff — 2026-03-20

### Completed This Session

- **Fixed file picker highlighting in containers**: `TERM` was defaulting to `xterm` (8 colors) inside the container, making Claude Code's autocomplete selection nearly invisible. Set `TERM=xterm-256color` in both the Containerfile and the mosh launcher (so it works before image rebuild). Commits: `6413c3a`.

- **Implemented automatic GitHub authentication**: When `GITHUB_PERSONAL_ACCESS_TOKEN` is set in `.env`, mosh now configures git inside the container to authenticate over HTTPS. Uses a standalone credential helper script (`config/git-credential-helper`) that reads the token from the environment at invocation time — nothing written to disk. Also adds `url.insteadOf` to transparently rewrite SSH remotes to HTTPS (inside the container only, host remotes untouched). Commits: `80e7ab7`, `8422401`.

- **Updated github-auth.md**: Replaced the original proposal doc with documentation of the implemented solution, including manual setup instructions for containers that predate the image rebuild. Commit: `c513af4`.

### Current State
- Branch: `main`
- Last checkpoint: `c513af4` — Update github-auth.md with implemented design and manual setup steps
- Tests: N/A (no test suite in this project)
- All changes pushed to remote

### Next Steps
1. Run `mosh build` on the host to rebuild the image with the new Containerfile changes (TERM env var, credential helper COPY)
2. Run `mosh fresh` for each project container to pick up the new image
3. Remove the `# TODO: remove after image rebuild` line for `-e TERM=xterm-256color` in the mosh launcher once the image is rebuilt
4. Remove any per-project git auth workarounds from `.claude-dev/provision.sh` files (e.g., Kelpie project mentioned in the original proposal)

### Open Questions / Blockers
- Items carried forward from SESSION-HANDOFF.md:
  - OAuth re-auth per project: each project gets its own named volume, so credentials don't carry between projects
  - UADF command naming: `/uadf:uadf-init` is redundant
  - HANDOFF.md is obsolete and can be deleted

### Relevant Context
- The inline shell function approach for the credential helper (`!f() { ... }; f`) does not work because git invokes credential helpers with `/bin/sh`, which is `dash` on Debian. Dash doesn't support the function syntax. The standalone script file approach avoids this entirely.
- The `url.insteadOf` approach is preferable to mutating remote URLs because it only affects `~/.gitconfig` in the named volume — it never modifies the bind-mounted project directory on the host.

## Session Handoff — 2026-03-24

### Completed This Session

- **Session auto-resume**: `mosh` now automatically resumes the last Claude Code session. After Claude exits, the session ID is saved to `~/.claude/last-session-id` (in the per-project named volume). On next launch, `--resume <id>` is passed to Claude Code. If resume fails, a noisy error tells the user to run `mosh new`. The `exec` was removed from the claude launch so the shell continues after exit to save state.

- **`mosh new` command**: Starts a fresh Claude Code session, skipping resume. Passes `MOSH_NEW_SESSION=1` env var into the container to suppress the `--resume` flag.

- **ROADMAP.md created**: Added a roadmap file for future features. First entry is worktree support with session resume, including architecture analysis (single container vs. separate containers per worktree — recommendation is Option B, separate containers).

- **Discussed Anthropic's autonomous work features**: Checkpoints, hooks, background tasks. Concluded no mosh-pit changes needed — these features work inside the container as-is. Checkpoints are complementary to `mosh save`/`mosh restore`.

### Current State
- Branch: `main` (1 unpushed commit from prior session: `c5212cc`)
- Uncommitted changes: `mosh` (session resume), `README.md` (updated commands), `ROADMAP.md` (new)
- Tests: N/A (no test suite)

### Next Steps
1. Review and commit the session resume changes
2. Push both unpushed commits to remote
3. Carry-forward from prior session: remove `TERM=xterm-256color` TODO line in mosh after image rebuild, delete obsolete `HANDOFF.md` and `SESSION-HANDOFF.md`

### Open Questions / Blockers
- The previous session's unpushed commit (`c5212cc` — dark mode, skip onboarding, raise effort level) should be pushed
- UADF command naming redundancy (`/uadf:uadf-init`) still unaddressed

### Relevant Context
- Session IDs are stored per-project automatically because each project container has its own named volume for `~/.claude/`. No explicit per-project keying is needed.
- The `--resume` flag reopens the exact same conversation with full history. This is different from `--continue` which starts a new conversation with context from the prior one.
- Worktree support is documented in ROADMAP.md but not yet implemented. Separate containers per worktree is the recommended approach.

## Session Handoff — 2026-03-24 12:30

### Completed This Session

- **Fixed broken quoting that prevented `mosh` from launching**: A single-quoted `echo` string on line 386 (inside the `SYNC_AND_LAUNCH` heredoc) contained literal single quotes that broke the outer `SYNC_AND_LAUNCH='...'` quoting. The host shell tried to execute `\033[1;33mmosh` as a command, producing `33mmosh: command not found`. Fix: removed the single quotes from the echo statement. Commit: `6fe329a`.

- **Pass ANTHROPIC_MODEL from host into container**: `ANTHROPIC_MODEL` (set in `~/.zshenv` on the host) was not being forwarded into containers, so Claude Code inside mosh sessions used the default model instead of the user's preferred `claude-opus-4-6@default[1m]`. Added conditional `-e ANTHROPIC_MODEL=...` to `COMMON_ARGS` in `build_common_args()`. Commit: `21201e4`.

- **Pushed all unpushed commits**: Three commits that were ahead of origin (`c5212cc`, `d261dbe`, and the two new fixes) are now pushed.

### Current State
- Branch: `main`
- Last checkpoint: `21201e4` — Pass ANTHROPIC_MODEL from host environment into container
- Tests: N/A (no test suite)
- All changes pushed to remote

### Next Steps
1. Carry-forward: remove `TERM=xterm-256color` TODO line in mosh after image rebuild
2. Carry-forward: delete obsolete `HANDOFF.md` and `SESSION-HANDOFF.md`
3. Carry-forward: UADF command naming redundancy (`/uadf:uadf-init`)
4. Consider whether other host env vars should also be passed through (e.g., `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`)

### Open Questions / Blockers
- None

### Relevant Context
- The quoting bug was introduced in commit `d261dbe` (session auto-resume). Any time code is added inside the `SYNC_AND_LAUNCH='...'` single-quoted block, single quotes must use the `'"'"'` escape pattern or be avoided entirely.
- `--env-file` does not expand shell variables or handle bare variable names when the file is also `source`d by bash (line 138), so passing host env vars requires explicit `-e` flags in COMMON_ARGS.

## Session Handoff — 2026-04-01

### Completed This Session

- **Status line script syncing into containers**: Added `config/statusline.sh` (shows model, context %, duration, branch) and configured it to sync into `~/.claude/` on every container launch. Added `statusLine` hook to `config/settings.json` pointing to the container path `/home/claude/.claude/statusline.sh`. The host can symlink `~/.claude/statusline.sh` to the repo copy for single-source-of-truth. Commit: `0188e8b`.

- **Fixed provisioning for multi-project containers**: Provision scripts and plugin files were only checked for the first project directory, and the container-side path was hardcoded to `/workspace/.claude-dev/provision.sh`. In multi-project mode, projects mount at `/workspace/<dirname>/`. Now iterates all mounted projects and computes the correct container path for each. Commit: `2a23049`.

- **Resolved shell variables in .env**: Podman's `--env-file` reads values literally without shell expansion, so entries like `GITHUB_PERSONAL_ACCESS_TOKEN=$GITHUB_TOKEN` were passed as the literal string `$GITHUB_TOKEN`. Now generates a resolved temp file after sourcing `.env` (which expands `$VAR` references using the host environment). Only variables listed in `.env` are included — the full host environment is not leaked. Commit: `e281327`.

- **Auto-update Claude Code on new containers**: New containers now run `npm install -g @anthropic-ai/claude-code@latest` before provisioning, so they always start with the current version regardless of base image age. Also fixed `install_plugins` — the `--yes` flag never existed in `claude plugin install`, so plugin installation had been silently failing in all new containers. Commit: `7bf0fae`.

### Current State
- Branch: `main`
- Last checkpoint: `7bf0fae` — Auto-update Claude Code on new containers and fix plugin install
- Tests: N/A (no test suite)
- All changes pushed to remote

### Next Steps
1. Carry-forward: remove `TERM=xterm-256color` TODO line in mosh after image rebuild
2. Carry-forward: delete obsolete `HANDOFF.md` and `SESSION-HANDOFF.md`
3. Carry-forward: UADF command naming redundancy (`/uadf:uadf-init`)
4. Run `mosh fresh` for existing project containers to pick up all fixes (env resolution, plugin install, auto-update)
5. Consider adding `--no-cache` option to `mosh build` for forcing fresh image builds

### Open Questions / Blockers
- None

### Relevant Context
- Env vars are baked into containers at `podman run` time. Resuming a container (`mosh`) does NOT re-read `.env`. Changes to `.env` require `mosh fresh` to take effect.
- The `set -u` (nounset) flag in the mosh script will crash if `.env` references a variable (e.g., `HL7_JIRA=$HL7_JIRA`) that isn't exported in the host shell. This is intentional — it's a loud signal that `~/.zshenv` needs to be sourced rather than silently creating a container with missing env vars.
- The base image caches the `npm install -g @anthropic-ai/claude-code@latest` layer. Rebuilding with `mosh build` won't update Claude Code unless `--no-cache` is used. The auto-update step on `mosh fresh` makes this acceptable.
- Plugins installed in one container's named volume don't carry to other projects' containers. Each needs its own plugin installation (now handled automatically via `default-plugins.txt`).
- Claude Code reads sensitive file contents (like `.env`) into its full context window. There is no selective exclusion mechanism.

## Session Handoff — 2026-04-28

### Completed This Session

- **Skipped onboarding on fresh containers**: `~/.claude.json` lives outside the named volume and was wiped on `mosh fresh`, triggering onboarding every time. Now syncs `config/claude.json` as the base (theme: dark, hasCompletedOnboarding: true, autoUpdates: false), merges existing runtime state, then re-injects MCP servers. Commit: `98a0079`.

- **Updated README**: Rewritten to cover all three auth modes (OAuth, API key, Vertex AI) without emphasizing any one. Added sections for env var resolution, provisioning, project-specific config. Commit: `d2c128c`.

- **Switched from npm to native installer**: Claude Code deprecated the npm install method. Containerfile now uses `curl -fsSL https://claude.ai/install.sh | bash` as user `claude` (installs to `~/.local/bin/`). Updated auto-update on new containers and `mosh update` to use the native installer. Added `~/.local/bin` to PATH in both Containerfile and SYNC_AND_LAUNCH. Commit: `4369ae2`.

- **Upgraded base image to node:22 LTS**: Node 20 reaches end-of-life April 2026. Node 22 is current LTS (through April 2027) and ships with newer npm, silencing update notices. Node is only needed for Playwright MCP now. Commit: `d6e060c`.

- **Added NPM security settings and global gitignore**: Set `NPM_CONFIG_IGNORE_SCRIPTS=true` to block malicious postinstall scripts, `NPM_CONFIG_AUDIT=true`, `NPM_CONFIG_FUND=false`. Added `config/gitignore_global` synced on every launch to prevent accidentally committing common artifacts. Inspired by trailofbits/claude-code-devcontainer. Commit: `f858cd5`.

- **Compared with trailofbits/claude-code-devcontainer**: Analyzed their security-audit-focused approach. Key differences: they target VS Code devcontainers for untrusted code review with optional network isolation; mosh-pit is a standalone CLI with better workflow ergonomics (auto-resume, multi-project, snapshots, config sync). Adopted their NPM security settings and global gitignore ideas.

### Current State
- Branch: `main`
- Last checkpoint: `f858cd5` — Add NPM security settings and global gitignore
- Tests: N/A (no test suite)
- All changes pushed to remote

### Next Steps
1. Run `mosh build --no-cache` on host to rebuild image with native installer and node:22
2. Run `mosh fresh` for existing containers to pick up all fixes
3. Investigate the "missing file" message the user sees on mosh startup (scrolls away before resume)
4. Carry-forward: remove `TERM=xterm-256color` TODO line in mosh after image rebuild
5. Carry-forward: delete obsolete `HANDOFF.md` and `SESSION-HANDOFF.md`
6. Carry-forward: UADF command naming redundancy (`/uadf:uadf-init`)
7. Consider adding `ast-grep` to base image (AST-based code search, useful for Claude Code)

### Open Questions / Blockers
- User reported a "missing file" message on mosh startup that disappears after session resume. Could be related to Playwright chromium path (config/claude.json points to `chromium_headless_shell-1208` but newer builds install v1217), or session resume attempting a file that doesn't exist. Needs investigation.

### Relevant Context
- The native Claude Code installer installs to `~/.local/bin/claude`. This is in the container's writable layer (not the named volume), so on `mosh fresh` the binary is gone but gets reinstalled by the auto-update step.
- NPM security env vars (`NPM_CONFIG_IGNORE_SCRIPTS`) are baked into containers at creation time. Existing containers need `mosh fresh` to pick them up. The global gitignore syncs on every launch (no `mosh fresh` needed).
- The base image caches layers. `mosh build` without `--no-cache` won't pull the new node:22 base or re-run the native installer. First rebuild after this session should use `--no-cache`.
- `config/claude.json` Playwright MCP executable path may need updating to match the chromium version installed by the current Containerfile build.

## Session Handoff — 2026-05-01

### Completed This Session

- **Cleanup carry-forwards**: Deleted obsolete `HANDOFF.md` and `SESSION-HANDOFF.md`. Added `host_claude_dir` to `.gitignore` (host-side symlink to `/Users/mrf/.claude` that landed in the repo). Removed redundant `-e TERM=xterm-256color` line in `mosh` (Containerfile already bakes it in). Commit: `8c56e2a`.

- **Added CLI tools to base image**: `gh` (GitHub CLI, via official apt repo), `ripgrep`, `fd-find` (symlinked to `fd`), `shellcheck` via apt; `@ast-grep/cli` via npm alongside `@playwright/mcp`. Documented the available tool set in `config/CLAUDE.md` so Claude reaches for them over slower defaults. Commit: `8620167`.

- **Fixed Playwright chromium path drift**: The hardcoded `/ms-playwright/chromium_headless_shell-1208/...` path in `config/mcp.json` and `config/claude.json` went stale every few months as Playwright updated its bundled Chromium, producing a "missing file" error that scrolled off-screen during session resume on freshly built containers. Removed the hardcoded `--executable-path` from both files; the launcher's python sync now globs `/ms-playwright/chromium_headless_shell-*/chrome-linux/headless_shell` and appends the newest as `--executable-path` at launch. Also dropped the unused `mcpServers` section from `config/claude.json` (the python sync overwrites it from `mcp.json` regardless). Commit: `481a3a5`.

- **Added destructive_command_guard (dcg), opt-in per project**: Container ships `dcg` in `/usr/local/bin/` (installed via the official `install.sh` with `--no-configure --system` — binary only, no hooks wired by default). New `mosh dcg [on|off|status]` command toggles a per-project sentinel `~/.claude/.dcg-enabled` in the project's named volume by spinning up a one-off container against the volume. The launcher's settings.json sync conditionally injects the PreToolUse Bash hook based on the sentinel. Commit: `6448cfc`.

### Current State
- Branch: `main`
- Last checkpoint: `6448cfc` — Add destructive_command_guard, opt-in per project via mosh dcg
- Tests: N/A (no test suite). Verified bash + embedded python syntax, JSON validity, end-to-end sync simulation, dcg hook injection idempotency.
- All changes pushed to remote.

### Next Steps
1. `mosh build --no-cache` on host to rebuild image with new tools (gh, ast-grep, ripgrep, fd, shellcheck) and dcg binary, plus the node:22 + native-installer changes from the prior session that may not have been picked up yet.
2. `mosh fresh` for existing project containers to pick up the new image.
3. mosh-script changes (chromium path resolution, TERM removal, `mosh dcg` command) take effect on next `mosh` launch — no rebuild needed for those.
4. Decide whether the carry-forward "UADF command naming redundancy (`/uadf:uadf-init`)" is worth addressing.

### Open Questions / Blockers
- None. The dcg toggle requires `/exit` + `mosh` to take effect (settings.json is only synced at launch, and Claude Code reads it at startup). User confirmed this is acceptable. A future enhancement could add an in-session slash command if the friction becomes annoying.

### Addendum — Playwright MCP made opt-in (same session)

After the initial handoff was written, user noticed two Playwright MCP entries in `/mcp` both showing failed: one from our `config/mcp.json` (with `--headless --no-sandbox` and the dynamically-resolved chromium path), and one from the official `playwright@claude-plugins-official` plugin (bare `npx @playwright/mcp@latest`, no flags — chromium can't run as non-root in the container without `--no-sandbox`). The two collide on the server name "playwright" so both show as failed.

Fix:
- Removed `playwright@claude-plugins-official` from `enabledPlugins` in `config/settings.json`.
- Removed it from `config/default-plugins.txt` so new containers no longer install it (otherwise `claude plugin install` re-enables it on `mosh fresh`).
- Made the user-config Playwright MCP opt-in: launcher python sync drops the `playwright` server from `~/.claude.json` unless `~/.claude/.playwright-enabled` exists in the named volume.
- Added `mosh playwright [on|off|status]` mirroring `mosh dcg`. Same persistence model — sentinel lives in the named volume, survives `mosh fresh`, only `podman volume rm` clears it.

Commit: `4d09ade` (playwright opt-in), then a follow-up commit dropping it from default-plugins.txt.

### Updated state (after Playwright work)
- Branch: `main`
- All changes pushed.
- Default for new projects: no Playwright MCP, no Playwright plugin. Browser automation requires explicit `mosh playwright on` per project.

### What gets loaded into mosh containers (reference)

**Plugins** (installed by `claude plugin install` from `config/default-plugins.txt`, enabled via `enabledPlugins` in `config/settings.json`):
- `code-review`, `code-simplifier`, `ralph-loop`, `commit-commands`, `frontend-design` — all from `@claude-plugins-official`
- `playwright` — opt-in per project via `mosh playwright on` (not in default-plugins.txt anymore)
- Per-project: anything in `<project>/.claude-dev/plugins.txt`

**MCP servers** (from `config/mcp.json`, injected into `~/.claude.json` by launcher sync):
- `playwright` — only when `~/.claude/.playwright-enabled` sentinel exists
- `open-brain` — only when `OPENBRAIN_MCP_KEY` env var is set

**Agents** (synced from `config/agents/` to `~/.claude/agents/`):
- `web-researcher` — used for web searches since the model has WebSearch blocked

**Hooks** (conditionally injected into `~/.claude/settings.json` by launcher sync):
- `dcg` PreToolUse on Bash — only when `~/.claude/.dcg-enabled` sentinel exists

**Commands** (bind-mounted read-only from host's `~/.claude/commands/`):
- Whatever the user has on the host — single source of truth, no duplication

**Templates** (synced from `config/templates/` to `~/.claude/templates/`):
- `architecture.md`, `claudemd.md`, `lessons.md`, `spec.md`, `tasks.md`

**UADF skill bundle** (synced from `config/uadf/` to `~/.claude/uadf/`):
- `framework.md` plus `templates/` — referenced by the `/uadf-*` skills installed via the UADF plugin/marketplace

### Relevant Context
- **dcg rationale**: mosh-pit's container boundary does NOT protect `/workspace` (it's a bind mount), so `rm -rf /workspace`, `git reset --hard`, `git push --force`, etc. really can lose work. dcg is opt-in rather than default-on because false positives would add daily friction against `--dangerously-skip-permissions`, which is the whole point of mosh.
- **dcg state model**: The sentinel is per-project (lives in the project's named volume `${container_name}-claude-home`), so toggling it for one project does not affect others. The hook gets injected by the launcher's python sync, which means `mosh dcg on` followed by `/exit` + `mosh` is the canonical activation flow.
- **dcg install method**: Used the official `install.sh` with `--no-configure --system`. Auto-detects platform (linux-aarch64 here), downloads the prebuilt binary from GitHub releases with checksum verification, installs to `/usr/local/bin/`. `--no-configure` skips all the auto-hook wiring (Claude Code, Gemini CLI, Cursor, etc.) so we control hook state ourselves via the sentinel.
- **chromium path resolution**: The glob-based approach picks the lexically-newest version, which works for the foreseeable future since Playwright revisions monotonically increase from the current 4-digit values. The container at this point has both `1208` and `1217` installed because rebuilds at different times added each; a fresh build today would only have the newest.
- **Available tools in CLAUDE.md**: `config/CLAUDE.md` now documents `gh`, `rg`, `fd`, `ast-grep`, `shellcheck`, `jq` so Claude prefers them over slower defaults like `find`/`grep`. Claude figures out tools from PATH on its own, but explicit documentation makes it more likely to reach for the less-famous ones (especially `ast-grep`).

---

## Session Handoff — 2026-09-10

### Completed This Session

- **Extracted the container launch script**: The ~150-line config-sync-and-launch routine lived as a single-quoted bash string (`SYNC_AND_LAUNCH`) inside `mosh`, which meant shellcheck and editors couldn't see it and `ps aux` printed the whole thing on one line per running container. Moved it to `config/launch.sh`, executed as `bash /mosh-config/launch.sh`. Because `config/` is already bind-mounted read-only at `/mosh-config`, existing containers pick it up with no rebuild. Also converted `claude $CLAUDE_ARGS` (unquoted, word-split) to a proper array, and added a `launch.sh` existence check next to the `settings.json` one in setup. Commit: `639bace`.

- **Migrated Claude auth from Vertex AI to the NIST LiteLLM gateway**: `.env` now references gateway variables from the host shell instead of hardcoding Vertex project/region. Added a gateway auth-mode branch that prints the resolved endpoint at startup, plus a warning when a key is set without a base URL (which would silently send a gateway key to `api.anthropic.com`). Removed the `"model"` pin and stale `ANTHROPIC_DEFAULT_OPUS_MODEL` from `config/settings.json` — those names don't exist on the gateway. Deleted `compose.yaml` (nothing invoked it; `COMPOSE_FILE` was assigned and never read; it hardcoded `CLAUDE_CODE_USE_VERTEX: "1"`). Commit: `639bace`.

- **Trusted the internal NIST CA inside the container**: Claude Code failed with "SSL certificate verification failed" against the gateway. `launch.sh` now trusts any `*.pem` in `/mosh-config/certs`. Commit: `271c292`.

- **Stopped a stale `ANTHROPIC_MODEL` from overriding the tier aliases**: A leftover host export pinned `claude-opus-5@default[1m]`, producing a gateway 403 whose message misleadingly suggests running `/login`. Added `ANTHROPIC_MODEL` to both unset lists so only `.env` can set it. Also quoted `.env` references as `${VAR:-}` — a bug introduced earlier the same session, where an unset host variable would abort `mosh` under `set -u` with a bare "unbound variable". Commit: `30d5cac`.

- **Read host config from a pristine shell at launch**: Editing `~/.zshenv` then launching from the same terminal used that terminal's stale values, forcing an exit/source/relaunch cycle. `mosh` now probes a fresh shell under `env -i`. The variable list is scraped from the `${NAME:-}` references in `.env` rather than hardcoded, so it can't drift. Commit: `5ae37be`.

### Current State
- Branch: `main`
- Last checkpoint: `5ae37be` — Read host config from a pristine shell at launch
- Tests: N/A (no test suite). Verified bash syntax and shellcheck on `mosh` and `config/launch.sh` (only pre-existing SC1090/SC2155/SC2015/SC2012 remain), JSON validity, and simulated env resolution against the real `.env` including stale-value and unbound-variable cases. CA chain verified against the live gateway (curl and Node both reach it; github.com still verifies).
- All changes pushed to remote.
- Gateway confirmed working end to end by the user: arithmetic returns and the Anthropic model env vars look correct inside the container.

### Next Steps
1. Exercise the tier aliases individually — `/model opus`, `/model sonnet`, `/fast`, and a `web-researcher` subagent call. A successful prompt only proves the *default* model resolves; a typo surviving in `ANTHROPIC_DEFAULT_SONNET_MODEL` or `_HAIKU_MODEL` stays invisible until `/fast` or a subagent runs.
2. Run `mosh fresh` on the remaining project containers to pick up the gateway env.
3. Carry-forward, still undecided: whether the UADF command naming redundancy (`/uadf:uadf-init`) is worth addressing.

### Open Questions / Blockers
- None blocking.

### Relevant Context — things that cost time this session

- **Auth env is baked in at container creation, config files are not.** `--env-file` is evaluated at `podman run`, so changing an environment variable requires `mosh fresh` (recreate), not just `mosh` (start + exec). By contrast `config/` is bind-mounted read-only, so `settings.json`, `launch.sh` and the CA certs apply on the *next launch* with no rebuild and no `fresh`. Knowing which of the two a change falls under saves a lot of guessing. `MOSH_VERSION` was bumped to 3 so stale containers warn.

- **An image rebuild (`mosh build`) is never needed for configuration.** The Containerfile copies exactly one file (`config/git-credential-helper`). Everything else arrives through the `/mosh-config` mount. This contradicted the premise of the migration brief, which assumed settings were baked into the image.

- **`source ~/.zshenv` cannot unset a variable you deleted from it.** Sourcing only re-runs the exports still present in the file, so a deleted line leaves the old value live in that shell. Only a new shell — or the `env -i` probe added in `5ae37be` — reflects deletions. This is distinct from *editing* a value, where sourcing does work; the two failure modes look identical from the outside.

- **The container diverges from the host on TLS.** macOS trusts `NISTIssuingCA03` via Keychain, so host-native Claude Code reaches the gateway fine while the container fails. Worse, the gateway sends only its leaf certificate and omits the intermediate (openssl verify error 21, not 20), so trusting the root alone is insufficient — the bundle must carry both. Fingerprints and regeneration steps are in `config/certs/README.md`; the root fingerprint was confirmed against the host Keychain.

- **`ANTHROPIC_MODEL` and `ANTHROPIC_DEFAULT_*_MODEL` do different jobs.** The former pins one model; the latter three define what "opus"/"sonnet"/"haiku" resolve to, which is what `/model`, `/fast`, `opusplan` and subagent selection depend on. A stale pin silently defeats the aliases. This caused confusion three separate times in one day, hence the unset.

- **`config/settings.json` is committed**, so the API key can never live there. The key is referenced from `.env` as `$NIST_LITELLM_KEY` — a name distinct from `ANTHROPIC_API_KEY` specifically because `mosh` unsets `ANTHROPIC_API_KEY` before reading `.env`; a self-reference would resolve to empty. The real value lives in `~/.zshenv`, which also serves host-native Claude Code, so there is one source of truth for both.

## Session Handoff — 2026-09-14 18:38

### Completed This Session

- **Stopped Claude Code asking to approve the gateway API key on every new project**: the prompt ("Detected a custom API key in your environment", with *No* marked recommended) persists its answer in `~/.claude.json` under `customApiKeyResponses.approved`, keyed on the **last 20 characters** of the key. That file lives in the per-project named volume and is seeded from `config/claude.json`, which carries no approval — so each new project asked again. `config/launch.sh` now seeds the approval during its existing `claude.json` sync, computed at launch from `$ANTHROPIC_API_KEY` so no key material is committed. A stale rejection of the same key is cleared, since the key can only come from `.env` and a "No" leaves the container with no working auth rather than expressing a preference. Commit: `e51e029`.

- **Made Fable selectable in `/model`**: added `ANTHROPIC_DEFAULT_FABLE_MODEL` to the tier aliases. Documented in `.env.example` and `mosh --help`; the `${NAME:-}` reference line lives in the gitignored `.env`. Commit: `25db462`.

- **Resolved the long-standing UADF naming carry-forward**: user's call — `/uadf:uadf-init` is a nothingburger, not worth changing. Deliberately dropped, not deferred. Do not re-raise.

### Current State
- Branch: `main`
- Last checkpoint: `25db462` — Carry ANTHROPIC_DEFAULT_FABLE_MODEL into containers
- Tests: N/A (no test suite). `bash -n` and shellcheck clean on `mosh` and `config/launch.sh` (same 3 pre-existing infos as HEAD, no new findings); the launcher's API-key injection was simulated against six scenarios — fresh volume, repeat launches, stale rejection, rotated key, absent key, and preservation of existing runtime state.
- All changes pushed to remote.
- Verified live by the user: Fable appears in `/model` and is selectable after `mosh fresh`.

### Next Steps
1. Nothing outstanding in this repo. Fable is blocked upstream (below), not by anything here.
2. Still open from the prior session: exercise `/model sonnet`, `/fast` and a `web-researcher` subagent call to prove the Sonnet and Haiku aliases resolve. Opus and Fable are now both confirmed; a typo in the other two stays invisible until something actually routes to them.
3. Still open from the prior session: `mosh fresh` on the remaining project containers to pick up the gateway env — now also required for the API-key approval and Fable.

### Open Questions / Blockers

- **Fable returns HTTP 429 from the gateway.** Not a local problem, and not LiteLLM's budget either — the upstream refusal is a Google Cloud one:
  `Quota exceeded for aiplatform.googleapis.com/us_multi_region_online_prediction_requests_per_base_model with base model: anthropic-claude-fable` / `RESOURCE_EXHAUSTED`.
  Three back-to-back attempts all failed, which leans toward quota provisioned at or near zero rather than momentary contention — though rapid retries cannot fully separate the two, since a per-minute limit fails all three either way. Opus 5 returned HTTP 200 through the same key and gateway in the same test, so the path is healthy. Fixing it requires a Vertex AI quota-increase request for base model `anthropic-claude-fable` in the US multi-region, filed by whoever owns the GCP project behind `trill.nist.gov`. **Leave the alias configured** — Fable starts working the day the quota is raised, with no change on this side.

### Relevant Context — things that cost time this session

- **The NIST gateway is itself backed by Vertex AI.** Responses come back with `msg_vrtx_...` ids. The migration in `639bace` moved off *direct* Vertex auth, but Vertex is still underneath — which is why a Google quota error surfaces through an Anthropic-shaped API. Expect Google-flavoured failures to keep appearing despite the gateway.

- **Fable is gated differently from the other three tiers.** `isFableAvailable()` in the CLI runs an entitlement probe against the first-party API, which a gateway cannot answer, so Fable is simply omitted from `/model` — no error, no hint. Every branch of that function short-circuits to true when `ANTHROPIC_DEFAULT_FABLE_MODEL` is set. The variable does a second job too: the family check looks for a leading `claude-fable-`, which the gateway's `itl-airms/`-prefixed id fails, so the alias is also what makes the CLI classify the model as Fable at all.

- **The launcher's `${NAME:-}` scrape is what carries a host export across.** The `env -i` probe added in `5ae37be` reads variable *names* out of `.env`. A host export with no corresponding reference line in `.env` never reaches the container — which is exactly why Fable stayed hidden even though the host export had been set for some time. Adding a tier alias is therefore always a two-sided change: the export on the host, the reference line in `.env`.

- **`.env` is gitignored**, so reference lines added there are local-only. `.env.example` is the sole record a fresh clone gets. Its example block had also drifted (it still showed `claude-opus-4-6` while the live alias was `claude-opus-5`); corrected this session.

- **The error message for an unapproved API key is misleading.** Declining the prompt leaves the container with no auth at all, since `mosh` unsets host `ANTHROPIC_API_KEY` and `.env` is the only source. "No" is never the right answer in this setup, despite being the recommended option.

---

## Session Handoff — 2026-09-16 14:19

### >>> START HERE — manual verification still pending <<<

The port feature is code-complete and statically verified, but everything needing a
real podman was never run. **Do these before committing or merging
`feat/port-allocation`.** Each has an explicit pass condition.

Note `mosh fresh` ends by attaching Claude Code, so the terminal stays busy until
`/exit` — tests needing two projects at once need two terminals.

**Test 1 — ports publish and actually serve.** Terminal 1, any project:

```bash
mosh fresh
```

Watch the launch output for two things: the host's `[mosh] Ports (slot N):` table, and
`[mosh] Serving: http://localhost:<base> -> container :3000` printed last, just before
Claude starts. Then inside that Claude session:

```bash
python3 -m http.server "$MOSH_PORT" --bind 0.0.0.0 &
```

Open `http://localhost:<base>` in the browser.
**Pass:** the directory listing loads.

**Test 2 — no collision between two projects.** This is the property the whole design
exists for. Leave Test 1 serving, and in terminal 2 from a *different* project:

```bash
mosh fresh
```

Start a server inside it the same way, and open both host URLs.
**Pass:** the two bases differ, and both pages load at the same time, each showing its
own project's files.

**Test 3 — `mosh fresh` preserves the slot.** Terminal 3, from the Test 1 project:

```bash
mosh ports          # note the slot
```

`/exit` that session, `mosh fresh` again, then `mosh ports` once more.
**Pass:** same slot, same base as before.

**Test 4 — the loopback trap is real.** Inside a container, bind the wrong interface:

```bash
python3 -m http.server "$MOSH_PORT" --bind 127.0.0.1 &
```

**Pass:** the host URL refuses the connection. This is the failure mode
`config/CLAUDE.md` warns about; confirming it proves the warning earns its place.

**Test 5 — registry inspection and reclamation.** From the host:

```bash
mosh ports list
```

**Pass:** every launched project is listed `active`; a project whose container was
removed shows `(stale — no container)`. Delete a stale line from `.ports`, launch a
brand-new project, and confirm it claims that freed slot.

**Also expect:** launching a not-yet-freshed container warns it was made by mosh v3
*and* that it publishes no ports. That is correct — v3 containers run fine, they just
have no ports until recreated. They should show **no** `Serving:` line.


### Completed This Session

- **Added per-container host port allocation** so each mosh container can serve web
  content viewable at `http://localhost:<port>` on the host, with no possibility of
  two containers mapping the same host port. Containers published no ports at all
  before this — there was no `-p` anywhere in `mosh`.

  Design, settled with the user up front:
  - **Slot-based registry.** Each project gets a slot; host base = `20000 + slot*10`.
    Slots live in `.ports` (gitignored, beside `.env`), keyed on container name.
    Lowest unused slot wins. Chosen over a hash of the container name, which gives
    only a *probability* of uniqueness (~18% collision odds at 20 projects) and
    records nothing when a collision forces a shift.
  - **Curated container-side ports**, identical in every container:
    3000, 4000, 5173, 8000, 8080, 8888, 9000 → host `base+0..6`. Common dev-server
    defaults, so most tools need no `--port` flag. Stride is 10 with only 7 published:
    the 3 spares let an eighth port be added later without renumbering anything.
  - **Loopback-only binding** (`127.0.0.1:`). These dev servers have no auth in front
    of them, so they stay off the LAN. An opt-in LAN toggle mirroring `mosh dcg` was
    considered and deliberately not built.
  - **Reclamation is a hand edit.** Delete a line from `.ports` to return the slot to
    the pool. No `prune` subcommand — this keeps a destructive code path out of the
    script entirely. `mosh ports list` marks entries whose container is gone as
    `(stale)` so it is obvious which lines are safe to remove.

  New: `mosh ports` (this project's map) and `mosh ports list` (all projects). Both
  are strictly read-only — inspecting never allocates a slot.

- **Deleted a stale two-line comment at the end of `.gitignore`** claiming
  `config/claude.json` runtime rewrites were ignored. Investigated before removing:
  the rule it described was never actually written, and it would not have worked
  anyway — `.gitignore` has no effect on tracked files, and that intent needs
  `git update-index --skip-worktree`. It was describing the pre-`ba31666` architecture
  when `config/` was the container's writable `~/.claude`; today `/mosh-config` is
  mounted `:ro` so a container cannot write there at all.

- **Created `docs/adr/`** and the repo's first ADR,
  `0001-per-container-host-port-allocation.md`, recording registry-vs-hash,
  curated-vs-contiguous ports, and loopback-vs-LAN with the alternatives considered.

### Current State
- Branch: `feat/port-allocation`. **[Corrected 2026-09-16 18:50: this entry originally
  read "not merged, nothing committed". That was written minutes before the work was
  actually committed — `a8e283f`, `83d1e79` and this journal update `b507e3a` all landed
  at 14:30 the same day. The branch was merged to `main` later that day.]**
- Files touched: `mosh`, `config/launch.sh`, `config/CLAUDE.md`, `README.md`,
  `.gitignore`, plus new `docs/adr/0001-per-container-host-port-allocation.md`.
- `MOSH_VERSION` 3 → 4, with a version-history entry. Existing containers warn on
  launch and gain ports only after `mosh fresh`.
- Tests: no suite in this repo. `bash -n` clean on `mosh` and `config/launch.sh`;
  shellcheck output **matches HEAD exactly** on both (an SC2013 introduced by the
  first draft was fixed). Allocation logic exercised against a harness: sequential
  allocation, idempotent re-lookup, slot reclamation after a hand delete, 20
  concurrent allocations yielding 20 unique slots with no leftover lock,
  registry-full refusal writing nothing, and correct `-p` args. Real `./mosh ports`,
  `ports list`, `ports bogus` and `help` runs against a stub podman.
- **Not yet verified — needs podman on the host:** the actual `podman run` with `-p`
  flags, `mosh fresh` preserving a slot, two containers serving simultaneously, and
  the loopback negative test.

### Next Steps
1. **Run Tests 1-5 in the START HERE block at the top of this handoff.** Not repeated
   here on purpose — one copy, so the two cannot drift apart.
2. Commit. User asked to consider splitting the `.gitignore` comment deletion from the
   port feature — decide one commit or two, then merge to `main`.
3. Carry-forward from prior sessions, still open: exercise `/model sonnet`, `/fast`
   and a `web-researcher` subagent call to prove the Sonnet and Haiku aliases resolve.
   Opus and Fable are confirmed; a typo in the other two stays invisible until
   something routes to them.
4. Carry-forward: `mosh fresh` on remaining project containers for the gateway env,
   the API-key approval, and Fable — now also for ports.

### Open Questions / Blockers
- None for the port work.
- Still blocked upstream: Fable returns HTTP 429 from the gateway (Google Cloud quota
  `RESOURCE_EXHAUSTED` on base model `anthropic-claude-fable`). Leave the alias
  configured; it starts working the day the quota is raised.

### Relevant Context — things worth not rediscovering

- **Podman fixes port mappings at container-creation time.** A mapping cannot be added
  to a running container, which is why a whole block is pre-published whether used or
  not, and why an eighth port would mean `mosh fresh`. Ports belong to the same
  category as `--env-file`: baked in at creation, unlike `config/`, which is
  bind-mounted and applies at next launch.

- **`.ports` is mosh's first host-side shared state file.** The `dcg`/`playwright`
  precedent stores per-project sentinels inside the project's own volume, which
  structurally cannot work here: detecting a collision requires seeing every project
  at once, and a per-project volume only ever sees itself.

- **A v3 container under v4 mosh runs, by design.** `MOSH_MIN_COMPAT` stayed at 1, so
  only pre-v1 containers are hard-blocked; v3 warns and proceeds. The v3→v4 change is
  purely additive (publishing ports), so nothing about an existing container is broken
  by the new script — it simply cannot serve web content until `mosh fresh`. Raising
  MIN_COMPAT to 4 would have hard-failed every existing container across every project
  for the sake of an additive feature.

- **Three bugs that only surfaced by running the code.** The third was caught by the
  user asking whether a v3 container really was safe under v4 mosh:
  (a) `info` inside `ports_registry_init` wrote to stdout, which `$(port_slot_for …)`
  captures — the first-ever launch would have taken the message *plus* the number as
  its slot. Any human-facing output from a function whose stdout is a return value has
  to go to stderr. (b) A refused allocation was appended to the registry *before* the
  range check, so a full registry would record an unusable line that every later
  launch looked up and refused again — permanently poisoned. Validate before writing.
  (c) The resume path warned "this container publishes no ports" for a pre-v4
  container but still passed `MOSH_PORT*` on the exec, so `launch.sh` printed
  `Serving: http://localhost:<base>` and `config/CLAUDE.md` told Claude that port was
  reachable — directly contradicting the warning three lines above. The port env is
  now blanked on that path. Note it is blanked to a one-element array rather than
  `()`, because `"${empty[@]}"` under `set -u` errors on bash 3.2.

- **The launch banner scrolls away on a new container.** Claude Code update,
  provisioning and plugin installs all print after the host's port table, so
  `launch.sh` repeats the essentials immediately before `claude` starts. That is why
  the port info is printed twice rather than once.

- **`mosh fresh` cannot be followed by `mosh ports` in the same terminal** — `fresh`
  ends by attaching Claude Code, so the terminal is occupied until `/exit`, at which
  point the container stops. Use a second terminal, or just read the two port lines
  printed during launch. (Caught by the user; the first verification sequence written
  this session was wrong.)

- **Resume-path gating uses the `mosh.version` label, not `podman inspect` of port
  bindings.** The label is already read a few lines earlier and cannot misreport
  because of a runtime-specific inspect field name; a bad Go template would have
  silently produced a false "publishes no ports" warning on a container that has them.

- **Bash 3.2 compatibility matters.** The shebang is `#!/usr/bin/env bash`, which on
  macOS may resolve to `/bin/bash` 3.2, where `"${arr[@]}"` on an empty array under
  `set -u` errors. New code avoids empty-array expansion and associative arrays.

- **The `.ports` lock is a `mkdir` mutex** with a trap on `EXIT INT TERM`. `mkdir` is
  atomic on both macOS and Linux. Verified with 20 parallel allocations.

## Session Handoff — 2026-09-16 18:50

### >>> START HERE — still unverified <<<

The port feature is **merged to `main`**, but three checks from the previous handoff's
checklist never ran. None blocks use of the feature; each is cheap to close
opportunistically. Do not re-run Tests 1, 2, 4 or 5a — they passed this session.

**Test 3 — `mosh fresh` preserves the slot.** From the mosh-pit project:

```bash
mosh ports          # note the slot
```

`/exit`, `mosh fresh`, then `mosh ports` from a *second* terminal (the first stays
occupied until Claude exits, and exiting stops the container).
**Pass:** same slot, same base. Already covered by last session's allocation harness
(idempotent re-lookup), so this is real-environment confirmation, not new ground.

**Test 5b — slot reclamation.** Delete a line from `.ports` whose container is gone,
launch a brand-new project, confirm it claims the freed slot. Needs a container to
actually be missing — run it the next time one genuinely goes away.

**The `(stale — no container)` branch of `mosh ports list`.** Never executed: all four
registered containers were active. Same precondition as Test 5b, so they close together.

### Completed This Session

- **Ran the port verification checklist. Four of five tests pass.**
  - **Test 1 (ports publish and serve):** pass. Server on `0.0.0.0:$MOSH_PORT` in the
    mosh-pit container, reachable at `http://localhost:20020` on the host.
  - **Test 2 (no collision between projects):** pass — the property the whole design
    exists for. `cc-v2ig` (20010) and `cc-mosh-pit` (20020) served simultaneously, each
    its own files.
  - **Test 4 (loopback trap is real):** pass. Bound to `127.0.0.1`, the host URL refuses.
    Confirmed from inside the container that `127.0.0.1:3000` returns 200 while the
    container's own IP (`10.88.0.24:3000`) refuses — podman forwards the published port
    to the container's network interface, not its loopback. The `config/CLAUDE.md`
    warning earns its place.
  - **Test 5a (registry inspection):** pass. All four projects `active`, slots distinct
    and sequential (0-3 → 20000/20010/20020/20030).
  - **Test 3:** not run. See START HERE.

- **Merged `feat/port-allocation` into `main`** (fast-forward `6b9377d..b507e3a`) and
  pushed. Branch left in place, not deleted.

- **Diagnosed why Fable showed a 200K context window** while Opus showed 1M, and
  verified a fix end to end. Findings, in the order they matter:

  - **The gateway is not the constraint.** Probed with deliberately oversized prompts —
    these fail validation before inference, so they cost nothing. Real backend ceilings:
    `claude-opus-5` 1M, `claude-fable-5-1` 1M, `claude-sonnet-5` 1M,
    `claude-haiku-4-5` **200K**. Fable's 1M applies with or without the
    `context-1m-2025-08-07` beta header.
  - **The 200K was Claude Code's own accounting.** It sizes the window from an internal
    model registry keyed on canonical names. A prefixed gateway ID (`itl-airms/…`) matches
    nothing, so it falls into a path it labels `source: "unknown-model"` and assumes a
    default window — then auto-compacts against that assumption.
  - **`[1m]` is an internal identifier, never a wire value.** Claude Code carries the
    model as `…claude-opus-5[1m]` for window accounting and display, and builds the HTTP
    request from a separate `canonicalModel` field. The gateway **403s** the suffixed
    string if sent literally, which is why the display name and the wire name differ.
  - **Why Opus worked and Fable didn't:** the registry marks Opus 5 `supports_1m_suffix`,
    so Claude Code appends `[1m]` itself **when resolving the startup default model only**
    (see the 2026-09-18 entry — this is narrower than it first appeared). Fable 5.1 and
    Sonnet 5 are marked `native_1m` *without* `supports_1m_suffix` — correct for a
    first-party ID, useless for a prefixed one that never matches the entry.
  - **Verified fix**, run end to end in this container:
    `ANTHROPIC_DEFAULT_FABLE_MODEL='itl-airms/claude-fable-5-1[1m]' claude -p … --model fable`
    returned `contextWindow: 1000000`, `canonicalModel: claude-fable-5-1`, HTTP 200.

### Current State
- Branch: `main`, clean, pushed. `feat/port-allocation` still exists at the same commit.
- Last checkpoint: this journal entry.
- Tests: no suite in this repo. Port feature verified manually — 4 of 5, see START HERE.
- Fable is working again (no longer 429s); the quota block from prior sessions is gone.

### Next Steps
1. **Apply the Fable/Sonnet context fix** in `~/.zshenv` — not yet done:
   ```bash
   export ANTHROPIC_DEFAULT_FABLE_MODEL='itl-airms/claude-fable-5-1[1m]'
   export ANTHROPIC_DEFAULT_SONNET_MODEL='itl-airms/claude-sonnet-5[1m]'
   export ANTHROPIC_DEFAULT_OPUS_MODEL='itl-airms/claude-opus-5[1m]'
   ```
   Leave Haiku bare — its real ceiling *is* 200K, so a suffix would make Claude Code
   believe 1M and skip compaction until the API hard-errors.
   **Opus DOES need the tag** — an earlier version of this entry said it did not, which
   was wrong and cost a session. Claude Code appends `[1m]` only when resolving the
   *startup default* model. An explicit `/model opus` resolves to the bare gateway ID and
   silently drops to 200K for the rest of the session; `/clear` does not restore it.
   Measured in-container:
   `/model opus[1m]` → 1,000,000 · `/model opus` → 200,000 ·
   `/model opus` with the tag in the env var → 1,000,000.
   Requires `mosh fresh` — the tier aliases enter via `--env-file` at `podman run`, and
   the resume path (`mosh:733-734`) re-passes only `MOSH_PORT*` and `MOSH_NEW_SESSION`.
   For the current session without a rebuild: `/model fable[1m]`.
2. Carry-forward: exercise `/model sonnet`, `/fast` and a `web-researcher` subagent call
   to prove those aliases resolve. Opus and Fable are now both confirmed working.
3. Carry-forward: `mosh fresh` remaining project containers for the gateway env, the
   API-key approval, Fable, and now ports.
4. Consider deleting `feat/port-allocation` now that it is merged.

### Open Questions / Blockers
- None. The Fable 429/quota blocker from prior sessions has cleared.

### Relevant Context — things worth not rediscovering

- **`mosh fresh` is safe for session continuity.** `cmd_fresh` is `podman rm -f` followed
  by `cmd_launch` (`mosh:954-980`) — it never touches the named volume, so `~/.claude`,
  the session history and `last-session-id` survive and the relaunch resumes the same
  conversation. Worth knowing before hesitating to run it.

- **Don't trust the gateway's `/v1/models` for context windows.** It reports
  `max_input_tokens: 200000` for *every* model, including Opus 5, which the oversized-prompt
  probe disproves. It is the first place anyone would look and it is wrong. The probe is
  the reliable method, and it is free: an over-limit prompt 400s at validation, unbilled,
  and the error names the real ceiling.

- **Output is capped at 64000 on the gateway** for Opus 5, Fable 5.1 and Sonnet 5 (Haiku
  8192). That happens to equal Claude Code's own default, so it only bites if
  `CLAUDE_CODE_MAX_OUTPUT_TOKENS` is raised above 64K expecting the models' 128K upper.

- **Compaction is client-side and driven by the assumed window.** Claude Code computes
  `effective_window` (clamped to the model window) and fires compaction at
  `effective_window` minus a summary buffer. So a wrong window assumption doesn't merely
  mislabel the UI — it discards context early. Relevant escape hatches:
  `CLAUDE_CODE_MAX_CONTEXT_TOKENS`, `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT`,
  `CLAUDE_CODE_AUTO_COMPACT_WINDOW`. Prefer the per-model `[1m]` tag over
  `CLAUDE_CODE_MAX_CONTEXT_TOKENS`, which applies to whatever model is active and would
  wrongly claim 1M for Haiku.

- **A model switch re-resolves the window at runtime**, so `/model fable[1m]` widens the
  current session without a restart. `/autocompact` is clamped to the model window and can
  only lower it.

- **Fable 5.1 cache reads are $0.25/MTok against $10/MTok fresh input** — a 40× spread, and
  specific to 5.1 (plain Fable 5 has no such discount). Prompt-prefix stability is worth
  far more on Fable than on Opus. Its thinking is also always on, so `effort` is the
  spend lever, not context size.

- **`pkill -f "http.server"` kills the shell running it**, because the pattern matches that
  shell's own command line. Cost a test server and an exit-144 mystery this session. Use
  a bracketed pattern (`'[h]ttp\.server'`) or kill by PID.

## Session Handoff — 2026-09-18

### Completed This Session

- **Found the real scope of the `[1m]` behaviour, correcting the 2026-09-16 entry.**
  Claude Code appends `[1m]` only when resolving the **startup default** model. Any
  explicit `/model` switch resolves to the bare gateway ID and silently drops the session
  to a 200K window for good. Hit in a live container: Opus at 1M → `/model fable` → work →
  `/clear` → `/model opus` → stuck at 200K. `/clear` is unrelated and cannot restore it.

  Measured in-container with `claude -p --output-format json`:

  | Model argument | Resolves to | contextWindow |
  |---|---|---|
  | `opus[1m]` | `itl-airms/claude-opus-5[1m]` | 1,000,000 |
  | `opus` | `itl-airms/claude-opus-5` | 200,000 |
  | `itl-airms/claude-opus-5` | `itl-airms/claude-opus-5` | 200,000 |
  | `itl-airms/claude-opus-5[1m]` | `itl-airms/claude-opus-5[1m]` | 1,000,000 |
  | `opus`, with `[1m]` in `ANTHROPIC_DEFAULT_OPUS_MODEL` | `itl-airms/claude-opus-5[1m]` | 1,000,000 |

  That last row is why the env fix matters: with the tag in the variable, *every* path
  resolves to 1M, including a plain `/model opus`.

- **Corrected the 2026-09-16 handoff in place**, which advised that Opus needed no env
  change. It did. Left wrong, it would have reproduced this exact failure.

### Current State
- Branch: `main`, clean, pushed. Port feature merged; verification status unchanged from
  the 2026-09-16 entry (Test 3, Test 5b and the `(stale)` branch still open — see that
  entry's START HERE).
- No code changed this session; journal corrections only.

### Next Steps
1. Unchanged and still not done: apply the three `[1m]` exports in `~/.zshenv`, then
   `mosh fresh` each container. See the 2026-09-16 Next Steps for the exact block.
2. Everything else carries forward from the 2026-09-16 entry.

### Open Questions / Blockers
- None.

### Relevant Context — things worth not rediscovering

- **Recovering a session that has dropped to 200K:** `/model opus[1m]` (or the full
  `/model itl-airms/claude-opus-5[1m]`). A model switch re-resolves the window live, so
  no restart and no `mosh fresh` is needed. Both forms verified.

- **The failure is silent.** Nothing warns that the window shrank; it just starts
  auto-compacting four-fifths early. If a long session begins compacting sooner than
  expected, check the model string in `/status` before assuming anything else.

- **No model is persisted to disk in this setup** — `settings.json` has `"model": null`
  and `~/.claude.json` stores no model string anywhere. Model selection is pure session
  state, so a bad selection is never sticky across a restart and there is no file to
  hand-edit to fix one.

## Session Handoff — 2026-10-29 14:12

### Completed This Session

- **Found why plugin installs failed after a Claude Code update, and fixed it in `mosh`.**
  Not a Claude Code regression — `claude plugin install` works fine on 2.1.292 and the CLI
  surface is unchanged. The cause is that **`mosh` never registered a plugin marketplace**
  (`grep marketplace mosh config/launch.sh` → no hits). `claude plugin install
  name@marketplace` resolves the marketplace from the container's `~/.claude` volume, so on
  a volume that has never had one registered, *every* install fails:

  ```
  ✘ Failed to install plugin "code-review@claude-plugins-official":
    Plugin "code-review" not found in marketplace "claude-plugins-official".
  ```

  That all-or-nothing shape matches the reported symptom ("failed to install any of them")
  better than a partial failure would.

- **Three changes to `mosh`** (uncommitted, in the working tree):

  1. **`register_marketplaces()` + `PLUGIN_MARKETPLACES` array** — registers marketplaces
     before any install. Idempotent (~0.7s when already present), so it runs unconditionally
     rather than behind a check. This is the actual bug fix.
  2. **Failures are loud** — `install_plugins()` collects failures, reports them via `error`
     with names, returns non-zero. New-container path now prints `Setup complete, but some
     plugins failed to install` instead of a clean "Setup complete." The old silent yellow
     `warn` is precisely how a five-plugin wipeout scrolled past unnoticed.
  3. **`heal_plugins()` on the reuse path** — the existing-container branch previously ran
     `start` → `exec launch.sh` → `return` and never touched plugins, so a volume that lost
     its state stayed broken on every future launch. Now gated on a ~0.6s
     `plugin list --json | jq length` probe; the full install pass runs only when state is
     actually missing. Repair failure warns and continues rather than blocking the session.

  Also added `</dev/null` to the install call — a marketplace-declared confirmation prompt
  on non-TTY stdin would otherwise hang the launch.

- **Updated `README.md`** with the marketplace-ordering requirement and the self-heal behaviour.

### Current State
- Branch: `main`. **Uncommitted**: `mosh` (+120/-11), `README.md` (+6).
- Last checkpoint: `7517423` — Correct [1m] guidance: Opus needs the tag too.
- Tests: **No test suite exists in this repo** — nothing to run. Verification was
  `bash -n` (clean), `shellcheck` (3 warnings, all pre-existing at lines 508/617/1028,
  none in new code), and a stubbed-runtime harness covering: happy path, single-plugin
  failure, marketplace-registration failure, heal-skip when healthy, heal-triggers when
  empty, heal-failure-continues, missing per-project `plugins.txt`, and survival under
  `set -e`. Plus the original bug end-to-end: against a virgin `CLAUDE_CONFIG_DIR` the old
  call fails, `install_all_plugins` on that same dir installs all five.
- Live container's real plugin state: all five reinstalled and enabled.
- Backup of the pre-edit script at `/tmp/mosh.orig` (ephemeral — gone on container restart).

### Next Steps
1. **Commit the two modified files** — the user was asked and the session ended before
   answering. Suggested message: `Register plugin marketplaces before installing`.
2. **Verify against a genuinely fresh container**: `mosh fresh` and confirm all five
   plugins install on first launch. Everything so far was verified via isolated
   `CLAUDE_CONFIG_DIR`s, not a real container lifecycle.
3. Consider making `mosh update` (mosh:~1012) check plugin state — see Blockers.

### Open Questions / Blockers

- **The 2.1.289 → 2.1.292 sequence is still unexplained.** `known_marketplaces.json` had
  `lastUpdated: 13:40:17` and the plugin cache was fully populated with all five, yet
  `installed_plugins.json` was `{"version":2,"plugins":{}}` at session start. *Something*
  registered the marketplace and populated the cache **after** `install_plugins` had already
  failed. Leading hypothesis (unproven): Claude Code's own startup resolves `enabledPlugins`
  from the synced `settings.json`, which would also explain why plugin skills were available
  in-session despite an empty install registry. If plugins vanish again after an update, start
  here. The self-heal now papers over it, but does not explain it.

- **`mosh update` still has the drift gap.** It updates Claude Code in a stopped container
  and exits without touching plugins. The binary lives on the **ephemeral overlay**, plugin
  state on the **persistent volume**, so the two drift independently. The new self-heal
  catches it on the next `mosh` launch, but only after the fact.

### Relevant Context — things worth not rediscovering

- **The ephemeral/persistent split is the root structural issue.** Verified via `df`:
  `~/.claude` is a named volume on `/dev/vda4` (persists); `~/.local/share/claude/versions/`
  is on the overlay (does not). Both `2.1.289` (Oct 5, image layer) and `2.1.292` (Oct 7,
  the update) sat on the overlay. Any future "state disappeared after an update" bug should
  be checked against this split first.

- **v1→v2 schema migration was investigated and ruled out.** The new binary *silently
  ignores* v1-shaped `installed_plugins.json` — no error, just "No plugins installed" —
  which looks exactly like the bug. But 2.1.289 already writes v2 (confirmed by running the
  old binary against an isolated config dir), so this was not the cause here. Worth
  remembering as a failure mode: the silence makes it easy to misdiagnose.

- **A marketplace dir that exists but is not a valid git clone does *not* break installs.**
  Tested explicitly; it succeeded. An earlier "corrupted installLocation" warning seen in
  testing was a red herring from a pointed-elsewhere `installLocation`, not the real failure.

- **Useful probes:** `claude plugin list --json | jq length` is ~0.6s and is what
  `heal_plugins` gates on. A re-install of an already-present plugin is ~2.5s, which is why
  the probe exists rather than just re-running installs every launch.

- **`bash -lc` resolves `claude` correctly** in this container (login shell keeps
  `~/.local/bin` on PATH) — checked, because `heal_plugins` depends on it. `jq` is at
  `/usr/bin/jq`.

- **Methodology note:** the first diagnosis this session was wrong. It was presented as a
  container-*build*-time issue; the user corrected that it happens when starting an
  *existing* container that updates Claude Code before launching it. That correction is what
  surfaced the reuse-path gap (fix #3) — the build path alone would not have explained a
  recurring failure.

## Session Notes — 2026-11-10 22:40

Investigating a startup warning about asterisk permission rules (see below) turned up an
unrelated and more consequential gotcha. No code changed this session; findings only.

### GOTCHA: `Write(path)` deny rules silently do nothing

**A deny rule of the form `Write(some/path/**)` has no effect — in any permission mode.**
It does not error, does not warn, and does not appear anywhere as a misconfiguration. It
simply never matches, so a path you believe is fenced off is fully writable.

Official docs state it plainly, under "Write(path), Glob(path), and Grep(path) rules don't
match" (https://code.claude.com/docs/en/permissions): file-path permission checks are
evaluated against **`Edit` and `Read`** rules only. A path inside `Write(...)`, `Glob(...)`
or `Grep(...)` is never consulted.

Measured directly on 2.1.292, with `allow: ["Write"]` present so the deny rule is the only
thing that could block:

| Rule | default mode | `--dangerously-skip-permissions` |
|---|---|---|
| `deny: ["Write"]` (bare name) | blocks | **blocks** |
| `deny: ["Write(**)"]` | no effect | no effect |
| `deny: ["Write(//abs/path/**)"]` | no effect | no effect |
| `deny: ["Edit(subdir/**)"]` | blocks | **blocks** |

**To actually fence off a path, write the rule against `Edit` and `Read`, never `Write`.**

Two further points worth keeping:

- **Bare-name denies survive bypass mode.** `deny: ["Write"]` removes the tool from the
  model's context entirely — the tool reports `No such tool available: Write. Write is
  disabled for this session, in subagents as well as here.` This happens before any
  permission check runs, so `--dangerously-skip-permissions` cannot undo it. Verified for
  `WebSearch` too: it is present in the tool list without the rule and absent with it, under
  bypass mode. So the `deny: ["WebSearch"]` in `config/settings.json` **is** enforced in our
  containers, despite `launch.sh:204` always passing `--dangerously-skip-permissions`.
- **A working path deny also survives bypass mode.** `Edit(e1/**)` blocked under
  `--dangerously-skip-permissions`, with `permission_denials: ["Edit"]`. Bypass mode is not
  a blanket override of deny rules.

### The startup warning that prompted this — not a concern

User saw a message in another project about asterisk permission patterns. It is the
"has a wildcard before the rest of the command" advisory, added in **v2.1.246**
(https://code.claude.com/docs/en/errors). Reproduced verbatim on 2.1.292:

> Permission allow rule (settings.json): Bash(git * main) has a wildcard before the rest of
> the command, so it also matches any options inserted at that position and approves them
> without a prompt. For git, options such as -c and --exec-path can run arbitrary commands.
> Replace that * with the exact value you mean, or only use * after the subcommand (for
> example Bash(git status *)).

- **It is informational only.** Docs: "Claude Code keeps the rule and changes nothing about
  how it matches." No deprecation, no migration, no behavior change. A full search of the
  official CHANGELOG (~1.19M chars) found no entry changing `Tool(*)` semantics, and no
  announced future change.
- **Our `(*)` rules do not trigger it.** Tested `Bash(*)`, `Edit(*)`, `Read(*)` — silent.
  It fires only when `*` precedes a later word that determines the command. `Bash(git * main)`
  and `Bash(git -C * status *)` both fire; the recommended `Bash(git status *)` is silent.
- **`Tool(*)` is documented as equivalent to bare `Tool`** and confirmed by test:
  `Write(*)` permitted top-level, subdirectory, and outside-the-working-directory writes,
  while a scoped `Write(src/**)` control correctly denied the outside write. The `*` is a
  whole-tool wildcard, *not* a gitignore single-segment pattern.
- Scanned every settings file reachable from this container — the global, the repo
  template, and `.claude/settings.local.json`. **None contains a triggering rule.** The
  warning names its source file, so the message itself identifies the culprit project.

### Relevant Context — methodology

- **`Read` is auto-approved regardless of the allow list.** Any permission experiment built
  on Read proves nothing; use `Write` or `Edit`, which are actually gated. Cost one full
  round of meaningless results this session.
- **Always include an `allow` rule when testing a `deny` rule.** With an empty allow list, a
  block in default mode comes from "nothing is allowed," not from the deny rule. This
  confound produced a wrong conclusion twice — first that bypass mode defeats path denies,
  which it does not. The variable was the tool (`Write` vs `Edit`), not the mode.
- **Watch for silent tool fallback.** An early test showed a file created despite
  `deny: ["Write"]` and looked like the deny had failed. It had not — Write was genuinely
  gone and Claude wrote the file with Bash instead. Deny both tools, or forbid the fallback
  in the prompt, before reading anything into the end state.
- **Isolate with `CLAUDE_CONFIG_DIR=/tmp/...`.** Honored correctly, and keeps real settings
  untouched. Confirm the dir is actually loaded first: a bogus rule like `deny: ["Bsh"]`
  prints "matches no known tool — check for typos" in both modes, which proves the file was
  read.

### Podman major-version upgrade — volume backup procedure

Prompted by a pending Podman major version bump that recommends discarding
containers. Written up in full at **`docs/volume-backup-restore.md`**; summary here.

- **`mosh fresh` alone is safe.** It removes a container and rebuilds it, and never
  touches volumes — there is no `volume rm` or `volume prune` anywhere in `mosh`.
- **The real risk is `podman machine`.** On macOS the volumes live inside the Podman
  VM, not on the Mac filesystem. A machine reset or re-init during the upgrade
  destroys every volume: OAuth credentials, session history, resume pointers, and
  the dcg/playwright sentinels. `.ports` is in the repo and survives.
- **`podman volume export` is unavailable here** — "cannot use command
  `podman volume export` with the remote podman client", because the macOS CLI is a
  remote client talking to the VM. Use the throwaway-container tar pattern in the
  doc (the same trick `cmd_dcg` uses to reach into a volume).
- **Restore needs `-i`** on `podman run`, or stdin is not connected and the restore
  silently succeeds while reading nothing.
- **Restore needs the image to exist**, so run `mosh build` (or one `mosh fresh`)
  before restoring after a machine reset.

Verified: `tar -cf - -C /v .` captures dotfiles correctly in the `claude-dev` image
(GNU tar 1.34). NOT verified: the `podman run` wrappers end to end, since podman is
not available inside the container. A 0-byte tar is the symptom to watch for.

### BUG FIXED: `.oauth-creds` volume was owned by root

Found while checking whether `mosh-oauth-creds` was worth backing up before the
Podman upgrade. It was empty — and would have stayed empty even under OAuth.

`Containerfile` created only `/home/claude/.claude` before its `chown -R`, so Podman
auto-created the `.oauth-creds` mountpoint as `root:root`. Podman never chowns a
volume once it has content, so it stayed unwritable by the container user (uid 1001).
Confirmed in the live container: `touch` → `Permission denied`, and
`root:root 1755 /home/claude/.oauth-creds` against `claude:claude 755` for `.claude`.

**Latent, not active.** Since the v3 gateway migration, auth is `ANTHROPIC_API_KEY`
from `.env`, which writes no credentials file — so the `cp` in `launch.sh:229` was
guarded by a condition that is never true. Under OAuth it would have failed every
launch, **silently**: bare `cp`, no error handling, and `launch.sh` deliberately runs
without `set -e`. Symptom would have been re-authenticating in every project forever
with nothing explaining why.

Fixed:
- `Containerfile` — create `/home/claude/.oauth-creds` before the `chown -R`.
- `config/launch.sh` — report a failed credential save, printing the directory's real
  ownership and the remedy, instead of swallowing it. Exits 0 so it can never abort a
  launch.

Only affects **new** volumes. An existing root-owned `mosh-oauth-creds` survives an
image rebuild; `podman volume rm mosh-oauth-creds` to recreate it (safe while empty).

Tested: failure path prints the warning and returns 0; success and no-op paths are
silent; `shellcheck` and `bash -n` clean (three pre-existing notes, none in new code).

**Upshot for the upgrade:** credentials are NOT at risk — `.env` lives in the repo on
the host. Only session history, the resume pointer, and the dcg/playwright sentinels
are volume-only. User does not rely on session history (uses JOURNAL.md for
continuity), so the plan is simply: upgrade, `mosh fresh` per project, no backup.

### FIXED: `deny: ["WebSearch"]` was disabling search everywhere, including subagents

> **Correction (2026-11-12):** removing the deny did **not** make search work. The check
> below only confirmed that WebSearch *appeared in the tool list*. It never ran a search.
> Every real WebSearch call fails with a Vertex org-policy error
> (`constraints/vertexai.allowedPartnerModelFeatures … disallowed feature web_search`),
> in the main session and in subagents. So the original note, "blocked on this model",
> was right, and the deny was redundant. Searching works by fetching a Bing results page
> with WebFetch or curl. See the 2026-11-12 handoff.

The CLAUDE.md policy said WebSearch was "blocked on this model" and to delegate searches
to the `web-researcher` subagent. Both halves were wrong, and the workaround could never
have worked.

**Cause.** `config/settings.json` carried `deny: ["WebSearch"]`. A bare-name deny removes
a tool from the model's context *before* any permission check, and it applies to
**subagents as well as the parent**. So the `web-researcher` subagent — whose own
definition declares `tools: WebSearch, WebFetch, Read` — came up with only
`WebFetch, Read`. An agent file cannot grant back what a deny rule strips.

**Consequence.** Every "web search" this setup has ever done was actually `WebFetch`
against URLs guessed from the model's prior knowledge. A probe agent confirmed this from
its own side: 8 WebFetch calls, zero WebSearch, and it said so plainly when asked.

**Fix (both propagate to every container on next launch — no `mosh fresh` needed, since
`launch.sh:28` re-copies `settings.json` and `CLAUDE.md` from the read-only `/mosh-config`
mount on every launch, and all containers mount the same repo `config/`):**
- `config/settings.json` — `deny` is now `[]`.
- `config/CLAUDE.md` — "Web Search Policy" replaced with "Web Research": use WebSearch
  directly; `web-researcher` is now a context-management choice, not a capability
  workaround.

**Verified after the change**, with the new config in an isolated `CLAUDE_CONFIG_DIR`:
parent tool list includes WebSearch; the `web-researcher` subagent reports
`WebSearch, WebFetch, Read`.

### WebFetch reliability — the summarizer is a small model

WebFetch does not return the page; it returns a *summary* produced by a small fast model,
which misreads values silently. Observed: a GitHub release page's publish date came back
as "November 10, **2024**" when the real value was `2026-11-10T20:01:54Z` — off by two
years, with no indication anything was wrong. Caught only by re-fetching the raw API JSON
and asking for the literal field.

Mitigations now written into `config/CLAUDE.md` under "Getting reliable results out of
WebFetch": fetch raw JSON/API endpoints rather than rendered HTML, name the exact field
and demand it verbatim, give the model an explicit "NOT PRESENT" escape hatch, re-fetch
anything load-bearing with a differently-worded prompt, prefer primary sources over
aggregators, use `offset` on long pages, and treat returned URLs as unreliable even when
the substance is right (a search returned `github.com/podman-container-tools/podman`,
which does not exist, alongside a correct version number).

### Podman 6 upgrade — macOS does NOT require recreating the machine

Verified directly against `api.github.com/repos/containers/podman/releases/tags/v6.0.0`
(published `2026-06-24T17:38:25Z`), quoting the release body:

- "Volume mounts on existing `podman machine` VMs **on Linux** have been broken by this
  change, and the VM will need to be recreated." — **Linux only.**
- "The default `podman machine` provider on Macs has been changed to `libkrun`." …but:
  "The provider set in the configuration only determines the provider used by
  **newly-created VMs**, and can be overridden by the new `podman machine init
  --provider` option."
- "Starting Podman 6 when the BoltDB database is in use will have Podman attempt an
  automatic migration from BoltDB to SQLite."

So on macOS the existing `applehv` VM is not force-recreated, which means **the volumes
inside it survive** and the earlier machine-reset worry in `docs/volume-backup-restore.md`
is overstated for this platform. Other v6.0.0 breaking changes, none of which apply here:
Intel Macs dropped (this host is Apple Silicon), cgroups v1, iptables→nftables,
CNI→Netavark, slirp4netns→Pasta. Latest release at time of writing: v6.2.0, published
`2026-11-10T20:01:54Z`.

Caveat: `podman.io/blog` 404s, so this rests on the release notes alone.

## Session Handoff — 2026-11-12 21:50

### Completed This Session

Reviewed the global CLAUDE.md and UADF against Anthropic's current guidance (the Fable 5.2
and Opus 5.5 prompting guides, Claude Code's memory, best-practices and skills docs, and
Lydia Hallie's talk "Rethinking Claude Code Best Practices", whose transcript is in
`docs/references/`). The guidance comes down to: keep only what Claude can't learn from the
code, rewrite "never/always" rules with their scope and reason, and delete cautions whose
reason no longer holds. Branch `chore/instruction-review`, merged to `main`:

- `954e60a` Web search: the WebSearch tool is **blocked**, and the 11-10 "fix" was wrong
  (correction added to that entry below). Searching works by fetching a Bing results page.
- `ab09257` Global `config/CLAUDE.md` 154 → 98 lines.
- `61b335c` Older journal entries moved to `JOURNAL_ARCHIVE.md`.
- `7b55f48` Talk transcript added.
- `ab087da` UADF v4.0.0: moved from `github.com/mfaughn/UADF` into `config/uadf/`. The
  commands are now four skills that run only when typed. `launch.sh` copies them into
  containers, and `config/uadf/install-host.sh` symlinks them on the host. See
  `config/uadf/CHANGELOG.md`.
- `75cb87b` New project `CLAUDE.md`, holding the facts the journal kept repeating.
- `669bce7` Removed the v2 UADF README and the unused `config/templates/`. Also deleted the
  `uadf/` clone, which was in sync with GitHub.

### Current State
- Branch: `main`, pushed to origin. Last commit: the journal update after `b06773f`.
- Verification:
  - `/uadf-start` ran correctly via `claude -p` with an isolated `CLAUDE_CONFIG_DIR`.
  - The container copy and host symlink installs were tested in temp dirs.
  - `shellcheck` and `bash -n` are clean apart from 3 older notes in `launch.sh`.
  - `/uadf-handoff` has **not** been run yet. Its first real use is the test.

### Next Steps
1. ✅ *Done (confirmed 11-12).* **On the host:** delete `~/.claude/commands/uadf/`, which is mounted into every
   container and would show each command twice, as `/uadf:uadf-*`. Then run
   `config/uadf/install-host.sh` if you want the skills on the host.
2. **Mostly done in mosh-pit (checked 11-12, after the handoff):** the image was rebuilt
   (`dcg` 0.16.0), this container has `NoNewPrivs: 1`, auto mode is on, packages
   installed, and the five default plugins installed. Playwright's Chromium layout had
   changed and broke the MCP; fixed in `launch.sh` (see "Update after the handoff"
   below). Still to do: recreate the other projects.
   **Rebuild and recreate, starting with one test project.** Back up the current image,
   then build, then recreate:
   ```bash
   podman tag claude-dev:latest claude-dev:pre-v5   # rollback point
   mosh build
   mosh fresh                                       # in one test project
   ```
   The rebuild changes more than the `dcg` pin: every later layer installs whatever is
   newest at build time (Playwright, `@playwright/mcp`, Chromium, Claude Code). After
   `mosh fresh`, check three things:
   - the project's `provision.sh` installed its packages, which shows `no-new-privileges`
     doesn't block `apt` as root;
   - Playwright starts, if the project uses it;
   - the status bar says "auto mode on".

   If something breaks, run `podman tag claude-dev:pre-v5 claude-dev:latest` and
   `mosh fresh` again. If it still breaks, the cause is the flag, not the new image. If all
   is well, recreate the other projects with `mosh fresh` whenever convenient. They keep
   working meanwhile, without the flag. This also covers the plugin-install test in step 5.
3. Run `/uadf-handoff` at the end of the next session and check it follows the commit
   rules: on `main` it reviews changes before writing the entry, and the journal is
   always the last commit.
4. Run `/doctor prompt-audit` (interactive) as a cross-check on the new instruction files.
5. Carried over from 10-29: test plugin installs in a fresh container (✅ done, all five
   installed), and close the plugin-drift gap in `mosh update`.

### Open Questions / Blockers
- **Search:** set up a SearXNG-backed search to replace fetching Bing pages, or ask the GCP
  admin to allow `claude-haiku-5-5:web_search`. SearXNG now runs on the host at :8888,
  but containers get "connection refused" (see "Update after the handoff").
- **Ideas from the talk, not done:**
  - ~~add a `Read(.env)` deny rule~~ (done in the security review below);
  - a `shellcheck` hook that exits with code 2 on failure;
  - ~~archive the GitHub UADF repo~~ (done 11-12: README points here, repo archived).
- ~~**`NOTES.md`** is stale in several places~~ (fixed 11-12).

### Decided After the Handoff
- **Effort stays `high`** for every model. It's Fable 5.2's default anyway; for Opus 5.5
  (default `medium`) it trades speed and cost for depth, which suits this work. Use
  `/effort medium` per session when speed matters.
- **Containers start in auto mode** (`--permission-mode auto` in `config/launch.sh`)
  instead of `--dangerously-skip-permissions`. Applies on the next `mosh` launch, without
  `mosh fresh`. Tested through the gateway: an ordinary `curl` ran without prompting, and an
  exfiltration-style command was blocked with `[Data Exfiltration]`. The classifier
  ignores `ANTHROPIC_DEFAULT_SONNET_MODEL` (the `[1m]` Sonnet 5.5 alias) and uses its
  Sonnet 5 default, which the gateway served. The `Containerfile` `CMD` was changed to match.
  It only matters after a rebuild, and `mosh` normally runs `launch.sh` instead.

- **Container security review** (commit after `53f9063`):
  - Added `--security-opt=no-new-privileges` and bumped `MOSH_VERSION` to 5. It's a
    creation-time flag, so **each project needs `mosh fresh`** to get it. Untested in a
    real container, because containers can't be created from inside one. Check that
    provisioning (`apt` as root) and Playwright still work after the first `mosh fresh`.
  - Added a `Read(.env)` deny rule, the env-file cleanup trap, and a pinned `dcg` (v0.16.0,
    which takes effect at the next `mosh build`).
  - Left out on purpose: `--cap-drop=ALL` (breaks `apt` in provisioning), `--read-only`
    (breaks self-update and installs), and resource limits (the VM caps them already).
- **Follow-ups from the review:**
  1. **GitHub PAT (user, on GitHub):** the token in every container is a *classic* PAT
     with `admin:org`, `admin:org_hook`, `admin:public_key`, `admin:repo_hook`,
     `repo`, `workflow`, `write:packages` and more, expiring 2027-11-10. Replace it with a
     fine-grained token limited to the needed repos (Contents and Pull requests R/W, no
     admin scopes).
  2. **After that:** log `gh` in by adding `export GH_TOKEN="$GITHUB_PERSONAL_ACCESS_TOKEN"`
     to `config/launch.sh`. Today `gh` is not logged in, because it reads `GH_TOKEN`; only
     git uses the token, through the credential helper.
  3. **Optional:** Podman's VM shares all of `/Users`. Limiting it to the project folders
     would shrink what a container escape reaches, but that means recreating the VM.

### Things Worth Not Rediscovering
- **The container appears to run as real root in the Podman VM** (`/proc/self/uid_map` is
  `0 0 4294967295`), and the VM can see the Mac's `/Users`. The `claude` user has zero
  effective capabilities, the default seccomp filter is on, and there's no sudo.
- **`gh repo list` returning nothing is not evidence.** `gh` isn't logged in here.
- **WebSearch is blocked by an org policy, not a settings rule.** Every call returns the
  Vertex error `constraints/vertexai.allowedPartnerModelFeatures … web_search for
  claude-haiku-5-5`, from the main session or a subagent. Tested 2026-11-12. The 11-10
  session only saw WebSearch appear in the tool list, and it never ran a search. Bing
  result pages work through WebFetch or curl; DuckDuckGo returns a CAPTCHA, and Brave
  returns 429.
- **A symlink in `/workspace` can't reach a host path outside the mounts.** It resolves
  inside the container. That's why UADF now lives in this repo.
- **`disable-model-invocation: true` skills are invisible to the model.** Asking Claude
  "what uadf skills do you have?" returns none. Test by invoking `/uadf-start` instead.
- **`mosh fresh` keeps the `~/.claude` volume, so auto memory survives it.** The journal's
  advantage is git: history, review, and other machines.
- **Why the old handoff's WIP commit rarely happened.** The soft "if there are uncommitted
  changes" step lost to Claude Code's built-in "commit only when asked" rule, and the
  journal was written *after* the git check. The new skill says that invoking it
  authorizes the commits.
- **`git mv -k` on an untracked file silently does nothing.** Use plain `mv`.

### Update after the handoff (2026-11-12, later)
- **Playwright MCP was broken in rebuilt images.** Playwright build 1254 moved the headless
  shell to `chromium_headless_shell-*/chrome-headless-shell-linux-arm64/chrome-headless-shell`.
  `launch.sh` still looked for the old `chrome-linux/headless_shell` path, so it passed
  no `--executable-path`, and the MCP fell back to full Chromium. Full Chromium crashes here
  ("Target page, context or browser has been closed"), while the headless shell works
  (tested with the MCP's own `playwright-core`). `launch.sh` now tries both layouts and
  warns if neither matches. This takes effect at the next `mosh` launch in projects with
  `mosh playwright on`. Python Playwright was never affected.
- **SearXNG isn't reachable from containers.** `host.containers.internal` resolves to
  `192.168.127.254`, but port 8888 there refuses the connection. The host server is most
  likely bound to `127.0.0.1`, and it would need to listen on an address the Podman VM can
  reach. The Cowork plugin isn't needed in containers: it starts SearXNG in its own
  container, which doesn't work from inside a container. They only need the URL.
- **`web-researcher` agent** no longer tries `WebSearch`; it searches through Bing pages,
  like the global `CLAUDE.md`.
- **GitHub PAT:** you're not planning to replace it for now. The `GH_TOKEN` follow-up
  waits on that decision.
- **UADF GitHub repo archived**, with a README notice pointing to `config/uadf/` here.
- `NOTES.md` brought up to date: web search, launch modes, MCP injection, base image,
  the Chromium layout, the prevention of bind-mount contamination, and the file inventory.
- **`mosh update` is the only way an existing container's Claude Code gets updated.**
  Plain `mosh` resumes the container without updating, because `DISABLE_AUTOUPDATER=1`
  and `autoUpdates: false` are set. Only a new container (`mosh fresh`) runs the installer.
  Checked 11-13: this container's only binary, 2.1.323, dates from its creation. The
  "drift gap" step is dropped, since `mosh update` is unused.
- **SearXNG plan (11-13):** a shared Podman network `websearch`. The plugin's `searxng-up.sh`
  (v0.1.3) now creates it and attaches SearXNG. Next: `mosh` v6 adds `--network websearch`
  to new containers, then `mosh fresh` each project and test
  `curl -s 'http://searxng:8080/search?q=test&format=json'`. Start with curl and a
  `config/CLAUDE.md` note. For MCP tools later, copy the plugin's `server/dist/server.mjs`
  into this repo rather than mounting the plugin folder.
- **mosh v6 (11-13):** new containers join the `websearch` network (created if missing;
  `MOSH_NETWORK=` opts out), and every `mosh` launch now updates Claude Code before
  checking plugins. A failed download warns and the launch continues. `mosh update`
  and new containers share the same `update_claude_code` function. The container
  `CLAUDE.md` and `web-researcher` now search through SearXNG first and fall back to
  Bing. Tested with a stub `podman` only. **Next:** `mosh fresh` one project, then check
  SearXNG with curl, a dev-server port, and the update message on a second launch.
- **mosh v6 verified on the Mac (11-13)** in a fresh project container: `curl` to
  `http://searxng:8080/search?...&format=json` returns results, port publishing works on
  the `websearch` network, and a second `mosh` launch prints "Updating Claude Code".
- **Permission slip:** an in-place `sed` edit in `c8e8507` dropped the execute bit on `mosh`
  (fixed in `703367b`). Check `git diff --summary` for mode changes after editing scripts.
- **The user's TODO list:** review default plugins; run `/doctor prompt-audit`; finish tx
  integration with the desktop app (a different project).
- **Default plugins reviewed (11-13):** dropped `code-review`, `code-simplifier`,
  `ralph-loop` and `commit-commands`; kept `frontend-design`. Built-ins (`/code-review`,
  `/simplify`, `/loop`) or the current models cover the four, and two of them depend on
  `gh`, which isn't logged in. They're removed from `default-plugins.txt` and set to `false`
  in `settings.json`, which disables them in existing containers at their next launch
  (verified with an isolated `CLAUDE_CONFIG_DIR`). TODO list item done.
- **Transmissions mailbox merged (11-13, `e011f9d`, ADR-0002 Accepted).** A desktop app
  session wrote it on `tx-transmissions`: `transmissions/` in each project, the `tx-*`
  skills and an inbox hook in every container, and `mosh tx init|status`. My review found
  two ways for a container to reach the host, both fixed in `6d44a42`: `mosh tx status`
  ran the project's own `tx.sh`, and `init.sh` wrote through symlinks. The hook announces
  unread mail on **every** prompt; the user wants that nagging. Not pushed yet (user's call).
  **Open:** whether the desktop's `tx-desktop` skill runs `tx.sh` on the Mac (then it needs
  `TX_ROOT` and a trusted copy too); a real launch test (skills appear, hook output reaches
  Claude, auto mode allows `tx.sh`); `mosh tx init` on macOS bash 3.2. The desktop app and
  the container share one working tree, so only one of them should edit at a time.
- **Transmissions question #3 closed (11-13, `146ce49`, by the desktop session).** The
  desktop runs `tx.sh` in its Linux sandbox, which can still write to every connected
  folder, so its `tx-desktop` skill now runs an embedded, checksummed copy of `tx.sh`
  (from `6d44a42`) with `TX_ROOT`, treats `PROTOCOL.md` as untrusted, and refuses mailboxes
  with symlinks. **Consequence:** any change to `config/transmissions/tx.sh` must be followed
  by updating the copy and checksum in `tx-desktop` from a desktop session. Verified that
  the checksum matches `tx.sh` on `main`.

## Session Handoff — 2026-11-13 19:36

### Completed This Session
Picked up the 11-12 handoff. The bullets added under that entry ("Update after the
handoff") give the detail; in short:

- **Rebuild and recreate checked** in this container: the image is rebuilt (`dcg` 0.16.0),
  `NoNewPrivs: 1`, auto mode is on, and the five default plugins installed. Found that
  Playwright build 1254 moved the Chromium headless shell, so Playwright MCP fell back to
  full Chromium, which crashes. `launch.sh` now finds both layouts (`c8e8507`). Not tested
  with the MCP itself; the user deferred that until they next need Playwright.
- **Docs:** `NOTES.md` brought up to date, the `web-researcher` agent stopped calling the
  blocked WebSearch tool (`c8e8507`). The GitHub UADF repo was archived, with a README
  pointing to `config/uadf/`.
- **mosh v6** (`d34e661`): every `mosh` launch updates Claude Code (before, only new
  containers did), and new containers join a shared Podman network, `websearch`, so they
  reach the host's SearXNG at `http://searxng:8080`. Search instructions now try SearXNG
  first, then Bing. **Verified on the Mac by the user:** SearXNG answers from a fresh
  container, published ports still work, and launching prints "Updating Claude Code".
- **Fixed a regression I caused:** an in-place `sed` edit dropped `mosh`'s execute bit,
  so `mosh fresh` failed with "permission denied" (`703367b`).
- **Default plugins:** dropped `code-review`, `code-simplifier`, `ralph-loop` and
  `commit-commands`, and kept `frontend-design` (`c1acbff`).
- **Transmissions mailbox merged** (`e011f9d`, ADR-0002 Accepted). A desktop app session
  wrote it: a `transmissions/` folder per project, `tx-*` skills and an inbox hook in every
  container, and `mosh tx init|status`. Review found and fixed two ways a container could
  reach the host (`6d44a42`). The desktop side then hardened its own skill (`146ce49`).
- Pushed to `origin/main`. The `tx-transmissions` branch was deleted after merging.

### Current State
- Branch: `main`, level with `origin/main`. Last commit before this entry: `5a13fcc`
  Record the desktop side's transmissions security answer.
- Nothing left uncommitted.
- Verification: no test suite. `bash -n` and `shellcheck` on every changed script
  (`mosh` and `launch.sh` keep 3 older notes each; the transmissions scripts are clean).
  The new `mosh` functions were run against a fake `podman`. The mailbox was tested end to
  end in a scratch project, and both security attacks were reproduced before the fix and
  shown blocked after. mosh v6 was confirmed on the Mac by the user.

### Next Steps
1. **Test the mailbox in a real container.** In a project: `mosh tx init`, have the desktop
   send a message, then check that the container announces it, that `/tx-inbox` processes
   it, and that auto mode doesn't block the `tx.sh` calls.
2. Run `mosh tx init` on the Mac once, to confirm it works under macOS's bash 3.2.
3. Recreate the other projects with `mosh fresh` when convenient. Until then they search
   through Bing and lack `no-new-privileges`.
4. The user's own TODO list: run `/doctor prompt-audit`; finish tx integration with the
   desktop app.

### Open Questions / Blockers
- **Lasting facts proposed for the project `CLAUDE.md`** (awaiting the user's answer):
  don't edit scripts with `sed -i` and check `git diff --summary` for mode changes; the
  desktop app and the container share one working tree, so only one should edit at a time;
  changing `config/transmissions/tx.sh` means updating the copy and checksum in the
  desktop's `tx-desktop` skill.
- Playwright MCP after the path fix is untested (deferred by the user).
- The GitHub token is still a classic PAT with admin scopes. The user isn't planning to
  replace it, so `gh` stays logged out.

### Things Worth Not Rediscovering
- **Only a new container used to get a Claude Code update.** Containers have
  `DISABLE_AUTOUPDATER=1`, so resumed containers stayed on their creation-day version until
  mosh v6. Checked from this container's single installed version and its timestamp.
- **SearXNG on the host is published only on the Mac's `127.0.0.1:8888`, on purpose**
  (no login, rate limiter off). Containers reach it through the `websearch` network on
  its internal port 8080, not through `host.containers.internal:8888`, which is refused.
- **`sed -i` here can drop a file's execute bit** (it did to `mosh`, 755 → 644).
- **Anything in `/workspace` is writable from the container, so the Mac must never run or
  write through it blindly.** That was the root of both transmissions bugs: running the
  project's `tx.sh`, and following planted symlinks. The desktop's sandbox has the same
  issue, because it can write to every connected folder.
- **Playwright's browser directory layout changes between builds**, not only the version
  number. Full Chromium crashes in these containers ("Target page, context or browser has
  been closed"); the headless shell works.
- **Setting a plugin to `false` in `enabledPlugins` disables an installed plugin.**
  Checked with `claude plugin list --json` under an isolated `CLAUDE_CONFIG_DIR`.
