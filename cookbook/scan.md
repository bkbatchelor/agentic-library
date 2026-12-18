# Scan for Harnesses

## Context
A harness is the app an agent runs in. This command finds which harnesses are installed on this machine, reports what each finding is based on, and records which harnesses the library should address in `library.yaml` (`harnesses:`).

No harness is the default. The scan checks for **harnesses only**, not model providers.

## Rules
- **Read-only checks.** Test that a command, file or folder *exists*. Never open, read, `cat`, `grep` or parse a config, settings, auth or credential file. Never run a harness to ask for its version.
- **No secrets.** Never print, store or send API keys, tokens or other secret values. Report paths and command names only. Do not copy the scan output anywhere except the chat reply.
- The only file this command ever writes is the `harnesses:` list in `library.yaml` (step 4).

## Signals

| Harness id | Name | Commands (`command -v`) | Config folders / files (exists only) | Desktop entry (file name only) |
|---|---|---|---|---|
| `pi` | Pi | `pi` | `~/.pi/` | — |
| `hermes` | Hermes Agent | `hermes` | `~/.hermes/` | `hermes*.desktop` (may be a web UI only) |
| `opencode` | OpenCode | `opencode` | `~/.config/opencode/`, `~/.local/share/opencode/` | — |
| `antigravity` | Antigravity | `antigravity`, `agy` | `~/.gemini/antigravity/`, `~/.config/Antigravity/` | `antigravity*.desktop` |
| `codex` | Codex | `codex` | `~/.codex/` | `*codex*.desktop` |
| `claude-code` | Claude Code | `claude` | `~/.claude/`, `~/.claude.json` | `*claude*.desktop` |

Desktop entries live in `~/.local/share/applications/` and `/usr/share/applications/`. On macOS also check `/Applications/` for an app named after the harness.

A harness is **found** if its command or a config folder/file matches. A desktop entry alone is only **possible**: it can belong to a different app (Claude Desktop, a web UI), so report it as `possible (desktop entry only)`, and do not call the harness found. Report every signal that matched, so the user can judge the finding.

## Steps

### 1. Run the checks
For each row, run only existence tests:
```bash
command -v <command>                      # prints the path if found
[ -e <path> ] && echo "<path>"            # config folders and files
ls ~/.local/share/applications/<glob> /usr/share/applications/<glob> 2>/dev/null   # shell glob such as *claude*.desktop; file names only
```
Do not print file contents. Do not follow a folder into its files.

### 2. Report
Show one row per harness. Never show anything that came from inside a config file.

```
## Harness Scan

| Harness | Found | Based on |
|---|---|---|
| Pi | yes | command /usr/bin/pi; folder ~/.pi/ |
| Hermes Agent | yes | command ~/.local/bin/hermes; folder ~/.hermes/ |
| OpenCode | yes | command /usr/bin/opencode; folder ~/.config/opencode/ |
| Antigravity | possible | desktop entry antigravity.desktop only |
| Codex | yes | folder ~/.codex/ |
| Claude Code | yes | command claude; folder ~/.claude/ |

Currently addressed (library.yaml `harnesses:`): opencode, claude-code
```

### 3. Choose the harnesses
Ask the user which harnesses the library should address. Offer every harness, not only the found ones, so a harness installed later can be selected. Accept "other" and tell the user an unlisted harness has no wiring yet.

Selecting a harness only records it. Wiring exists for the harnesses listed in *Harness Selection* in `SKILL.md`; for the others, tell the user the library will skip wiring and give manual steps.

### 4. Save the selection
Edit only the `harnesses:` list in `library.yaml`. Unlock, edit, relock. Always relock, even if the edit fails:
```bash
chmod u+w <LIBRARY_YAML_PATH>
# set harnesses: to the chosen ids, e.g. [opencode, claude-code]
chmod a-w <LIBRARY_YAML_PATH>
```
- If `library.yaml` has no `harnesses:` key (an older catalog), add it above `agentic-library:`.
- Unticking a harness only stops future wiring. Do not delete any existing link or registration. If the user wants those removed, list them and ask for confirmation first.
- The selection is per machine and applies to both global and project installs.

### 5. Confirm
Tell the user:
- Which harnesses were found, and what each finding was based on (paths and command names only)
- Which harnesses are now selected
- That no file other than `library.yaml` was changed and no secret was read
