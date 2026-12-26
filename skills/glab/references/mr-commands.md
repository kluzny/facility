# GitLab CLI — Merge Request Commands Reference

## `glab mr create` — Open a Merge Request

```
glab mr create [flags]
```

| Flag | Description |
|------|-------------|
| `-t, --title <text>` | MR title |
| `-d, --description <text>` | MR description |
| `-b, --target-branch <branch>` | Target (base) branch (default: project default) |
| `-s, --source-branch <branch>` | Source branch (default: current branch) |
| `-a, --assignee <username>` | Assign to user (repeatable) |
| `--reviewer <username>` | Request review from user (repeatable) |
| `-l, --label <name>` | Add label (repeatable) |
| `-m, --milestone <id\|title>` | Set milestone |
| `--draft` / `--wip` | Mark as draft/WIP |
| `--fill` | Use commit info for title and description without prompting; also pushes the branch |
| `--fill-commit-body` | Fill description with each commit body (use with `--fill`) |
| `--squash-before-merge` | Set "Squash commits" option |
| `--remove-source-branch` | Delete source branch on merge |
| `--allow-collaboration` | Allow commits from upstream members |
| `--no-editor` | Skip opening editor for description |
| `--push` | Push current branch before opening MR |
| `-w, --web` | Open MR creation form in browser |

### Examples

```bash
# Basic
glab mr create -t "Fix null pointer in auth" -d "Resolves #42"

# Draft with reviewers
glab mr create --draft -t "WIP: OAuth refactor" --reviewer alice --reviewer bob

# From commit messages, squash on merge
glab mr create --fill --squash-before-merge --remove-source-branch

# Target a non-default branch
glab mr create -t "Hotfix" -b release/v2
```

---

## `glab mr list` — List Merge Requests

```
glab mr list [flags]
```

| Flag | Description |
|------|-------------|
| `-A, --all` / `-c, --closed` / `-M, --merged` | State filter (default: open MRs only) |
| `-l, --label <name>` | Filter by label (repeatable) |
| `--author <username>` | Filter by author |
| `-a, --assignee <username>` | Filter by assignee |
| `-r, --reviewer <username>` | Filter by reviewer |
| `-m, --milestone <id\|title>` | Filter by milestone |
| `-t, --target-branch <branch>` | Filter by target branch |
| `-s, --source-branch <branch>` | Filter by source branch |
| `-d, --draft` | Filter to drafts only |
| `-P, --per-page <n>` | Results per page (default 30) |
| `-p, --page <n>` | Page number |
| `-F, --output <format>` | `text` (default) or `json` |
| `-R, --repo <namespace/project>` | Target project |

---

## `glab mr view` — View a Merge Request

```
glab mr view [<id>|<branch>] [flags]
```

If no argument is given, uses the MR associated with the current branch.

| Flag | Description |
|------|-------------|
| `-w, --web` | Open in browser |
| `-c, --comments` | Show comments |
| `-F, --output <format>` | `text` or `json` |

---

## `glab mr diff` — Show MR Diff

```
glab mr diff [<id>] [flags]
```

| Flag | Description |
|------|-------------|
| `--raw` | Raw diff format that can be piped to commands |
| `--color <when>` | `always`, `never` or `auto` (default) |

---

## `glab mr checkout` — Check Out an MR Locally

```
glab mr checkout <id> [flags]
```

| Flag | Description |
|------|-------------|
| `-b, --branch <name>` | Local branch name to use |
| `-u, --set-upstream-to <[remote/]branch>` | Set the tracking branch |

---

## `glab mr approve` / `glab mr revoke`

```
glab mr approve <id> [flags]
glab mr revoke <id>
```

| Flag | Description |
|------|-------------|
| `-s, --sha <sha>` | Approve only if HEAD matches this SHA (safety check) |

---

## `glab mr merge` — Merge a Merge Request

```
glab mr merge [<id>] [flags]
```

| Flag | Description |
|------|-------------|
| `-s, --squash` | Squash commits on merge |
| `-r, --rebase` | Rebase source onto target |
| `-m, --message <text>` | Custom merge commit message |
| `-d, --remove-source-branch` | Delete source branch after merge |
| `--auto-merge` | Merge when the running pipeline passes (default true) |
| `--auto-merge=false` | Merge immediately, without waiting for the pipeline |
| `--sha <sha>` | Merge only if HEAD matches this SHA |

### Examples

```bash
glab mr merge 123 --squash --remove-source-branch
glab mr merge 123 --rebase
glab mr merge 123 --auto-merge=false        # do not wait for CI
```

---

## `glab mr note create` — Add a Comment

```
glab mr note create [<id>|<branch>] [flags]
```

| Flag | Description |
|------|-------------|
| `-m, --message <text>` | Comment body |
| `--unique` | Skip if identical note already exists |

`glab mr note <id> -m <text>` is the short form; it creates a comment by default.

---

## `glab mr update` — Edit MR Metadata

```
glab mr update <id> [flags]
```

| Flag | Description |
|------|-------------|
| `-t, --title <text>` | New title |
| `-d, --description <text>` | New description |
| `-a, --assignee <username>` | Set assignee (prefix with `!` or `-` to remove); `--unassign` clears all |
| `--reviewer <username>` | Set reviewer (repeatable) |
| `-l, --label <name>` | Add label (repeatable) |
| `-u, --unlabel <name>` | Remove label (repeatable) |
| `-m, --milestone <title>` | Set milestone (`0` to clear) |
| `--draft` | Convert to draft |
| `-r, --ready` | Mark as ready (remove draft) |
| `--lock-discussion` | Lock discussion |
| `--unlock-discussion` | Unlock discussion |
| `--squash-before-merge` | Toggle squash on merge |
| `--remove-source-branch` | Toggle remove source branch on merge |
| `-R, --repo <namespace/project>` | Target project |

---

## `glab mr close` / `glab mr reopen`

```bash
glab mr close <id>
glab mr reopen <id>
```

---

## `glab mr subscribe` / `glab mr unsubscribe`

```bash
glab mr subscribe <id>
glab mr unsubscribe <id>
```

---

## MR JSON Fields (common)

| Field | Description |
|-------|-------------|
| `iid` | MR internal ID (project-scoped) |
| `id` | MR global ID |
| `title` | Title |
| `state` | `opened`, `closed`, `merged` |
| `draft` | Boolean |
| `author` | `{username, name}` |
| `assignees` | Array of `{username}` |
| `reviewers` | Array of `{username}` |
| `labels` | Array of label names |
| `target_branch` | Target branch name |
| `source_branch` | Source branch name |
| `web_url` | MR URL |
| `description` | MR description |
| `created_at` | ISO timestamp |
| `updated_at` | ISO timestamp |
| `merged_at` | ISO timestamp (if merged) |
| `merge_status` | `can_be_merged`, `cannot_be_merged`, etc. |
| `pipeline` | Most recent pipeline `{id, status}` |
| `diff_stats` | `{additions, deletions, changes}` |
| `milestone` | Milestone object |
| `user_notes_count` | Comment count |
| `upvotes` / `downvotes` | Vote counts |
