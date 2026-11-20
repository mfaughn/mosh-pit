# mosh-pit

`mosh` is a bash script, run on the macOS host, that gives each project its own Podman
container running Claude Code. `config/` is the Claude Code configuration shared by every
container: the global `CLAUDE.md`, `settings.json`, agents and UADF.

## Where a change takes effect

- **`config/`** is mounted read-only at `/mosh-config`, and `config/launch.sh` copies it
  into `~/.claude` on every launch. Edits apply at the next `mosh` launch, with no rebuild
  and no `mosh fresh`. Directories are merged in, so a file deleted from `config/` stays
  in existing containers until removed there. Single files (`settings.json`, `CLAUDE.md`,
  `mcp.json`, `statusline.sh`) are overwritten, so a setting changed inside a container
  (for example with `/tui`) is lost at the next launch. Put it in `config/settings.json`.
- **Environment variables (`.env`) and port mappings** are fixed when the container is
  created. Changing them needs `mosh fresh`.
- **`mosh build`** is rarely needed: the Containerfile copies only
  `config/git-credential-helper`. Use `--no-cache` to pick up a new base image.
- **`~/.claude` is a named volume.** It survives `mosh fresh` (sessions, plugins, auto
  memory). The Claude Code binary is in `~/.local`, on the container's own layer, so
  `mosh fresh` removes it. Every `mosh` launch updates it to the latest release (mosh v6+),
  then checks the plugins.
- **`config/skills/` and `config/hooks/`** are copied into `~/.claude/skills/` and
  `~/.claude/hooks/` at launch, like `agents/`. The transmissions mailbox
  (`config/transmissions/`, ADR-0002) is the exception: `mosh tx init` copies it into
  each project, so changes to `tx.sh` or `PROTOCOL.md` reach a project only when
  `mosh tx init` is re-run there. The desktop's `tx-desktop` skill (in the desktop app
  account, not this repo) runs its own checksummed copy of `tx.sh`, so a change to
  `config/transmissions/tx.sh` also means updating that copy and checksum from a desktop
  session.
- **`/workspace` is a bind mount of the host project.** Destructive commands there change
  the host's files. The container does not protect them.
- **The Claude desktop app can have this folder connected too**, so it and the container
  edit the same working tree. Only one of them should edit at a time.

## Writing shell code here

- `mosh` must run on macOS's bash 3.2: no associative arrays, and no `"${arr[@]}"` on an
  empty array under `set -u`.
- A function whose stdout is its return value must send messages to stderr.
- Don't edit scripts with `sed -i`: here it can drop the execute bit (it turned `mosh`
  from 755 to 644). Use the Edit tool, and check `git diff --summary` for mode changes.
- There is no test suite. Check with `shellcheck` and `bash -n`, and run changed paths
  with stubs or an isolated `CLAUDE_CONFIG_DIR` (`claude -p` works there). Some
  shellcheck notes predate current work. Judge only the lines you changed.

## Claude Code behavior verified in this setup

- `launch.sh` starts Claude Code in auto mode (`--permission-mode auto`). The classifier
  works through the gateway (tested 2026-11-12). Auto mode ignores broad allow rules
  such as `Bash(*)`.
- Deny rules apply before the classifier, and in every mode including bypass. A
  bare-name deny (`deny: ["WebSearch"]`) removes the tool from the main session and all
  subagents.
- A `Write(path)` deny rule never matches anything. To protect a path, write the rule
  against `Edit(path)` and `Read(path)`.
- The gateway is NIST's LiteLLM, backed by Vertex AI. Its `/v1/models` context windows are
  wrong. For model, context-window and auth details, see the 2026-09 entries in
  `JOURNAL_ARCHIVE.md`.

## Journal

This project uses UADF: `JOURNAL.md` for handoffs, `JOURNAL_ARCHIVE.md` for older
entries, `docs/adr/` for decisions.
