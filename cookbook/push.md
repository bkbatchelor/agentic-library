# Push an Item to the Library Source

## Context
The user has improved a skill, agent, prompt, or MCP server locally and wants to push changes back to the source.

## Permissions & Requirements
> **Note:** Only owners and maintainers with direct write permissions are allowed to push changes directly to the source repository. Contributors without direct write access must submit a pull request / merge request to the source repository.

## Input
The user provides an item name or description.

## Steps

### 1. Find the Entry
- Read `library.yaml`
- Search across all sections for the matching entry
- If no match, tell the user the item wasn't found in the catalog

### 2. Locate the Local Copy
- Check the project directory for the type (from `default_dirs`)
- Check the global directory
- If found in multiple places, ask which one to push
- If not found locally, tell the user there's nothing to push

### 3. Check for Conflicts

**If source is a local path:**
- Read `.<name>.agentic-metadata.json` in the target directory to get the timestamp of the source when it was pulled.
- Compare it to the current modified timestamp of the source.
- If the source has been modified since it was pulled, warn the user:
  "The source has been modified since your last pull. Pushing will overwrite these newer changes. Continue?"

**If source is a GitHub URL:**
- Read `.<name>.agentic-metadata.json` in the target directory to get the commit hash of the source when it was pulled.
- Clone the repo to a temp directory (shallow):
  ```bash
  tmp_dir=$(mktemp -d)
  git clone --depth 1 --branch <branch> <clone_url> "$tmp_dir"
  ```
- Compare the saved commit hash with the latest remote commit hash (`git -C "$tmp_dir" rev-parse HEAD`).
- If the remote commit hash differs from the saved commit hash, the remote has advanced. Warn about the conflict:
  "The remote source has new commits since your last pull. Pushing will overwrite them."
- Ask the user to pull the latest changes and resolve the conflict before continuing.

### 4. Push to Source

**If source is a local path:**
- Copy the entire local directory to the source location, overwriting:
  ```bash
  cp -R <local_directory>/ <source_parent_directory>/
  ```
- Confirm the overwrite

**If source is a GitHub URL:**
- If we don't already have a tmp clone from step 3, clone now:
  ```bash
  tmp_dir=$(mktemp -d)
  git clone --depth 1 --branch <branch> <clone_url> "$tmp_dir"
  ```
- Replace the files in the clone with the local version. `<skill_path_in_repo>` is the folder that holds the source file, or `.` when that file is at the repo root. Run the whole block as one command, because it checks the path **before** deleting anything:
  ```bash
  (
    path="<skill_path_in_repo>"
    src=<local_directory>
    stop() { echo "STOP: $*; nothing was deleted" >&2; exit 1; }

    [ -n "$tmp_dir" ] && [ -d "$tmp_dir/.git" ] || stop "no temporary clone"
    [ -d "$src" ] && [ -n "$(ls -A "$src")" ] || stop "local copy is missing or empty: $src"
    [ ! -e "$src/.git" ] || stop "local copy has its own .git: $src"
    case "$path" in ""|/*) stop "path is empty or absolute: '$path'" ;; esac
    case "/$path/" in */../*|*/.git/*) stop "path contains .. or .git: $path" ;; esac
    root=$(cd "$tmp_dir" && pwd -P)
    dest=$(cd "$tmp_dir/$path" 2>/dev/null && pwd -P) || stop "no such folder in the repo: $path"

    case "$dest/" in "$root"/.git/*) stop "path leads into .git: $path" ;; esac

    if [ "$dest" = "$root" ]; then
      # Skill at the repo root: replace everything except .git
      find "$dest" -mindepth 1 -maxdepth 1 ! -name .git -exec rm -rf {} +
    else
      case "$dest" in "$root"/*) ;; *) stop "path leads outside the clone: $path" ;; esac
      rm -rf "$dest"
      mkdir -p "$dest"
    fi
    cp -R "$src/." "$dest/"
  )
  ```
- If it prints `STOP`, do not stage, commit or push. Tell the user the reason.
- Stage ONLY the relevant changes:
  ```bash
  cd "$tmp_dir"
  git add -A -- <skill_path_in_repo>
  ```
- Commit with the standard format:
  ```bash
  git commit -m "agentic-library: updated <name> <brief description of what changed>"
  ```
- **Ask for user permission before pushing:**
  Display the commit summary, files changed, and destination repository/branch. Ask the user for explicit permission to proceed with `git push`.
- Push (if owner/maintainer with write access and user permission granted):
  ```bash
  git push
  ```
- If you do not have direct push access:
  - Push to a new branch and open a pull request / merge request against the source repository.
- Clean up:
  ```bash
  rm -rf "$tmp_dir"
  ```

### 5. Confirm
Tell the user:
- What was pushed and where
- The commit message used
- If it was a local path push, confirm the overwrite
