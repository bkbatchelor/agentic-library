# Skill validation

Checked with SkillEvaluator 1.2.1 and SkillSpector 2.13.6, Tier 1 without an LLM (issue #30).

## How to run it

Run on a copy of the repository in a folder named `agentic-library`, and write the reports outside that folder:

```bash
skillevaluator tier1 <copy> --no-llm \
  --pii-waivers <copy>/pii-waivers.yaml \
  --skillspector-baseline <copy>/skillspector-baseline.yaml \
  -o <report_dir>
```

Neither file is picked up automatically. `/agentic-library audit --check` applies them only if you say yes when it asks (`cookbook/audit.md` step 6).

## Accepted findings

| Finding | Where | Reason | Recorded in |
|---|---|---|---|
| MCP Config Access (AS2) | `SKILL.md`, `cookbook/use.md`, `cookbook/README.md` | Registering an MCP server needs the `mcp.json` of the entry the user chose to install | `skillspector-baseline.yaml` |
| Email address (the SSH user and host of GitHub) | `SKILL.md`, `cookbook/use.md` | False positive: it is part of a Git SSH clone URL | `pii-waivers.yaml` |

The `rm -rf` finding was removed by rewording an example in `cookbook/README.md`.

## Expected result: still not a pass

No high findings remain, but the command still exits `1` because the security scan is reported as `INCOMPLETE`. SkillSpector inspects every bundled file, but notes that some paths named in `SKILL.md` match no bundled file, and SkillEvaluator does not accept those notes here. This also happens without the two files above.

## When the acceptances stop applying

Both files are tied to the exact text reviewed. Adding or removing lines above an accepted finding can make it reappear. When it does, review it again, then update the file:

- Waivers: change `line` to the line in the new report. They expire on 2027-12-01.
- Baseline: run `skillspector baseline <copy> --no-llm -o <file>` and copy over only the reviewed `AS2` hashes.
