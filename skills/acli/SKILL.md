---
name: acli
description: Work with Jira Cloud and Atlassian organizations via the acli CLI — work items, projects, boards, sprints, filters, dashboards, and org user administration. Requires an authenticated acli binary on the system.
when_to_use: Triggered by any Jira or Atlassian workspace operation, or any acli command.
allowed-tools: Bash(acli *) Bash(~/.claude/skills/acli/scripts/jira_ticket.sh *)
---

**Announce at start:** "I'm using the acli skill to..."

## Defaults

- Typical ticket format: `XX-####`
- Typical branch name: `XX-####-ticket-title-slug`
- Always print the ticket URL after any ticket specific operation

## Reading a Work Item

To read a ticket in full, run the bundled script instead of `acli jira workitem view` plus `jq`:

```bash
~/.claude/skills/acli/scripts/jira_ticket.sh KEY-123
~/.claude/skills/acli/scripts/jira_ticket.sh https://example.atlassian.net/browse/KEY-123
```

It prints Markdown with every populated field, the description, all comments, attachments, worklog, parent, subtasks, and linked work items (key, status, summary). Links that block the ticket and are not done are fetched as well, with their descriptions inline under **Open blockers**. Rich text (tables, panels, task lists, code blocks) is converted from Atlassian Document Format.

- Pass the key explicitly; the script does not infer it from the branch.
- Custom fields appear by id (`customfield_12345`) because acli does not return field names.
- Blocker detection matches the link's relation text against `JIRA_BLOCKER_PATTERN` (default `blocked by`); set it if a site uses other wording.
- Use raw `acli ... --json` only when you need a field or shape the script does not print.

## Command Execution Policy

Only `acli jira` commands run without explicit user confirmation.

All other commands require explicit user confirmation before execution:
- `acli admin` - Organization administration
- `acli confluence` - Confluence operations
- `acli rovodev` - Rovo Dev AI agent
- Any other non-Jira commands

**For non-Jira commands**: Explain the command and obtain user confirmation before executing.

## Authentication

Use OAuth web-based authentication only. Never use API tokens or environment variables.

### Authentication Error Handling

When a command fails with an authentication error:
1. Check authentication status: `acli jira auth status` or `acli admin auth status`
2. Report the status to the user
3. If not authenticated, instruct user to run: `acli jira auth login --web`
4. Do NOT attempt to authenticate on behalf of the user

### Switching Accounts

If the user has multiple authenticated accounts:
```bash
acli jira auth switch --site mysite.atlassian.net --email user@atlassian.com
acli admin auth switch --org myorgname
```

## Security

### Destructive Operations
The following commands are **destructive or irreversible** — always confirm with the user before executing:
- `acli jira workitem delete` — permanently deletes work items
- `acli jira project delete` — permanently deletes a project and all its work items
- `acli admin user delete` — deletes managed user accounts
- `acli admin user deactivate` — deactivates user accounts
- `acli jira field delete` — moves custom fields to trash

These commands are **impactful but reversible**:
- `acli jira workitem archive` / `unarchive`
- `acli jira project archive` / `restore`
- `acli admin user cancel-delete` — cancels pending deletion
- `acli jira field cancel-delete` — restores field from trash

**Agent safety rules:**
1. Never run destructive commands without explicit user confirmation, even if `--yes` is available.
2. When bulk-targeting via `--jql` or `--filter`, first run a search with the same query to show the user what will be affected.
3. Prefer `--json` output to verify targets before applying destructive changes.
4. Do not combine `--yes` with destructive bulk operations unless the user explicitly requests unattended execution.

## Command Structure

```
acli <command> [<subcommand> ...] {MANDATORY FLAGS} [OPTIONAL FLAGS]
```

Four top-level command groups:
- `acli jira` - Jira Cloud operations (workitems, projects, boards, sprints, filters, dashboards, fields)
- `acli admin` - Organization administration (user management, auth)
- `acli rovodev` - Rovo Dev AI coding agent (Beta)
- `acli feedback` - Submit feedback/bug reports

## Core Concepts

### Command Best Practices
- **Always use `--json`** on read commands (`view`, `search`, `comment list`, `project list`) for machine-readable output.
- **Use `--yes`** on `edit`, `transition`, and `assign` once the user has confirmed the change — it skips acli's own prompt, not the confirmation this skill requires. Never pair it with a destructive or bulk operation; see the agent safety rules under Security.
- **Use `--fields`** to specify return fields (reduces output, improves readability).
- **Use `--limit N`** to cap results (default: 30-50) or `--paginate` for all pages.

### JQL (Jira Query Language)
- JQL is used for searching work items. Pass it via `--jql "..."`.
- All JQL keywords are case-insensitive, but field values are case-sensitive.
- Use `AND`, `OR`, `NOT` for logical operations.
- Common functions: `currentUser()`, `startOfWeek()`, `openSprints()`, `endOfDay()`.

### Shortcuts & Syntax
- **`@me`** - Shorthand for the authenticated user (works in `--assignee`).
- **Labels** - Comma-separated without spaces: `--label "bug,backend,urgent"`.
- **Work item types** - Use Jira issue types: `Task`, `Bug`, `Story`, `Epic`, `Sub-task`. Pass via `--type`.
- **Keys** - Project-prefixed IDs like `PROJ-123`. Multiple keys are comma-separated: `--key "PROJ-1,PROJ-2"`.

### Field Management
- Status names are project-specific. If transition fails, error lists valid statuses.
- For custom fields, use `--from-json` with `additionalAttributes`. Generate template: `acli jira workitem create --generate-json` (see Common Patterns).

### Links
- **`--out` and `--in` work backwards from their names.** `link create` passes them straight to Jira's REST fields, where the work item on the outward side of the sentence goes in `inwardIssue`. For "A blocks B", run `link create --out B --in A --type Blocks`. Seen on `Blocks` and `Issue split`; assume it holds for every type.
- **Don't trust acli's success message.** It reads the flags the intuitive way, so it states the opposite of what Jira stored.
- **Verify every directional link** with `acli jira workitem link list --key A --json`, or by viewing the work item. If it's reversed, delete it by ID (`link delete --id`) and recreate it with the flags swapped.
- Get exact type names from `acli jira workitem link type`; they vary by site (one site calls "Relates" `Related`).

## Common Patterns

### Output Formats
Most list/search commands support: `--json`, `--csv`, and default table output.

### Bulk Operations
Target multiple items via:
- `--key "KEY-1,KEY-2,KEY-3"` - comma-separated keys
- `--jql "project = TEAM AND status = 'To Do'"` - JQL query
- `--filter 10001` - saved filter ID
- `--from-file "items.txt"` - file with keys/IDs (comma/whitespace/newline separated)

Use `--ignore-errors` to continue past failures.

### JSON Templates
Many create/edit commands support `--generate-json` to produce a template, and `--from-json` to consume it:
```bash
acli jira workitem create --generate-json > template.json
# edit template.json
acli jira workitem create --from-json template.json
```

## Jira Command Quick Reference

### Work Items
```bash
# Create
acli jira workitem create --summary "Fix login bug" --project "TEAM" --type "Bug"
acli jira workitem create --summary "New feature" --project "TEAM" --type "Story" --assignee "@me" --label "frontend,p1"

# Search
acli jira workitem search --jql "project = TEAM AND assignee = currentUser()" --json
acli jira workitem search --jql "project = TEAM AND status = 'In Progress'" --fields "key,summary,assignee" --csv

# View
acli jira workitem view KEY-123
acli jira workitem view KEY-123 --json --fields "*all"

# Edit
acli jira workitem edit --key "KEY-123" --summary "Updated title" --assignee "user@atlassian.com"

# Transition
acli jira workitem transition --key "KEY-123" --status "Done"
acli jira workitem transition --jql "project = TEAM AND sprint in openSprints()" --status "In Progress"

# Assign
acli jira workitem assign --key "KEY-123" --assignee "@me"

# Comment
acli jira workitem comment create --key "KEY-123" --body "Work completed"

# Bulk create
acli jira workitem create-bulk --from-csv issues.csv
```

### Projects
```bash
acli jira project list --paginate --json
acli jira project view --key "TEAM" --json
acli jira project create --from-project "TEAM" --key "NEW" --name "New Project"
```

### Boards & Sprints
```bash
acli jira board search --project "TEAM"
acli jira board list-sprints --id 123 --state active
acli jira sprint list-workitems --sprint 1 --board 6
```

## Detailed Command Reference

For complete flag details, parameters, and examples for every command:

- **Jira work item commands** (create, edit, search, assign, transition, comment, clone, link, archive, attachment, watcher): See [references/jira-workitem-commands.md](references/jira-workitem-commands.md)
- **All other commands** (jira project/board/sprint/filter/dashboard/field, admin, rovodev, feedback): See [references/other-commands.md](references/other-commands.md)
