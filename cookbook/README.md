# Library Cookbook Examples

Worked examples for the `/agentic-library install`, `/agentic-library use`, `/agentic-library add`, `/agentic-library remove`, `/agentic-library push`, `/agentic-library search`, `/agentic-library list`, `/agentic-library sync`, and `/agentic-library update` commands. They show the full flow from user request to result. For the step-by-step procedures, read [cookbook/use.md](use.md), [cookbook/add.md](add.md), [cookbook/install.md](install.md), [cookbook/remove.md](remove.md), [cookbook/push.md](push.md), [cookbook/search.md](search.md), [cookbook/list.md](list.md), and [cookbook/sync.md](sync.md), and [cookbook/update.md](update.md) first — these examples follow them.

Each add example covers: type detection, source validation, dependency parsing, and the exact YAML entry written to `library.yaml`. Each install example covers: prerequisites, fork status, cloning, variable setup, and creating the local catalog. Each use example covers: dependency resolution, target directory selection, fetching from source, and (for MCP) harness registration. Each remove example covers: checking the catalog, confirmation, dependency checks, and (for MCP) harness unregistration. Each push example covers: locating the local copy, conflict checking, staging only relevant changes, and asking permission before pushing. Each search example covers: keyword matching across names/descriptions and how results are displayed. Each list example covers: install status checking and the grouped catalog output. Each sync example covers: collecting installed items, comparing against upstream, and the read-only report. Each update example covers: fetching the newest version, showing changes, local-edit protection, and the summary report.

## Table of Contents

- [Install on a New Device](#install-on-a-new-device)
- [List the Catalog](#list-the-catalog)
- [Search the Catalog](#search-the-catalog)
- [Use an Item from the Catalog](#use-an-item-from-the-catalog)
- [Add a Skill from Another GitHub Repo](#add-a-skill-from-another-github-repo)
- [Check Installed Items for Updates (sync)](#check-installed-items-for-updates-sync)
- [Update Installed Items](#update-installed-items)
- [Add a Skill](#add-a-skill)
- [Add an Agent](#add-an-agent)
- [Add a Prompt](#add-a-prompt)
- [Add an MCP Server](#add-an-mcp-server)
- [Combining Types in One Request](#combining-types-in-one-request)
- [Remove an Entry from the Catalog](#remove-an-entry-from-the-catalog)
- [Push Changes to the Source](#push-changes-to-the-source)
- [Audit Your Items](#audit-your-items)

## Install on a New Device

### Example: First install from the template repo

**User says:**
> Install Agentic Library on my new machine

**Steps:**
1. Prerequisites: `git --version` succeeds, global skills directory `~/.agents/skills/` exists (or is created)
2. Fork status: user is on the template repo (hasn't forked) — instruct them to create a private fork on GitHub, then update the remote:
   ```bash
   cd ~/.agents/skills/agentic-library
   git remote set-url origin <fork_url>
   git remote -v
   ```
3. Clone to the global skills directory:
   ```bash
   mkdir -p ~/.agents/skills/agentic-library
   cd ~/.agents/skills/agentic-library
   git clone <fork_url> .
   ```
4. Update the `## Variables` section in `SKILL.md`:
   - `LIBRARY_REPO_URL` → the user's fork URL
   - `LIBRARY_YAML_PATH` → confirm path
   - `LIBRARY_SKILL_DIR` → confirm path
5. Local catalog created from the template: `cp library.example.yaml library.yaml && chmod 444 library.yaml`

**Result:**
- `SKILL.md` and a read-only, gitignored `library.yaml` exist at `~/.agents/skills/agentic-library/`
- The `/agentic-library` command is now available
- `/agentic-library list` shows the catalog (empty by default)
- `/agentic-library add` to start adding skills, agents, prompts, and MCP servers

### Example: Install on another device (already forked)

**User says:**
> Set up the agentic-library on my Mac mini

**Steps:**
1. Prerequisites: `git --version` succeeds, `~/.agents/skills/` exists (or is created)
2. Fork status: already forked — the remote already points to their fork, skip the remote update
3. Clone to the global skills directory:
   ```bash
   mkdir -p ~/.agents/skills/agentic-library
   cd ~/.agents/skills/agentic-library
   git clone <fork_url> .
   ```
4. Update the `## Variables` section in `SKILL.md` (same as the first install example)
5. Local catalog created from the template (same as the first install example) — it starts empty, because catalogs are per-machine

**Result:**
- `SKILL.md` and a read-only, gitignored `library.yaml` exist at `~/.agents/skills/agentic-library/`
- `/agentic-library list` shows the catalog, `/agentic-library use <name>` pulls entries on demand

## List the Catalog

### Example: Show the full catalog with install status

**User says:**
> List what's in the agentic-library

**Steps:**
1. Catalog checked: local `library.yaml` exists (no `git pull` needed)
2. Catalog parsed: all entries from `agentic-library.skills`, `agentic-library.agents`, `agentic-library.prompts`, and `agentic-library.mcp`
3. Install status checked per entry: looked for the entry name in the project and global directories from `default_dirs`, marked `installed (project)`, `installed (global)`, or `not installed`

**Displayed to the user (grouped by type):**

## Skills
| Name | Description | Source | Status |
|------|-------------|--------|--------|
| firecrawl | Scrape, crawl, and search websites using Firecrawl CLI | ~/projects/tools/... | installed (project) |
| diagram-kroki | Generate diagrams via Kroki HTTP API supporting 28+ languages | org/repo/skills/... | not installed |

## Agents
| Name | Description | Source | Status |
|------|-------------|--------|--------|
| video-processor | Processes video files with ffmpeg and whisper transcription | ~/projects/tools/... | installed (project) |

## Prompts
No prompts in catalog.

## MCP Servers
| Name | Description | Source | Status |
|------|-------------|--------|--------|
| playwright | Browser automation via the Playwright MCP server | ~/projects/tools/... | installed (project) |
| github | GitHub API access via the GitHub MCP server | org/repo/skills/... | installed (global) |

**Summary:**

| Total | Installed | Not installed |
|-------|-----------|---------------|
| 5     | 4         | 1             |

## Search the Catalog

### Example: Find entries by keyword

**User says:**
> Search for something to make diagrams

**Steps:**
1. Catalog checked: local `library.yaml` exists (no `git pull` needed)
2. Catalog parsed: all entries from `agentic-library.skills`, `agentic-library.agents`, `agentic-library.prompts`, and `agentic-library.mcp`
3. Keyword `diagrams` matched case-insensitively against entry `name` and `description` fields (substring match)
4. Matches collected across all types

**Displayed to the user:**


## Search Results for "diagrams"

| Type | Name | Description | Source |
|------|------|-------------|--------|
| skill | diagram-kroki | Generate diagrams via Kroki HTTP API supporting 28+ languages | https://github.com/... |
| agent | diagram-architect | Designs architecture diagrams from requirements | https://github.com/... |


**Result:**
- Suggested next step: `Run /agentic-library use diagram-kroki to install one of these.`

### Example: No results

**User says:**
> Search the agentic-library for "quantum computing"

**Steps:**
1. Catalog checked: local `library.yaml` exists (no `git pull` needed)
2. Catalog parsed
3. Keyword `quantum computing` matched no names or descriptions

**Displayed to the user:**

```
No results found for "quantum computing".

Tip: Try broader keywords or run /agentic-library list to see the full catalog.
```

**Result:**
- No matches — user is pointed to `/agentic-library list` or broader keywords

## Use an Item from the Catalog

### Example: Pull a skill with a dependency

**User says:**
> Use the diagram-kroki skill

**Steps:**
1. Catalog checked: local `library.yaml` exists (no `git pull` needed)
2. Entry found: `diagram-kroki` in `agentic-library.skills`
3. Dependencies resolved: `requires: [skill:firecrawl]` — `firecrawl` found in the catalog, so the `use` workflow runs for it first
4. Target directory: no scope flag → global (default) → `~/.agents/skills/` for skills; `firecrawl` uses the same scope
5. Fetched from GitHub source: temp clone of the repo, copied `skills/diagram-kroki/` → `~/.agents/skills/diagram-kroki/`, temp dir cleaned up
6. Verified: `~/.agents/skills/diagram-kroki/SKILL.md` exists

**Result:**
- `Installed diagram-kroki globally → ~/.agents/skills/diagram-kroki`
- Dependency `firecrawl` was installed first
- If `diagram-kroki` was already installed, its local copy is overwritten with the latest from source (refresh)

### Example: Use an MCP server globally (registers with the harness)

**User says:**
> Use the github MCP server globally

**Steps:**
1. Catalog checked: local `library.yaml` exists (no `git pull` needed)
2. Entry found: `github` in `agentic-library.mcp`
3. Dependencies: none
4. Target directory: "globally" → `--global` → `~/.agents/mcp/` for MCP
5. Fetched from GitHub source: temp clone, copied `mcp/github/` → `~/.agents/mcp/github/`, temp dir cleaned up
6. Verified: `~/.agents/mcp/github/mcp.json` exists
7. Registered with the selected harness (`claude-code` is in `harnesses:`): the installed `mcp.json` (`{"type": "stdio", "command": "...", "args": [...]}`) was merged into `~/.claude.json` under `mcpServers.github`, preserving existing keys

**Result:**
- `Installed github globally → ~/.agents/mcp/github`
- Server registered with Claude Code — restart the harness for it to load
- If `harnesses:` were empty, the install would stop at step 6 and tell the user to run `/agentic-library scan`

## Add a Skill from Another GitHub Repo

### Example: Add `grill-me` from a third-party repo

**User says:**
> Add the grill-me skill from github.com/example/skills

**Steps:**
1. Catalog checked: local `library.yaml` exists
2. Repo resolved: shallow temp clone of `example/skills`, `find` locates `grill-me/SKILL.md` (only one match, so no prompt)
3. `name` and `description` read from the `SKILL.md` frontmatter; branch detected as `main`
4. Source normalized to `https://github.com/example/skills/blob/main/grill-me/SKILL.md`; temp clone removed
5. Warning shown: a real folder `~/.claude/skills/grill-me` already exists, so linking will be skipped on install
6. Entry inserted alphabetically into `library.yaml` (unlock, edit, relock)

**Result:**
- `Added grill-me to your local catalog` and an offer to run `/agentic-library use grill-me`

## Check Installed Items for Updates (sync)

### Example: See what is outdated

**User says:**
> Sync

**Steps:**
1. Catalog checked and parsed; installed items collected: `firecrawl`, `grill-me`, `video-processor`
2. For GitHub sources, `git ls-remote` returns the newest commit on the branch, compared with the `commit` in `.<name>.agentic-metadata.json`
3. For the local-path source (`video-processor`), the source file's modified time is compared with the saved timestamp
4. Nothing is changed

**Displayed to the user:**

## Sync Check

| Type | Name | Scope | Status |
|------|------|-------|--------|
| skill | firecrawl | global | up to date |
| skill | grill-me | global | outdated |
| agent | video-processor | project | unknown (no metadata) |

Up to date: 1   Outdated: 1   Unknown: 1   Failed: 0

**Result:**
- Next steps suggested: `/agentic-library update grill-me`

## Update Installed Items

### Example: Update one skill

**User says:**
> Update grill-me

**Steps:**
1. `grill-me` found installed globally; status `outdated`
2. Shallow clone of the source; file list compared with the installed copy (2 modified, 1 added)
3. No local edits detected (installed copy matches the recorded commit)
4. Installed folder replaced, metadata rewritten with the new commit and `repo`/`branch`/`path`; symlink re-verified

**Displayed to the user:**

## Update Complete

| Type | Name | Status |
|------|------|--------|
| skill | grill-me | updated (a1b2c3d -> e4f5a6b) |

Updated: 1   Current: 0   Skipped: 0   Failed: 0

**Result:**
- `grill-me` is on the newest version; restart each selected harness to pick it up

### Example: Update everything

**User says:**
> Update all my skills

**Steps:**
1. `update --all` runs the sync check, then updates only `outdated`/`unknown` items
2. `firecrawl` is already current and skipped; `grill-me` has local edits, so the user is asked to overwrite, skip, or back up to `grill-me.bak`; they choose skip

**Result:**
- Summary table lists `firecrawl` as already up to date and `grill-me` as skipped (local edits)

## Add a Skill

### Example: Local skill with a dependency

**User says:**
> Add the firecrawl skill from `/path/to/projects/tools/skills/firecrawl/SKILL.md`

**Steps:**
1. Type detected: `skill` (source path contains `SKILL.md`)
2. Source validated: local path exists
3. Dependencies: none found in the frontmatter
4. Catalog edited: `chmod u+w library.yaml`, entry added, `chmod a-w library.yaml` — nothing committed or pushed

**YAML added to `agentic-library.skills` (kept alphabetically sorted):**

```yaml
- name: firecrawl
  description: Scrape, crawl, and search websites using Firecrawl CLI
  source: /path/to/projects/tools/skills/firecrawl/SKILL.md
```

### Example: Remote skill with dependencies

**User says:**
> Add diagram-kroki from `https://github.com/someones-org/private-skills/blob/main/skills/diagram-kroki/SKILL.md`. It needs firecrawl.

**Steps:**
1. Type detected: `skill`
2. Source validated: well-formed GitHub browser URL
3. Dependencies parsed: `skill:firecrawl` — verified it already exists in `agentic-library.skills`

**YAML added to `agentic-library.skills`:**

```yaml
- name: diagram-kroki
  description: Generate diagrams via Kroki HTTP API supporting 28+ languages
  source: https://github.com/someones-org/private-skills/blob/main/skills/diagram-kroki/SKILL.md
  requires: [skill:firecrawl]
```

## Add an Agent

### Example: Agent from a local AGENT.md

**User says:**
> Add my video-processor agent from `/path/to/projects/tools/agents/video-processor/AGENT.md`

**Steps:**
1. Type detected: `agent` (source path contains `AGENT.md`)
2. Source validated: local path exists
3. Dependencies: none

**YAML added to `agentic-library.agents`:**

```yaml
- name: video-processor
  description: Processes video files with ffmpeg and whisper transcription
  source: /path/to/projects/tools/agents/video-processor/AGENT.md
```

### Example: Agent from a private GitHub repo

**User says:**
> Add the code-reviewer agent from `https://github.com/someones-org/agent-configs/blob/main/agents/code-reviewer/AGENT.md`

**Steps:**
1. Type detected: `agent`
2. Source validated: well-formed GitHub browser URL (private repos use SSH or `GITHUB_TOKEN`)
3. Dependencies: none

**YAML added to `agentic-library.agents`:**

```yaml
- name: code-reviewer
  description: Reviews code for quality, security, and performance
  source: https://github.com/someones-org/agent-configs/blob/main/agents/code-reviewer/AGENT.md
```

## Add a Prompt

### Example: Prompt from a local file

**User says:**
> Add a caption-style prompt from `/path/to/projects/content/prompts/caption-style.md`

**Steps:**
1. Type detected: `prompt` (user said "prompt")
2. Source validated: local path exists
3. Dependencies: none

**YAML added to `agentic-library.prompts`:**

```yaml
- name: caption-style
  description: Style guide for generating video captions
  source: /path/to/projects/content/prompts/caption-style.md
```

### Example: Prompt from a GitHub URL

**User says:**
> Add the team commit-message prompt from `https://github.com/someones-org/team-prompts/blob/main/prompts/commit-message.md`

**Steps:**
1. Type detected: `prompt`
2. Source validated: well-formed GitHub browser URL
3. Dependencies: none

**YAML added to `agentic-library.prompts`:**

```yaml
- name: commit-message
  description: Standardized commit message format for all projects
  source: https://github.com/someones-org/team-prompts/blob/main/prompts/commit-message.md
```

## Add an MCP Server

MCP entries are validated more strictly than the other types: `mcp.json` must be a single well-formed MCP server object in the `mcpServers.<name>` format (`stdio`: `command` string with optional `args`/`env`; `http`/`sse`: `url` required). `env` and `headers` values must be variable references such as `${TOKEN}`; a literal secret is rejected.

### Example: Local MCP server

**User says:**
> Add the playwright MCP server from `/path/to/projects/tools/mcp/playwright/mcp.json`

**Steps:**
1. Type detected: `mcp` (source path contains `mcp.json`)
2. Source validated: local path exists and `mcp.json` parses as a valid server object
3. Dependencies: none

**The source `mcp.json`:**

```json
{
  "type": "stdio",
  "command": "npx",
  "args": ["@playwright/mcp@latest"]
}
```

**YAML added to `agentic-library.mcp`:**

```yaml
- name: playwright
  description: Browser automation via the Playwright MCP server
  source: /path/to/projects/tools/mcp/playwright/mcp.json
```

### Example: Remote MCP server

**User says:**
> Add the github MCP server from `https://github.com/someones-org/mcp-servers/blob/main/mcp/github/mcp.json`

**Steps:**
1. Type detected: `mcp`
2. Source validated: well-formed GitHub browser URL
3. Dependencies: none

**YAML added to `agentic-library.mcp`:**

```yaml
- name: github
  description: GitHub API access via the GitHub MCP server
  source: https://github.com/someones-org/mcp-servers/blob/main/mcp/github/mcp.json
```

## Combining Types in One Request

**User says:**
> Add the green-screen-captions skill from `https://raw.githubusercontent.com/someones-org/video-tools/main/skills/green-screen-captions/SKILL.md`. It depends on my video-processor agent and the caption-style prompt.

**Steps:**
1. Type detected: `skill`
2. Source validated: well-formed GitHub raw URL
3. Dependencies parsed: `agent:video-processor`, `prompt:caption-style` — both already exist in the catalog (see the agent and prompt examples above)

**YAML added to `agentic-library.skills`:**

```yaml
- name: green-screen-captions
  description: Generate and burn AI-powered captions onto green screen videos
  source: https://raw.githubusercontent.com/someones-org/video-tools/main/skills/green-screen-captions/SKILL.md
  requires: [agent:video-processor, prompt:caption-style]
```

> **Note:** If a dependency is not already in the catalog, add it to `library.yaml` first (recursively checking its dependencies), then add the entry that references it.

## Remove an Entry from the Catalog

> **Note:** `remove` only edits your local `library.yaml` (unlock, edit, relock); it never commits or pushes.

### Example: Remove a skill and its local copy

**User says:**
> Remove the diagram-kroki skill

**Steps:**
1. Catalog checked: local `library.yaml` exists (no `git pull` needed)
2. Entry found: `diagram-kroki` in `agentic-library.skills`, type `skill`
3. Confirmed with user: "Remove diagram-kroki from the agentic-library catalog?" and "Also delete the local copy at `~/.agents/skills/diagram-kroki`?"
4. Dependency check: no other entries list `skill:diagram-kroki` in `requires` — safe to remove
5. Entry removed from `agentic-library.skills` (catalog unlocked with `chmod u+w`, edited, relocked with `chmod a-w`)
6. Local copy at `~/.agents/skills/diagram-kroki` deleted (user confirmed)

**YAML before:**

```yaml
- name: diagram-kroki
  description: Generate diagrams via Kroki HTTP API supporting 28+ languages
  source: https://github.com/someones-org/private-skills/blob/main/skills/diagram-kroki/SKILL.md
  requires: [skill:firecrawl]
```

**YAML after:** the `diagram-kroki` entry is gone from `agentic-library.skills`; `firecrawl` (its dependency) remains.

**Result:**
- Entry removed from the catalog
- Local copy deleted
- `library.yaml` relocked read-only; nothing committed or pushed

### Example: Remove an MCP server and unregister it from the harness

**User says:**
> Remove the github MCP server

**Steps:**
1. Catalog checked: local `library.yaml` exists (no `git pull` needed)
2. Entry found: `github` in `agentic-library.mcp`, type `mcp`
3. Confirmed with user
4. Dependency check: no other entries reference `mcp:github`
5. Entry removed from `agentic-library.mcp`
6. Unregistered from the selected harness (`claude-code`): no scope flag → global (default), so deleted the `mcpServers.github` key from `~/.claude.json`
7. User restarts the harness for the removal to take effect

**Result:**
- Entry removed from the catalog
- Server unregistered from the harness (restart required to take effect)

## Push Changes to the Source

> **Note:** Only owners and maintainers with direct write access can push directly to the source repository. Contributors must submit a pull request / merge request against the source.

### Example: Push a locally improved skill to its GitHub source

**User says:**
> I improved the firecrawl skill locally. Push it back to the source.

**Steps:**
1. Entry found: `firecrawl` in `agentic-library.skills`
2. Local copy located: `~/.agents/skills/firecrawl/` (only one copy — no need to ask which one)
3. Conflict check: read `~/.agents/skills/.firecrawl.agentic-metadata.json`, compared saved commit hash with latest remote commit hash — they match, so no conflict
4. Applied the changes to the temp clone:
   ```bash
   tmp_dir=$(mktemp -d)
   git clone --depth 1 --branch main <clone_url> "$tmp_dir"
   # then the guarded replace block from push.md, with
   #   path="skills/firecrawl"  src=~/.agents/skills/firecrawl
   ```
5. Staged only the relevant path and committed:
   ```bash
   cd "$tmp_dir"
   git add skills/firecrawl
   git commit -m "agentic-library: updated firecrawl improved retry handling"
   ```
6. Permission asked: commit summary, files changed, and destination repo/branch shown to the user before pushing
7. Pushed (with user permission) and cleaned up the temp dir

**Result:**
- Changes pushed to `someones-org/private-skills@main`
- Commit message used: `agentic-library: updated firecrawl improved retry handling`

### Example: Push to a local path source

**User says:**
> Push the video-processor agent changes back to `/path/to/projects/tools/agents/video-processor/AGENT.md`

**Steps:**
1. Entry found: `video-processor` in `agentic-library.agents`
2. Local copy located: `~/.agents/agents/video-processor/AGENT.md` (only one copy)
3. Conflict check: read `~/.agents/agents/.video-processor.agentic-metadata.json`, compared saved timestamp with current source timestamp — unchanged since last pull, no conflict
4. Overwrote the source:
   ```bash
   cp -R ~/.agents/agents/video-processor/ /path/to/projects/tools/agents/video-processor/
   ```
5. Overwrite confirmed with the user

**Result:**
- Local copy pushed to `/path/to/projects/tools/agents/video-processor/AGENT.md`

## Audit Your Items

### Example: Audit everything you own, and check the installed skills

**User says:**
> /agentic-library audit --all --check

**Steps:** (see [cookbook/audit.md](audit.md))
1. Catalog and `history.jsonl` read; install status checked on disk
2. Permission asked once per source repo; `firecrawl` is excluded because the role is `READ`
3. Listing shown:

| Name | Type | Status | Scope | Source repo | Your role | Date |
|------|------|--------|-------|-------------|-----------|------|
| grill-me | skill | installed | global | org/repo | ADMIN | unknown |
| video-processor | agent | uninstalled | - | ~/tools/agents | file owner | never |

`Shown: 2   Excluded: 1 (no role: 1, could not check: 0)`

4. `grill-me` copied to a temporary git repo and checked with `skill-audit`; the agent is listed as not checked

**Result:**
- Report path under `~/.agents/skills-reports/`
- Nothing installed, removed or changed
