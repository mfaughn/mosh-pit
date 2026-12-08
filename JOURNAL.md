# MoshPit Session Journal

Older entries: [JOURNAL_ARCHIVE.md](JOURNAL_ARCHIVE.md).

## Session Handoff — 2026-11-13 20:15

### Completed This Session
- **Prompt audit** (`/claude-api prompt-audit`) of every Claude Code instruction file that
  loads in this project. Every path, command and environment variable they name was
  checked against `mosh`, `launch.sh`, `Containerfile` and `tx.sh`, and all exist. Two
  edits applied (`3e57aed`): `web-researcher` lost a generic "be thorough but concise"
  line in favour of the reason to be brief, and `tx-history` lost two search-strategy
  steps (its rules stay).
- **FHIR command** (`~/.claude/commands/fhir-ig-templates.md`): the user chose to keep it
  global and gave it a frontmatter `description` on the Mac. Confirmed: the skill list in
  this session now shows that description instead of `---`.
- **Three lasting facts added to the project `CLAUDE.md`** (`4045627`), closing the open
  question from the previous entry: no `sed -i` on scripts, only one of desktop app and
  container edits the shared working tree at a time, and a `tx.sh` change needs the
  `tx-desktop` copy and checksum updated. The matching auto-memory note was deleted as a
  duplicate.
- Pushed everything, including the previous handoff `53e4add`.

### Current State
- Branch: `main`, level with `origin/main` before this entry. Last commit before it:
  `4045627` Record three lasting facts in CLAUDE.md.
- Nothing left uncommitted.
- Verification: no test suite. The two prompt edits were checked by diff, with no
  file-mode changes (`git diff --summary`). The FHIR header was checked by reading the
  file's bytes and by the description appearing in the skill list.

### Next Steps
1. **Roll the new config out to the other projects:** run `mosh fresh` once in each (no
   `mosh build` needed; the image was rebuilt after the last `Containerfile` change,
   `dfbba11`). A plain launch would bring `config/`, the `tx-*` skills, the disabled
   plugins and the Claude Code update, but only `fresh` adds the `websearch` network and
   `no-new-privileges`.
2. In each project that should talk to the desktop, run `mosh tx init` on the Mac. The
   first run is also the bash 3.2 check from the last entry.
3. **Test the mailbox in a real container:** have the desktop send a message, then check
   that the container announces it, that `/tx-inbox` processes it, and that auto mode
   allows the `tx.sh` calls.
4. The user's remaining TODO: finish tx integration with the desktop app.

### Open Questions / Blockers
- Playwright MCP after the path fix in `c8e8507` is still untested (deferred by the user).
- The GitHub token is still a classic PAT with admin scopes, so `gh` stays logged out.

### Things Worth Not Rediscovering
- **The Mac's `~/.claude/commands` is mounted read-only into every container**
  (`mosh:605`). That is why the FHIR command is in every project but not in this repo, and
  why it can only be edited on the Mac.
- **A command or skill costs one line per session until it's invoked:** only its name
  and frontmatter `description` appear in the skill list. Without frontmatter, the list
  shows the first line of the file. The frontmatter is ignored if `---` is indented; the
  FHIR edit first failed that way. Windows line endings parse fine.
- **This container's loaded config is older than `config/`.** It hasn't been launched
  since mosh v6: its `CLAUDE.md` says to search with Bing only, its `web-researcher`
  still lists `WebSearch`, it has no `tx-*` skills, and the four dropped plugins are still
  enabled. Checked by `diff` against `config/`. Any `mosh` launch fixes all of it.
- **Plugin issues are moot here:** the four dropped plugins are disabled through
  `enabledPlugins: false` in `config/settings.json` (`c1acbff`) at the next launch. The
  audit had found real bugs in them (for example, commit-push-pr's allowlist uses
  `git checkout --branch`, a flag that doesn't exist).

## Session Handoff — 2026-11-13 23:00

This entry covers two sessions: one before the user resized the Podman VM, and one after.

### Completed This Session
- **Podman VM resized to 32 GB** (done by the user on the Mac). A JVM project in another
  mosh container needed 12 GB, but the VM had Podman's default of about 2 GB. `mosh`
  sets no per-container memory limit (`podman run` at `mosh:945` passes no `--memory`),
  so every container shares the VM's memory. Confirmed afterwards: `free -m` in this
  container shows 32011 MB.
- **`SETUP-GUIDE.md` sizing section** (`2c94b1a`): the install step now uses
  `podman machine init --memory 32768`, and a new section, "Sizing the Podman VM", gives
  a budget per project and the resize commands.
- **Claude Code update skipped when it's already current** (`0361864`).
  `update_claude_code` in `mosh` used to pipe `claude.ai/install.sh` into bash on every
  launch, and that script always downloads the full binary (about 365 MB for
  linux-arm64). It now compares `claude --version` with
  `downloads.claude.ai/claude-code-releases/latest` first. The user confirmed on a real
  launch that it skipped the download.
- **Classic renderer by default** (`4bbae51`): `"tui": "default"` added to
  `config/settings.json`. The user confirmed on a real launch.
- **Allow rules cleaned up** (`5a6e04b`): `Read(*)`, `Glob(*)`, `Grep(*)` and
  `NotebookEdit(*)` became bare `Read`, `Glob`, `Grep` and `NotebookEdit`.
- Pushed everything through `4bbae51`.

### Current State
- Branch: `main`. Last commit before this entry: `5a6e04b` Use bare tool names for the
  read-only allow rules. `5a6e04b` and this entry are not pushed.
- Nothing left uncommitted.
- Verification: no test suite. For `mosh`: `bash -n`, no new shellcheck findings
  compared with the previous commit, no file-mode change, and the new function run
  against a stubbed `podman` in four cases (versions equal, older installed, latest
  unreachable, not installed), then the user's real launch. For `config/settings.json`:
  `jq` parses it, and `claude -p` with an isolated `CLAUDE_CONFIG_DIR` loaded it with no
  warnings about `tui` or the four changed rules.

### Next Steps
1. **Decide on `Edit(*)` and `Write(*)`.** Claude Code warns that these now cover only
   the working directories, and that bare `Edit`/`Write` allows every path. Switching
   widens what Claude can edit without asking, so it's the user's call. Auto mode
   (which `launch.sh` uses) ignores broad allow rules anyway, per the project
   `CLAUDE.md`.
2. Roll the config out to the other projects: `mosh fresh` once in each (still open from
   the previous entry).
3. Run `mosh tx init` on the Mac in the projects that should talk to the desktop.
4. Test the mailbox end to end. This container now has the `tx-*` skills, so the
   container side can be tested here.

### Open Questions / Blockers
- The user may move the memory-hungry JVM work to NIST machines with far more RAM. If so,
  the VM could shrink, and the sizing example in `SETUP-GUIDE.md` would need updating.
  Connecting from a container would raise questions about network path, credentials and
  auto mode, none investigated yet.
- Playwright MCP after `c8e8507` is still untested.
- The GitHub token is still a classic PAT with admin scopes, so `gh` stays logged out.

### Things Worth Not Rediscovering
- **`launch.sh` overwrites `~/.claude/settings.json` on every launch** (single files
  are copied, `config/launch.sh:28`; only directories are merged). So any setting
  changed inside a container, such as `/tui`, is lost at the next launch. Put it in
  `config/settings.json`. This is also why Claude Code's fullscreen trial kept coming
  back: it saves `tui: "fullscreen"` whenever no `tui` value is set.
- **The `applehv` VM doesn't give memory back to macOS.** Memory it never touched stays
  with macOS. Memory it touched (including Linux file cache and a JVM heap) stays with
  the VM until `podman machine stop`. Checked in Podman's source: its `applehv` setup
  attaches no balloon device. `libkrun`, Podman 6's default for new VMs, lists
  free-page reporting in its README. Not tested on the Mac. Switching would mean
  recreating the VM, which deletes the named volumes (see
  `docs/volume-backup-restore.md`).
- **The `/tui` setting key**: `/tui default` and `/tui fullscreen` write `"tui"` to user
  settings. Found in the Claude Code binary's strings, not in docs.
  `CLAUDE_CODE_NO_FLICKER=1` forces fullscreen.
- Measured cost of an idle mosh container: Claude Code about 400 MB resident, with a
  container peak of about 865 MB in light use.

## Session Handoff — 2026-12-08 15:41

This entry covers questions answered in one long session (2026-11-20 to 2026-12-08).
Only one commit came out of it. The rest is findings and decisions still open.

### Completed This Session
- **Project `CLAUDE.md` corrected** (`1590bd0`, pushed): `launch.sh` merges
  directories but overwrites single files (`settings.json`, `CLAUDE.md`, `mcp.json`,
  `statusline.sh`), so settings changed inside a container are lost at the next launch.
- **Code Mode investigated and dropped by the user.** It can't run in this setup (see
  "Things Worth Not Rediscovering"). Nothing was changed.
- **The user's `.env` reviewed** (the user ran `cat` on it; a deny rule stops Claude
  reading it). Syntax is fine. The user still needs to make these edits, since Claude
  can't edit `.env` either:
  - delete the duplicate `GOOGLE_CLOUD_LOCATION` line;
  - update the model IDs in the comments (they show `claude-opus-5` and
    `claude-sonnet-4-6`; the live aliases are the `-5-5` models).
- **Listed the models on the NIST gateway**: 20, including `itl-airms/claude-fable-5-2`,
  `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`, plus `gemini-3.8-flash`
  and `gemini-4-argon`. The container's tier aliases already point at the newest of each
  family, so nothing needed changing.
- **NIST's AI tool policy** saved to auto memory: no software whitelist (IT flags
  installed software that needs updates), no models of Chinese origin, European models a
  gray area.
- **Docker Desktop**: checked that mosh-pit doesn't depend on it. `mosh` prefers Podman
  and never uses Compose. The user updated Docker Desktop and kept it installed.

### Current State
- Branch: `main`, level with `origin/main` before this entry. Last commit before it:
  `1590bd0` Note that launch.sh overwrites single config files.
- Nothing left uncommitted.
- Verification: the only commit is a doc change, checked by reading the diff. The
  findings below say how each was tested.

### Next Steps
1. **User edits `.env`**: the duplicate line and the stale comments listed above.
2. **Decide whether `.env` changes should apply without `mosh fresh`.** Today `.env` goes
   only to `podman run --env-file` at container creation (`mosh:608`); a resumed container
   gets `podman start` plus `podman exec` with no `.env` at all. Options offered:
   (1, recommended) also pass the resolved `.env` to `podman exec` at `mosh:909` and
   `mosh:1026`, the way the port variables already are, about ten lines; removed
   variables would still need `fresh`. (2) Option 1 plus blanking removed variables.
   (3) Leave it as is.
3. **Test Codex against the user's Azure OpenAI endpoint.** Needs `mosh fresh` in this
   project (the container doesn't yet have `AZURE_SUBSCRIPTION_KEY_1`), then the
   endpoint URL and a deployment name from the user. Test a plain request and a tool call
   against `/responses`. If the URL is `*.azure-api.net` (Azure API Management), the key
   goes in an `Ocp-Apim-Subscription-Key` header (Codex: `env_http_headers`) rather
   than `env_key`.
4. Still open from the previous entry: the `Edit(*)`/`Write(*)` decision, `mosh fresh`
   in the other projects, `mosh tx init`, the end-to-end mailbox test.

### Open Questions / Blockers
- **The Google variables in `.env` won't be enough to use Vertex from a container.**
  `GOOGLE_CLOUD_PROJECT` isn't forwarded, and `mosh` mounts gcloud credentials only
  when Claude Code itself is in Vertex mode (`mosh:612`); this container has no
  `~/.config/gcloud`. It's unknown what in the containers needs them. Mounting
  credentials separately would be a `mosh` design change.
- **Every key in `.env` reaches every container** (Azure, RHCAT, HL7 Jira/Confluence/Zulip,
  GitHub), because `.env` is shared. Per-project variables don't exist. Raised, no
  decision.
- Playwright MCP after `c8e8507` is still untested. `gh` stays logged out (admin-scoped
  PAT).

### Things Worth Not Rediscovering
- **Code Mode (`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE`) needs Anthropic's own API.** Tested
  by starting real interactive sessions in a pseudo-terminal with an isolated
  `CLAUDE_CONFIG_DIR`. Through the NIST gateway, and in direct Vertex mode
  (`CLAUDE_CODE_USE_VERTEX=1`, placeholder project): *"for now it only works with the
  Anthropic API"*. With agent teams on: *"it can't be used together with agent teams
  yet"*. Under `claude -p`: *"only works in the interactive terminal"*. The child session
  inherits `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` from the parent's environment, so it
  must be `env -u`'d to test without it.
- **How `.env` forwards host variables**: `NAME=${HOSTNAME_VAR:-}` (`.env` is at the repo
  root, shared by all projects). The `${NAME:-}` form is re-read from a fresh login shell
  at each launch (`refresh_referenced_host_vars`, `mosh:507`); plain `$NAME` takes the
  launching terminal's possibly stale value. `.env.example` still shows
  `ANTHROPIC_API_KEY=$NIST_LITELLM_KEY`, the plain form. Five names are cleared before
  `.env` is read (`mosh:562`), so they can't refer to themselves. Empty values are dropped.
- **The NIST gateway speaks OpenAI's API too.** `/v1/chat/completions` and
  `/v1/responses` both answered with `itl-airms/claude-sonnet-5-5`, and a function-tool
  call through `/v1/responses` came back correctly. Tested with `curl` and the gateway
  key. Codex supports only the Responses API (its config reference, `wire_api`).
- `/v1/models` on the gateway gives the same placeholder `created` date and
  `owned_by: "openai"` for every model, so it can't tell you when a model appeared.
- **Multi-directory containers are named after all folder names**
  (`mosh ~/p/fe ~/p/be` → `cc-fe-be`), so each set of directories is a separate
  container. `new` and `fresh` take the same list.
