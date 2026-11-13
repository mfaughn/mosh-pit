# MoshPit Session Journal

Older entries: [JOURNAL_ARCHIVE.md](JOURNAL_ARCHIVE.md).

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
