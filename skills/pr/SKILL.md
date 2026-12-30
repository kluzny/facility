---
description: Draft and apply a pull request or merge request description from the current branch. Works with GitHub (gh) and GitLab (glab).
disable-model-invocation: true
allowed-tools: Read Bash(git push *) Bash(gh *) Bash(glab *) Agent
---

**Announce at start:** "Running /pr — spawning agent to gather branch context and draft a description."

## Phase 1 — Draft (subagent)

Spawn the `git-draft-pr` agent (`subagent_type: "git-draft-pr"`) with the prompt "Draft a PR/MR description for the current branch."

The agent returns a JSON object:

```json
{
  "platform": "github",
  "branch": "feature-branch",
  "base": "master",
  "existing_pr": null,
  "suggested_title": "Short PR title",
  "draft": "## Summary\n\n...\n\n## Key Changes\n\n- ...",
  "ticket": "#3",
  "preserved": ["Follow-up work", "Testing notes"]
}
```

When a PR/MR exists, the agent reads its current description and carries supplemental content (working notes, follow-up work, testing steps, links, checklists) into `draft`; `preserved` lists what it kept.

## Phase 2 — Preview and Confirm

Show the **complete draft text** verbatim — exactly as it would appear in the PR/MR description. Do not summarize or describe it.

If `preserved` is non-empty, list those sections after the draft so the user can confirm nothing from the existing description was lost. **Apply** replaces the whole description, so content missing from the draft is gone once applied.

If the draft includes a `Closes #N` line, call it out explicitly and ask the user to confirm it refers to the correct issue before proceeding.

If `existing_pr` is `null`, ask: "No open PR/MR found for this branch — would you like to create one?"

Then offer the appropriate actions based on platform and whether a PR/MR exists. When no PR/MR exists, present them as a numbered list in this order: 1) Create, 2) Create as draft, 3) Revise, 4) Cancel.

**GitHub (PR exists):**
- **Apply** — `gh pr edit <number> --body "<draft>"`
- **Add as comment** — `gh pr comment <number> --body "<draft>"`

**GitHub (no PR):**
- **Create PR** — confirm or revise the suggested title, then:
  1. `git push -u origin <branch>` — push the branch if not already pushed
  2. `gh pr create --title "<title>" --body "<draft>"`
- **Create PR as draft** — same as **Create PR**, but add `--draft` to `gh pr create`

**GitLab (MR exists):**
- **Apply** — `glab mr update <number> --description "<draft>"`
- **Add as comment** — `glab mr note <number> --message "<draft>"`

**GitLab (no MR):**
- **Create MR** — confirm or revise the suggested title, then:
  1. `git push -u origin <branch>` — push the branch if not already pushed
  2. `glab mr create --title "<title>" --description "<draft>"`
- **Create MR as draft** — same as **Create MR**, but add `--draft` to `glab mr create`

**Unknown platform:**
- Tell the user the platform could not be detected from the remote URL
- Show the draft for manual copy-paste
- Do not attempt any gh or glab commands

**Either platform:**
- **Revise** — accept changes from the user and re-spawn the agent if the diff needs re-reading, otherwise revise the draft inline, keeping any preserved content unless the user asks to remove it
- **Cancel** — do nothing

When constructing gh or glab commands, always pass multi-line body text via a heredoc to avoid shell quoting issues with quotes or special characters in the draft:

GitHub (`gh`) — uses `--body`:
```
gh pr create --title "<title>" --body "$(cat <<'EOF'
<draft>
EOF
)"
```

GitLab (`glab`) — uses `--description` (never `--body`, which is not a valid flag):
```
glab mr create --title "<title>" --description "$(cat <<'EOF'
<draft>
EOF
)"
```

Never create, apply, or comment until the user explicitly confirms their choice.
