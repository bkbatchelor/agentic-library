# Auditing feature (issue #25): design

`/agentic-library audit` lists the catalog items you own or maintain at their source repo, showing installed ones by default and uninstalled ones with `--all`, using a new local history log for dates. With `--check` it also runs `skill-audit` on the permitted installed skills. Nothing is implemented yet.

## Terms

| Term | Meaning | Avoid |
|---|---|---|
| catalog | The local, gitignored, read-only `library.yaml` listing available entries. | manifest, registry |
| installed | A catalog entry with a copy in the global or project directory for its type. | downloaded |
| source repo | The GitHub repo an entry's source URL points to. | library repo |
| skill-audit | The existing read-only skill in `bkbatchelor/skills` that checks skills and harness config and writes one HTML report. | the auditor |
| history log | A local record of install and uninstall events. | audit report |

## Why

Issue #25: "Implement an auditing feature for the agentic-library skill that tracks both installed and uninstalled skills, including an optional flag feature for customization. Additionally, ensure that the audit includes only skills the user has permission to audit—specifically those designated for owners and maintainers."

## Command

```
/agentic-library audit [-g|-p] [--all] [--check]
```

| Flag | Effect |
|---|---|
| none | Permitted, installed entries, both scopes. |
| `-g` / `-p` | Only global, or only project, installs. |
| `--all` | Also show uninstalled items. It does **not** bypass the permission filter. |
| `--check` | Also run `skill-audit` on the permitted installed skills. |

There are no `--installed` or `--uninstalled` flags.

**Listing columns:** name, type, status, scope, source repo, your role, and the date installed or uninstalled (`unknown` when the log has none). There is no outdated/current column; `sync` covers that.

**Uninstalled items (`--all`)** are of two kinds: catalog entries with no installed copy (marked `never`, or with the uninstall date), and logged items since removed from the catalog.

## Locked decisions

### 1. Tracking uses a history log
`use`, `update` and `remove` record events, and the audit reads them.

| Option | User experience | Technical correctness | Risk | Cost |
|---|---|---|---|---|
| Snapshot only | mixed | good | good | good |
| **History log** | **good** | **mixed** | **mixed** | **mixed** |
| Snapshot plus orphans | mixed | good | good | good |

A snapshot would mostly duplicate `list` and records nothing over time; the orphan variant has the same gap. The cost of the log: this skill has no code, so it depends on the agent appending, and manual deletes are not recorded.

### 2. Permission comes from the source repo role
Include an entry only when `gh repo view <org>/<repo> --json viewerPermission` returns `ADMIN` or `MAINTAIN`. A local-path source counts if you own the file. This filters the report; it is not a security boundary.

| Option | User experience | Technical correctness | Risk | Cost |
|---|---|---|---|---|
| **Ask GitHub** | **good** | **good** | **mixed** | **mixed** |
| Compare URL owner with login | mixed | poor | mixed | good |
| Hand-mark catalog entries | poor | poor | poor | good |

Comparing owners misses organisation roles; hand marks drift from real permissions.

### 3. agentic-library picks targets, skill-audit checks them
`audit` selects the targets, shows the listing and, with `--check`, passes skill names to `skill-audit`. It must **not** use `skill-audit --installed`, which will be removed in a future version.

| Option | User experience | Technical correctness | Risk | Cost |
|---|---|---|---|---|
| **Hand off to skill-audit** | **good** | **mixed** | **mixed** | **mixed** |
| Only track and list | mixed | good | good | good |
| Put the feature in skill-audit | mixed | mixed | mixed | mixed |

Listing only leaves two manual steps; moving the feature splits tracking across two repos.

### 4. The history log is `history.jsonl`
It sits next to `library.yaml`, is gitignored and append-only. `use`, `update` and `remove` each append one line: time, event, name, type, scope, commit, **and source** (needed so items removed from the catalog can still be permission-checked).

| Option | User experience | Technical correctness | Risk | Cost |
|---|---|---|---|---|
| **history.jsonl** | **good** | **good** | **mixed** | **good** |
| Fields in library.yaml | mixed | poor | poor | good |
| One log per project plus global | mixed | mixed | mixed | mixed |

Catalog fields would vanish on `remove`; several logs scatter the record. Current status must still be read from disk, because the log can be wrong.

### 5. `--check` audits the installed copies

| Option | User experience | Technical correctness | Risk | Cost |
|---|---|---|---|---|
| Temporary clone per source repo | good | mixed | mixed | mixed |
| **Installed copies, one pass** | **good** | **poor** | **mixed** | **good** |
| Current repo only | poor | good | good | good |

This was chosen over the recommended per-repo clone. It checks what is actually installed; the trade-off is that findings refer to installed copies, not source files, and may be stale compared with the source.

## Routine choices

- **Flags:** the first answer picked status filters and scope filters with installed as the default. A later note removed `--installed` and `--uninstalled`; `-g` / `-p` and the installed default remain.
- **Seeing uninstalled items:** `--all`.
- **Columns:** as listed under Command.
- **Unconfirmed permission:** exclude the entry and print a count by reason (for example `6 excluded: no role, 1 could not check`). If `gh` is unavailable altogether, stop with an error.
- **Running skill-audit:** only with `--check`.
- **How it reaches installed copies:** copy the permitted installed skills into a temporary git repo, run `skill-audit` there, and save the report outside that repo. `skill-audit` is unchanged.
- **Installs older than the log:** show `unknown`; the next `use` or `update` records a date. No backfill.

## Verified facts

- `list` already shows installed or not installed; `remove` keeps no record today.
- `skill-audit` covers skills only, so agents, prompts and MCP servers appear in the listing but are not checked.
- `skill-audit`'s `scripts/lib.sh` audits the git repo it is run from (else a folder derived from the script's location) and finds skills inside it. This is why a temporary git repo is needed.
- `skill-audit` writes reports to `../skills-reports/` relative to that repo, so the temporary repo's reports must be redirected or moved somewhere durable.
- Its duplicate and repeated-content checks use OpenRouter (paid) when a key is set, and it needs SkillEvaluator.
- `installed-targets.py` uses the same installed test as `list`.

## Files to change

- New `cookbook/audit.md`.
- `SKILL.md`: command table, cookbook table, history log description.
- `cookbook/use.md`, `update.md`, `remove.md`: append to the log.
- `cookbook/install.md` if setup needs to mention `gh`; `cookbook/README.md` examples; `README.md` commands and layout.
- `.gitignore`: add `history.jsonl`.

## Risks

- The log is only as reliable as the agent following the cookbook.
- Needs an authenticated `gh`, with one call per source repo; offline use fails.
- In a temporary repo, report paths point at temporary files and repo-relative reference checks may differ from checks at the source. This has not been tried.
- A skill installed in both scopes has one name; copying both into the temporary repo needs distinct folders, and `skill-audit` rejects ambiguous names, so pass paths.
- `skill-audit` also audits user and project harness config on every run, so the `--check` report includes findings unrelated to the permission filter.

## Deferred

None.

## Open threads

None. Details left to implementation: where the `--check` report is saved, and whether `-g` / `-p` also narrow the uninstalled rows shown by `--all`.
