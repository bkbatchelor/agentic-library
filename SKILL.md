---
name: agentic-library
description: Private skill distribution system. Use when the user wants to install, use, add, push, remove, sync, update, list, search, scan for harnesses, or audit for skills, agents, prompts, or MCP servers from their private agentic-library catalog. Triggers on /agentic-library commands or mentions of agentic-library, skill distribution, agentic management, or MCP servers.
argument-hint: <command or prompt> <name or details>
---

# Agentic Library

A meta-skill for private-first distribution of agentics (skills, agents, prompts, and MCP servers) across agents, devices, and teams.

## Variables

> Update these after forking and cloning the agentic-library repo.

- **LIBRARY_REPO_URL**: `git@github.com:bkbatchelor/agentic-library.git`
- **LIBRARY_YAML_PATH**: `~/.agents/skills/agentic-library/library.yaml`
- **LIBRARY_SKILL_DIR**: `~/.agents/skills/agentic-library/`
- **HISTORY_PATH**: `~/.agents/skills/agentic-library/history.jsonl`

## How It Works

Agentic Library is a catalog of references to your agentics. The `library.yaml` file points to where skills, agents, prompts, and MCP servers live (local filesystem or GitHub repos). Nothing is fetched until you ask for it.

**The `library.yaml` is a catalog, not a manifest.** Entries define what's *available* — not what gets installed. You pull specific items on demand with `/agentic-library use <name>`.

## The Catalog File

`library.yaml` is a **local, per-machine catalog**. It is listed in `.gitignore`, so it is never committed or pushed, and it is kept **read-only** (`chmod 444`) so it is not edited by accident.

- **Template:** the repo tracks `library.example.yaml` (the `default_dirs` block and empty sections). If `library.yaml` is missing, create it before running any command:
  ```bash
  cd <LIBRARY_SKILL_DIR>
  [ -f library.yaml ] || { cp library.example.yaml library.yaml && chmod 444 library.yaml; }
  ```
- **Reading** (`list`, `search`, `use`, `sync`, `update`, `push`): read `library.yaml` directly. No `git pull` is needed — pulling the repo updates the skill and the template, never your catalog.
- **Editing** (`add`, `remove`): unlock, edit, relock. Always relock, even if the edit fails:
  ```bash
  chmod u+w <LIBRARY_YAML_PATH>
  # edit library.yaml
  chmod a-w <LIBRARY_YAML_PATH>
  ```
- **No commit or push.** Catalog changes stay on this machine. To use the same entries on another device, run `add` there.

## The History Log

`history.jsonl` records installs and uninstalls for `audit`. Like `library.yaml` it is local, gitignored and never committed or pushed. It is **append-only**: never edit or delete lines.

`use`, `update` and `remove` append one line per item and scope, only after the change succeeded (dependencies included):
```bash
printf '{"time":"%s","event":"%s","name":"%s","type":"%s","scope":"%s","commit":"%s","source":"%s"}\n' \
  "$(date -u +%Y-%m-%dT%H:%M:%SZ)" <event> <name> <type> <scope> "<commit>" "<source>" >> <HISTORY_PATH>
```
- `event`: `install` (`use`, including a refresh), `update` (`update`), `uninstall` (`remove`, when a local copy is deleted)
- `type`: `skill`, `agent`, `prompt` or `mcp`
- `scope`: `global`, `project` or `custom`
- `commit`: the pulled commit, or empty for local sources and uninstalls
- `source`: the catalog `source`, kept so `audit` can still check permission after the entry is removed

## Commands

> **Permissions Note:** `push` writes to an item's source repository, so only owners and maintainers of that repository may push directly; everyone else must submit a merge request (pull request). `add` and `remove` only edit your local `library.yaml`.

| Command                     | Purpose                                  |
| --------------------------- | ---------------------------------------- |
| `/agentic-library install`          | First-time setup: fork, clone, configure |
| `/agentic-library add <details>`    | Register a new entry in your local catalog |
| `/agentic-library use <name> [-g\|-p]` | Pull from source (install or refresh); global by default |
| `/agentic-library push <name>`      | Push local changes back to source (Owner/Maintainer or Merge Request) |
| `/agentic-library remove <name> [-g\|-p]` | Remove from your local catalog and optionally the installed copy; global by default |
| `/agentic-library list`             | Show full catalog with install status    |
| `/agentic-library sync`             | Check installed items for upstream updates (read-only) |
| `/agentic-library update <name\|--all>` | Pull the newest upstream version of installed items |
| `/agentic-library search <keyword>` | Find entries by keyword                  |
| `/agentic-library audit [-g\|-p] [--all] [--check]` | Report on items you own or maintain |
| `/agentic-library scan`             | Find which agent harnesses are installed (read-only) and choose which to address |

## Cookbook

Each command has a detailed step-by-step guide. **Read the relevant cookbook file before executing a command.**

| Command | Cookbook                                 | Use When                                                    |
| ------- | --------------------------------------- | ----------------------------------------------------------- |
| install | [cookbook/install.md](cookbook/install.md) | First-time setup on a new device                            |
| add     | [cookbook/add.md](cookbook/add.md)         | User wants to register a new skill/agent/prompt/mcp in catalog |
| add     | [cookbook/README.md](cookbook/README.md)   | Worked examples for adding items and installing the agentic-library |
| use     | [cookbook/use.md](cookbook/use.md)         | User wants to pull or refresh an item from the catalog       |
| push    | [cookbook/push.md](cookbook/push.md)       | User improved a skill locally and wants to update the source |
| remove  | [cookbook/remove.md](cookbook/remove.md)   | User wants to remove an entry from the catalog               |
| list    | [cookbook/list.md](cookbook/list.md)       | User wants to see what's available and what's installed      |
| sync    | [cookbook/sync.md](cookbook/sync.md)       | User wants to know which installed items are outdated        |
| update  | [cookbook/update.md](cookbook/update.md)   | User wants the newest upstream version of one or all items   |
| search  | [cookbook/search.md](cookbook/search.md)   | User is looking for an item but doesn't know the exact name  |
| audit   | [cookbook/audit.md](cookbook/audit.md)     | User wants to audit the items they own or maintain           |
| scan    | [cookbook/scan.md](cookbook/scan.md)       | User wants to see which harnesses are installed or change which ones the library addresses |

**When a user invokes a `/agentic-library` command, read the matching cookbook file first, then execute the steps.**

## Source Format

The `source` field in `library.yaml` supports these formats (auto-detected):

- `/absolute/path/to/SKILL.md` — local filesystem
- `https://github.com/org/repo/blob/main/path/to/SKILL.md` — GitHub browser URL

`add` also accepts `owner/repo`, a repo URL, or a `tree/` URL and normalizes it to the browser URL above (see `cookbook/add.md`). Both GitHub URL formats are supported. Parse org, repo, branch, and file path from the URL structure. For private repos, use SSH or `GITHUB_TOKEN` for auth automatically.

**Important:** The source points to a specific file (SKILL.md, AGENT.md, prompt file, or mcp.json). We always pull the entire parent directory, not just the file.

## Source Parsing Rules

**Local paths** start with `/` or `~`:
- Use the path directly. Copy the parent directory of the referenced file.

**GitHub browser URLs** match `https://github.com/<org>/<repo>/blob/<branch>/<path>`:
- Parse: `org`, `repo`, `branch`, `file_path`
- Clone URL: `https://github.com/<org>/<repo>.git`
- File location within repo: `<path>`

**GitHub raw URLs** match `https://raw.githubusercontent.com/<org>/<repo>/<branch>/<path>`:
- Parse: `org`, `repo`, `branch`, `file_path`
- Clone URL: `https://github.com/<org>/<repo>.git`
- File location within repo: `<path>`


**Fetching (use):**
1. Clone the repo with `git clone --depth 1 <clone_url>` into a temporary directory
2. Navigate to the parent directory of the referenced file
3. Copy that entire directory to the target local directory and save `<target>/.<name>.agentic-metadata.json` (`commit`, `repo`, `branch`, `path`) for `sync` and `update`
4. The temporary directory is cleaned up automatically

**Pushing (push):**
> **Note:** Only owners and maintainers with direct write access may push directly to the source repository. Non-maintainers must submit a pull request / merge request.
1. Clone the repo with `git clone --depth 1 <clone_url>` into a temporary directory
2. Overwrite the skill directory in the clone with the local version
3. Stage only the relevant changes: `git add <skill_directory_path>`
4. Commit with message: `agentic-library: updated <skill name> <what changed>`
5. **Ask for permission before pushing:** Always show the commit diff/summary and explicitly ask the user for permission before running `git push`.
6. Push to remote (or create a feature branch and submit a merge request if lacking write access)
7. The temporary directory is cleaned up automatically

## Typed Dependencies

The `requires` field uses typed references to avoid ambiguity:
- `skill:name` — references a skill in the agentic-library catalog
- `agent:name` — references an agent in the agentic-library catalog
- `prompt:name` — references a prompt in the agentic-library catalog
- `mcp:name` — references an MCP server in the agentic-library catalog

When resolving dependencies: look up each reference in `library.yaml`, fetch all dependencies first (recursively), then fetch the requested item.

## Target Directories

By default, items are installed **globally**, using the `global` directory from `library.yaml`:

```yaml
default_dirs:
    skills:
        - project: .agents/skills/
        - global: ~/.agents/skills/
    agents:
        - project: .agents/agents/
        - global: ~/.agents/agents/
    prompts:
        - project: .agents/commands/
        - global: ~/.agents/commands/
    mcp:
        - project: .agents/mcp/
        - global: ~/.agents/mcp/
```

| Invocation | Scope | Install dir |
| --- | --- | --- |
| `use <name>` | **Global** (default) | `~/.agents/<type>/` (MCP: `~/.agents/mcp/`) |
| `use <name> --global` / `-g` | Global | `~/.agents/<type>/` (MCP: `~/.agents/mcp/`) |
| `use <name> --project` / `-p` | Project | `.agents/<type>/` (MCP: `.agents/mcp/`) |

Every harness reads from or links to these `.agents/` folders. No harness is the default; what happens after the files are installed depends on the [selected harnesses](#harness-selection).

- Flags can appear anywhere after the item name.
- Natural-language scope ("install globally", "for this project only") maps to the same flags.
- Passing both `--global` and `--project` is an error: tell the user and stop without installing anything.
- A custom target path overrides both flags.
- Dependencies resolved through `requires` use the same scope as the parent item.
- Harness links and MCP registrations follow the resolved scope.
- `remove` accepts the same flags (default global) to choose which local copy to delete.
- The success message states the scope, e.g. `Installed <name> globally → ~/.agents/skills/<name>`.

### Skill Symlinks for Claude Code

> **Applies only when `claude-code` is in `harnesses:`** (see [Harness Selection](#harness-selection)). Otherwise skip this section.

Claude Code only discovers skills in `.claude/skills/` and `~/.claude/skills/`. After installing a skill, `use` keeps `.agents/skills/<name>/` as the one real copy and links it into Claude Code's skills folder:

| Install scope | Real copy | Symlink |
|---|---|---|
| Global (default, `-g`) | `~/.agents/skills/<name>/` | `~/.claude/skills/<name>` → `~/.agents/skills/<name>` |
| Project (`-p`) | `.agents/skills/<name>/` | `.claude/skills/<name>` → `../../.agents/skills/<name>` (relative) |
| Custom path | `<custom>/<name>/` | None — tell the user how to link it manually |

- A missing link is created, and a link into `.agents/skills/` is refreshed, so re-running `use` is idempotent.
- A symlink pointing anywhere else (such as your own checkout) is never replaced — warn, keep it, and say that Claude Code loads that copy.
- A real (non-symlink) folder already at `.claude/skills/<name>` is never overwritten — warn and skip the link.
- `remove` deletes the symlink too, but only if it is a symlink pointing into `.agents/skills/`.
- Agents, prompts, and MCP servers are not symlinked.

## Harness Selection

No harness and no model provider is the default. Every harness reads from or links to the `.agents/` folders, so the library works the same way for each one you select.

The `harnesses:` list in `library.yaml` holds the harnesses this library addresses. Ids: `pi`, `hermes`, `opencode`, `antigravity`, `codex`, `claude-code`. The list is per machine and applies to both global and project installs.

- **Choosing:** run `/agentic-library scan` (also offered at the end of `install`). It reports which harnesses are installed, then asks which to address. See [cookbook/scan.md](cookbook/scan.md). The scan only reads, and it never prints, stores or sends keys or other secrets.
- **Empty list:** items still install into `.agents/`. Skip all harness wiring and tell the user to run `/agentic-library scan`. Never fall back to a default harness.
- **Missing `harnesses:` key** (a catalog made before harness selection existed): before wiring, tell the user plainly that the catalog has no harness selection, and offer to run `scan` now. If they decline, install into `.agents/` and skip wiring. Do not guess a harness.
- **Wiring:** after an install, update, remove or sync, apply the wiring that exists for each selected harness (below). For a selected harness with no wiring yet, say so and tell the user how to link or register the item by hand.
- **Never overwrite** a real file or folder in a harness's directory. Report a conflict and skip.
- **Unticking** a harness stops future wiring and removes nothing. Removing existing links is a separate step the user must confirm.
- **Cleanup follows what exists, not the selection.** `remove` always deletes a skill symlink that points into `.agents/skills/` and always deletes the item's own `mcpServers.<name>` key where one exists, even if that harness has since been unticked. Otherwise a removed item would stay loaded.

### Upgrading an older catalog

`git pull` never changes your local `library.yaml`, so an older catalog keeps its own `default_dirs`. The `default_dirs` in `library.yaml` always wins over the template. If its `mcp` entries still say `.claude/mcp/` or `~/.claude/mcp/`, new MCP installs go there. To move to the new default, change them to `.agents/mcp/` and `~/.agents/mcp/`. Nothing is moved automatically. `list`, `sync`, `update` and `remove` also look in the old MCP folders (`~/.claude/mcp/`, `.claude/mcp/`) when an item is not found in the configured one.

| Harness id | Wiring today |
| --- | --- |
| `claude-code` | Skill symlinks and MCP registration, described in this file |
| `opencode`, `pi`, `hermes`, `antigravity`, `codex` | None yet — report it and give manual steps |

## Harness Configuration Sync

MCP entries are special: they don't just get installed to disk — they must also be **registered with each selected harness** so the servers are actually loaded. The source file is always `<mcp_dir>/<name>/mcp.json` (`~/.agents/mcp/` by default, `.agents/mcp/` with `--project`); each harness gets its own translation of it.

**`claude-code` (applies only when selected).** After copying the entry to `<mcp_dir>/<name>/`:

1. Read `<mcp_dir>/<name>/mcp.json`. The file holds a single server definition in Claude Code's format — the object that goes under `mcpServers.<name>` (e.g. `{"type": "stdio", "command": "npx", "args": [...], "env": {...}}` or `{"type": "http", "url": "..."}`).
2. **Global install** (default) → merge the server into `~/.claude.json` under `mcpServers.<name>`, preserving all existing keys.
3. **Project install** (`--project` / `-p`) → merge the server into `./.mcp.json` under `mcpServers.<name>` (create the file as `{"mcpServers": {}}` if it doesn't exist), preserving all existing keys.
4. Tell the user to **restart the harness** for the new MCP server to load.

**Any other selected harness:** no registration exists yet. Skip the merge and tell the user how to register the server by hand.

When you run `/agentic-library remove <mcp-name>`, delete the server's key from each config file it was registered in (`mcpServers.<name>` in `~/.claude.json` for global or `./.mcp.json` for project).

The `<mcp_dir>/<name>/` folder is the library's own copy of the server definition. No harness reads it directly — a server only loads once it is registered in that harness's config.

**Backups:** before changing a harness config file (`~/.claude.json` or `./.mcp.json`), copy it to `~/.agents/backups/<file name>.<UTC timestamp>`. Create that folder with `chmod 700` and the copy with `chmod 600`. Never put a backup inside a project folder, where it could be committed. Never print its contents. Keep the newest three backups per file and delete older ones. Do this before the merge, and never edit a config file that does not parse.

**Secrets:** `mcp.json` must not contain literal secrets. A value passes if it contains a variable reference `${NAME}` (`NAME` matches `[A-Za-z_][A-Za-z0-9_]*`), for example `${GITHUB_TOKEN}`. A value is **rejected** when it has no reference and either (a) its key under `env` or `headers` contains `key`, `token`, `secret`, `password`, `credential`, `auth` or `bearer` (any case), or (b) it starts with a known token prefix (`sk-`, `ghp_`, `github_pat_`, `xox`, `AKIA`, `AIza`) or is an unbroken run of 24 or more letters, digits, `-` or `_`. Other literals, such as `NODE_ENV=production`, are allowed. Run this check **before copying anything** (in `use` step 5 and `update` step 3). On failure, copy nothing, write no `history.jsonl` line, and report the key names only. Never print a secret value.

## Library Repo Sync

The library skill itself lives in `<LIBRARY_SKILL_DIR>` as a cloned git repo. `git pull` there updates the skill (`SKILL.md`, the cookbook, `library.example.yaml`) but never touches your catalog, because `library.yaml` is gitignored. `add` and `remove` edit only the local `library.yaml` and never commit or push it — see [The Catalog File](#the-catalog-file).

## Example Filled Library File

```yaml
default_dirs:
  skills:
    - project: .agents/skills/
    - global: ~/.agents/skills/
  agents:
    - project: .agents/agents/
    - global: ~/.agents/agents/
  prompts:
    - project: .agents/commands/
    - global: ~/.agents/commands/
  mcp:
    - project: .agents/mcp/
    - global: ~/.agents/mcp/

harnesses:
  - opencode
  - claude-code

agentic-library:
  skills:
    - name: firecrawl
      description: Scrape, crawl, and search websites using Firecrawl CLI
      source: /path/to/projects/tools/skills/firecrawl/SKILL.md

    - name: meta-skill
      description: Creates new Agent Skills following best practices
      source: /path/to/projects/tools/skills/meta-skill/SKILL.md

    - name: diagram-kroki
      description: Generate diagrams via Kroki HTTP API supporting 28+ languages
      source: https://github.com/someones-org/private-skills/blob/main/skills/diagram-kroki/SKILL.md
      requires: [skill:firecrawl]

    - name: green-screen-captions
      description: Generate and burn AI-powered captions onto green screen videos
      source: https://raw.githubusercontent.com/someones-org/video-tools/main/skills/green-screen-captions/SKILL.md
      requires: [agent:video-processor, prompt:caption-style]

  agents:
    - name: video-processor
      description: Processes video files with ffmpeg and whisper transcription
      source: /path/to/projects/tools/agents/video-processor/AGENT.md

    - name: code-reviewer
      description: Reviews code for quality, security, and performance
      source: https://github.com/someones-org/agent-configs/blob/main/agents/code-reviewer/AGENT.md

  prompts:
    - name: caption-style
      description: Style guide for generating video captions
      source: /path/to/projects/content/prompts/caption-style.md

    - name: commit-message
      description: Standardized commit message format for all projects
      source: https://github.com/someones-org/team-prompts/blob/main/prompts/commit-message.md

  mcp:
    - name: playwright
      description: Browser automation via the Playwright MCP server
      source: /path/to/projects/tools/mcp/playwright/mcp.json

    - name: github
      description: GitHub API access via the GitHub MCP server
      source: https://github.com/someones-org/mcp-servers/blob/main/mcp/github/mcp.json
```
