# Audit Items You Own or Maintain

## Context
List the catalog items you own or maintain at their source, with their install status and dates. `--check` also runs `skill-audit` on the installed skills among them. The listing is read-only: it never changes installed files, the catalog or the history log.

## Input
```bash
/agentic-library audit             # installed items you may audit, both scopes
/agentic-library audit -g          # or --global → global installs only
/agentic-library audit -p          # or --project → project installs only
/agentic-library audit --all       # also show uninstalled items
/agentic-library audit --check     # also run skill-audit on the installed skills
```
- Flags combine. Passing both `-g` and `-p` is an error: report it and stop.
- There are no `--installed` or `--uninstalled` flags.
- `--all` adds uninstalled items. It does **not** skip the permission filter.

## Steps

### 1. Check the Catalog
```bash
cd <LIBRARY_SKILL_DIR>
[ -f library.yaml ] || { cp library.example.yaml library.yaml && chmod 444 library.yaml; }
```

### 2. Collect Items
- Read every entry from `library.yaml` (skills, agents, prompts, mcp)
- Read `history.jsonl` (see *The History Log* in `SKILL.md`). A missing file means no history yet. Skip lines that do not parse and say how many were skipped
- Check the disk as `cookbook/list.md` step 3 does. **The disk decides status**; the log only supplies dates and remembers items that left the catalog. Installs to a custom path are not checked
- With `-g` or `-p`, look at that scope only
- Add items that are in the log but no longer in the catalog, using the `source` and `type` from their newest log line

Each item is either:
- **installed**: one row per scope that has a copy. Mark it `installed (not in catalog)` if its entry was removed
- **uninstalled**: no copy in the scopes looked at. Date is the newest `uninstall` line for those scopes, or `never` if the log has no line for the item in them. If the log shows an install but no uninstall (the copy was deleted by hand), the date is `unknown`

Keep uninstalled items only with `--all`.

### 3. Filter by Permission
Keep an item only if you are an owner or maintainer of its source.

**GitHub source** (browser or raw URL): take `<org>/<repo>` from the URL and ask once per repo:
```bash
gh repo view <org>/<repo> --json viewerPermission -q .viewerPermission
```
- `ADMIN` or `MAINTAIN` → keep, and show that value as the role
- Anything else → exclude: `no role`
- The call fails → exclude: `could not check`

If there are GitHub sources and `gh` is missing or `gh auth status` fails, **stop with an error**. Do not show a partial or unfiltered report.

**Local path source**: keep it (role `file owner`) if you own the file: `test -O <source_file>`. If the file belongs to someone else, exclude: `no role`. If it is missing, exclude: `could not check`.

This filters the report. It is not a security boundary.

### 4. Show the Listing
One table, sorted by type then name:

```
## Audit

| Name | Type | Status | Scope | Source repo | Your role | Date |
|------|------|--------|-------|-------------|-----------|------|
| grill-me | skill | installed | global | org/repo | ADMIN | installed 2026-12-02 |
| old-skill | skill | uninstalled | - | org/repo | MAINTAIN | uninstalled 2026-11-20 |
| helper | agent | uninstalled | - | ~/tools/agents | file owner | never |

Shown: X   Excluded: Y (no role: A, could not check: B)
```
- **Date** of an installed row is the newest `install` or `update` line for that name, type and scope. With no line, show `unknown`. Never guess it from file times
- Always print the excluded counts, even when zero
- If nothing is left, say so and still print the counts

Without `--check`, stop here.

### 5. Run skill-audit (`--check` only)
Targets are the **installed skills** in the listing. Agents, prompts, MCP servers and uninstalled items are not checked: say how many were left out. With no targets, stop and say so.

`skill-audit` must be installed. If it is not, say `Run /agentic-library use skill-audit` and stop. Pass it paths; do **not** use its `--installed` mode.

`skill-audit` only looks inside the git repo it is run from, so copy the targets into a temporary one:
```bash
project_dir=$PWD
work=$(mktemp -d)
git init -q "$work/repo"
mkdir -p "$work/repo/skills"
cp -RL <installed_skill_dir> "$work/repo/skills/<name>"    # once per target
cd "$work/repo"
```
- Never run the checks against the installed folders themselves
- If a name is installed in both scopes, put the global copies in this repo and run a second pass with the project copies in `$work/project/repo`. Report names must not collide

Then follow `skill-audit`'s `SKILL.md` from inside `$work/repo`, with `skills/<name>` as the targets, with these differences:
- **Project-level config** (`.claude/`, `CLAUDE.md`) is read from `$project_dir`, not the temporary repo
- Its paid OpenRouter checks follow its own rules. Tell the user before they run
- Its config findings cover your whole setup, not only the permitted items. Say so in the report
- Write the HTML report to `~/.agents/skills-reports/audit-<YYYY-MM-DD>/report.html`, and copy `$work/skills-reports/` there too
- In the report, name each skill by its installed path and source, not the temporary path

Clean up, then give the user the report path:
```bash
cd "$project_dir"
rm -rf "$work"
```

Findings describe the **installed copies**. If they may be behind the source, suggest `/agentic-library sync`.
