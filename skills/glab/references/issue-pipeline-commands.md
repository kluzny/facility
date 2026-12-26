# GitLab CLI — Issues, Pipelines, Releases, Variables & More

Covers: issues, CI/CD pipelines, releases, CI/CD variables, snippets, and raw API access.

---

## `glab issue` — Issues

### `glab issue create`

```
glab issue create [flags]
```

| Flag | Description |
|------|-------------|
| `-t, --title <text>` | Issue title |
| `-d, --description <text>` | Issue description |
| `-a, --assignee <username>` | Assign to user (repeatable) |
| `-l, --label <name>` | Add label (repeatable) |
| `-m, --milestone <id\|title>` | Set milestone |
| `-c, --confidential` | Mark as confidential |
| `--linked-mr <id>` | IID of a merge request in which to resolve all issues |
| `--link-type <type>` | Link type: `relates_to`, `blocks`, `is_blocked_by` |
| `--no-editor` | Skip opening editor for description |
| `--web` | Open creation form in browser |

### `glab issue list`

```
glab issue list [flags]
```

| Flag | Description |
|------|-------------|
| `-A, --all` / `-c, --closed` | State filter (default: open issues only) |
| `-l, --label <name>` | Filter by label (repeatable) |
| `--author <username>` | Filter by author |
| `-a, --assignee <username>` | Filter by assignee |
| `-m, --milestone <id\|title>` | Filter by milestone |
| `-C, --confidential` | List confidential issues only |
| `-t, --issue-type <type>` | `issue`, `incident`, `test_case` |
| `--in <fields>` | With `--search <text>`, search in `title`, `description`, or `title,description` |
| `-P, --per-page <n>` | Results per page (default 30) |
| `-p, --page <n>` | Page number |
| `-O, --output <format>` | `text` or `json` |
| `-R, --repo <namespace/project>` | Target project |

### `glab issue view`

```
glab issue view <id> [flags]
```

| Flag | Description |
|------|-------------|
| `-w, --web` | Open in browser |
| `-c, --comments` | Show comments |
| `-F, --output <format>` | `text` or `json` |

### `glab issue note` — Add a Comment

```
glab issue note <id> [flags]
```

| Flag | Description |
|------|-------------|
| `-m, --message <text>` | Comment body |
| `--internal` | Visible only to project members |

### `glab issue update`

```
glab issue update <id> [flags]
```

| Flag | Description |
|------|-------------|
| `-t, --title <text>` | New title |
| `-d, --description <text>` | New description |
| `-a, --assignee <username>` | Set assignee (prefix with `!` or `-` to remove); `--unassign` clears all |
| `-l, --label <name>` | Add label (repeatable) |
| `-u, --unlabel <name>` | Remove label (repeatable) |
| `-m, --milestone <title>` | Set milestone (`0` to clear) |
| `--lock-discussion` | Lock discussion |
| `--unlock-discussion` | Unlock discussion |
| `-c, --confidential` | Mark as confidential |
| `-p, --public` | Remove confidential flag |

### Close / reopen / delete / subscribe

```bash
glab issue close <id>
glab issue reopen <id>
glab issue delete <id>           # permanent, always confirm
glab issue subscribe <id>
glab issue unsubscribe <id>
```

---

## `glab ci` — CI/CD Pipelines

`glab pipeline` and `glab pipe` are deprecated aliases of `glab ci`.

### `glab ci list`

```
glab ci list [flags]
```

| Flag | Description |
|------|-------------|
| `-s, --status <status>` | `created`, `waiting_for_resource`, `preparing`, `pending`, `running`, `success`, `failed`, `canceled`, `skipped`, `manual`, `scheduled` |
| `-r, --ref <ref>` | Filter by branch or tag |
| `-u, --username <username>` | Filter by triggering user |
| `-P, --per-page <n>` | Results per page (default 20) |
| `-p, --page <n>` | Page number |
| `-F, --output <format>` | `text` or `json` |
| `-R, --repo <namespace/project>` | Target project |

### `glab ci get`

```
glab ci get [flags]
```

Shows the latest pipeline for the current branch unless a branch or pipeline ID is given.

| Flag | Description |
|------|-------------|
| `-b, --branch <branch>` | View latest pipeline on this branch |
| `-p, --pipeline-id <id>` | View a specific pipeline |
| `-d, --with-job-details` | Show extended job information |
| `-F, --output <format>` | `text` or `json` |

### `glab ci status`

```
glab ci status [flags]
```

| Flag | Description |
|------|-------------|
| `-b, --branch <branch>` | Check latest pipeline on this branch |
| `-w, --wait` | Block until pipeline finishes, without prompting |
| `-l, --live` | Show status in real time until the pipeline ends (alternative to `--wait`) |

### `glab ci trace` — Stream Job Logs

```
glab ci trace [<job-id>|<job-name>] [flags]
```

If no job ID given, shows an interactive picker of jobs in the latest pipeline.

| Flag | Description |
|------|-------------|
| `-b, --branch <branch>` | Look up jobs from pipeline on this branch |
| `-p, --pipeline-id <id>` | Look up jobs from this pipeline |
| `-R, --repo <namespace/project>` | Target project |

### `glab ci view` — Interactive TUI

```
glab ci view [flags]
```

Opens a terminal UI showing pipeline stages and jobs, with the ability to stream logs.

| Flag | Description |
|------|-------------|
| `-b, --branch <branch>` | View pipeline for this branch |
| `-p, --pipelineid <id>` | View a specific pipeline |
| `-R, --repo <namespace/project>` | Target project |

### `glab ci run` — Trigger a Pipeline

```
glab ci run [flags]
```

| Flag | Description |
|------|-------------|
| `-b, --branch <branch>` | Run pipeline on this branch or ref (default: current) |
| `--variables <key:value>` | Pipeline variable (repeatable) |
| `--variables-file <key:filename>` | Pass a file's contents as a file variable |
| `-f, --variables-from <file>` | Load variables from a JSON array of `{"key", "value"}` objects |
| `-i, --input <key:value>` | Pipeline input (repeatable) |
| `-R, --repo <namespace/project>` | Target project |

### `glab ci retry` — Retry a Job

```
glab ci retry [<job-id>|<job-name>] [flags]
```

Retries one job, not a whole pipeline. With no argument, shows an interactive picker.

| Flag | Description |
|------|-------------|
| `-b, --branch <branch>` | Branch to search for the job |
| `-p, --pipeline-id <id>` | Pipeline to search for the job |

### `glab ci delete`

```
glab ci delete <id> [flags]
```

| Flag | Description |
|------|-------------|
| `-s, --status <status>` | Delete all pipelines with this status |
| `--dry-run` | Show what would be deleted without deleting |
| `-R, --repo <namespace/project>` | Target project |

### Examples

```bash
# Watch the pipeline on the current branch
glab ci view

# Stream logs for the failing job (interactive picker)
glab ci trace

# Trigger a pipeline with variables
glab ci run -b main --variables "DEPLOY_ENV:staging" --variables "SKIP_TESTS:false"

# Wait until the pipeline finishes (useful in scripts)
glab ci status --wait -b main

# Delete all failed pipelines (preview with --dry-run first)
glab ci delete --status failed
```

---

## `glab release` — Releases

### `glab release create`

```
glab release create <tag> [<files>...] [flags]
```

| Flag | Description |
|------|-------------|
| `-N, --notes <text>` | Release notes |
| `-n, --name <text>` | Release title |
| `-F, --notes-file <file>` | Read notes from file |
| `-r, --ref <branch\|sha>` | Git ref to tag (default: default branch) |
| `-m, --milestone <title>` | Link to milestone (repeatable) |
| `-a, --assets-links <json>` | Add asset links as a JSON array: `[{"name":"…","url":"…","type":"…"}]` |
| `-D, --released-at <date>` | Override release date (ISO 8601) |

### Other release sub-commands

```bash
glab release list [-P <per-page>] [-F json]
glab release view <tag> [-w]
glab release download [<tag>] [-n <asset-name-or-glob>] [-D <dir>]
glab release upload <tag> [<files>...] [-a <assets-links-json>]
glab release delete <tag> [--with-tag]
glab release create <existing-tag> --notes <text>   # updates the release; there is no edit command
```

---

## `glab variable` — CI/CD Variables

### `glab variable list`

```
glab variable list [flags]
```

| Flag | Description |
|------|-------------|
| `-g, --group <name>` | Target a group instead of a project |
| `-p, --page <n>`, `-P, --per-page <n>` | Pagination |
| `-R, --repo <namespace/project>` | Target project |

### `glab variable set`

```
glab variable set <key> [<value>] [flags]
```

| Flag | Description |
|------|-------------|
| `-v, --value <text>` | Variable value (reads from stdin if omitted) |
| `-t, --type <type>` | `env_var` (default) or `file` |
| `-p, --protected` | Only expose on protected branches/tags |
| `-m, --masked` | Mask value in job logs (must meet masking rules) |
| `-r, --raw` | Store as raw (no variable expansion) |
| `-s, --scope <env>` | Environment scope (default `*` — all) |
| `-g, --group <name>` | Set at group level instead of project |
| `-R, --repo <namespace/project>` | Target project |

### `glab variable delete`

```
glab variable delete <name> [flags]
```

| Flag | Description |
|------|-------------|
| `-s, --scope <env>` | Environment scope to delete |
| `-g, --group <name>` | Delete from group |
| `-R, --repo <namespace/project>` | Target project |

### `glab variable get`

```
glab variable get <name> [flags]
```

| Flag | Description |
|------|-------------|
| `-s, --scope <env>` | Environment scope |
| `-g, --group <name>` | Get from group |
| `-F, --output <format>` | `text` or `json` |

### Examples

```bash
# List all project variables
glab variable list

# Set a masked, protected variable
glab variable set DEPLOY_KEY -v "abc123" --masked --protected

# Set a file-type variable
glab variable set KUBECONFIG -v "$(cat ~/.kube/config)" --type file

# Set for a specific environment
glab variable set API_URL -v "https://staging.example.com" --scope staging

# Delete a variable
glab variable delete OLD_SECRET
```

---

## `glab snippet` — Snippets

```bash
glab snippet create -t <title> <file>... [-d <description>] [-f <filename>] [-v public|internal|private]

# No list, view or delete command; use the API
glab api snippets
glab api snippets/<id>
```

---

## `glab api` — Raw REST API

```
glab api <endpoint> [flags]
```

`:fullpath` in endpoint URLs is replaced with the current project's namespace/project path.

| Flag | Description |
|------|-------------|
| `-X, --method <method>` | HTTP method (default `GET`) |
| `-f, --raw-field <key=val>` | String parameter (repeatable); switches the default method to `POST` |
| `-F, --field <key=val>` | Like `-f`, but converts numbers, booleans, `null` and JSON arrays/objects; `@file` reads a file |
| `-H, --header <key:val>` | Add request header (repeatable) |
| `--input <file>` | Read request body from file (`-` for stdin) |
| `--paginate` | Fetch all pages automatically |
| `--output <format>` | `json` (default) or `ndjson`; there is no `--jq` flag, so pipe to `jq` |
| `--silent` | Suppress output |
| `--hostname <host>` | Target a specific GitLab hostname |

### Examples

```bash
# List MRs
glab api projects/:fullpath/merge_requests

# List pipelines, extract IDs
glab api --paginate projects/:fullpath/pipelines | jq '.[].id'

# Get current user
glab api /user

# Create an issue
glab api projects/:fullpath/issues -X POST \
  -f title="Bug report" \
  -f description="Detailed steps..." \
  -f labels="bug,backend"

# Trigger a pipeline with variables
glab api projects/:fullpath/pipeline -X POST \
  -f ref="main" \
  -F 'variables=[{"key":"MY_VAR","value":"hello"}]'

# Get a specific merge request
glab api projects/:fullpath/merge_requests/123
```

Refer to https://docs.gitlab.com/ee/api/rest/ for the full REST API reference.
