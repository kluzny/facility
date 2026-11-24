---
description: Assess one piece of code review feedback on its merits — verify its claims against the code, cited rules, and docs; name the concrete risk; rate severity; and propose research-backed fixes, easiest first. Reports only; never edits code or posts to a PR.
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Bash(git diff *), Bash(git log *), Bash(git show *), Bash(git blame *), Bash(git merge-base *), Bash(git rev-parse *), Bash(git symbolic-ref *), Bash(gh pr view *), Bash(gh pr diff *), WebSearch, WebFetch
---

**Announce at start:** "Running /check — verifying this feedback against the code and assessing its merits."

## What this skill does

Takes a review finding (pasted from a human reviewer, `/nit`, or `/code-review`) and answers four questions about it:

1. **Accuracy** — is each claim in the finding true?
2. **Risk** — what concretely goes wrong if it's left as is?
3. **Severity** — how much does that matter for this change?
4. **Solutions** — what fixes are available, grounded in precedent, easiest first?

**This skill only reports.** It does not edit files, commit, or post to a PR. After the report, offer to apply the recommended fix; act only if the user says so.

## Phase 1 — Parse the finding

Use the skill arguments as the finding. If none were given, ask for it.

Break the finding into its separate, checkable claims. For example:

> `app/services/repos/poll.rb:52`: a new guard silently skips quiet PRs below research with a bare `next`, with no event and no `idle!` call. CLAUDE.md requires a recorded event for every guard clause.

contains these claims:
- a guard exists at `poll.rb:52` and uses a bare `next`
- the guard is new in this change
- it records no event and does not call `idle!`
- CLAUDE.md requires a recorded event for every guard clause

If several findings were pasted, assess them one at a time in the order given, with a full report for each.

## Phase 2 — Gather context

- Find the change under review: `gh pr view --json number,title,body,baseRefName,headRefOid` for the current branch. With no PR, diff against the default branch's merge base (`git symbolic-ref refs/remotes/origin/HEAD`, then `git merge-base`).
- Read the PR description. A recorded decision, deferral ticket, or stated scope that covers the finding changes its severity, as in `/nit`.
- Read the cited location with enough surrounding code to understand the control flow, not just the cited line. Line numbers drift: if the cited line doesn't match the description, locate the code the finding describes and note the corrected line.

## Phase 3 — Verify each claim

Check every claim from Phase 1 against a primary source, and record the evidence (`file:line`, commit, or URL) for each:

| Claim type | Verify against |
|---|---|
| What the code does | The code itself; trace callers and callees until the behavior is certain |
| "New" / "introduced" / "regression" | `git diff <base>...HEAD`, `git blame`, `git log -L` |
| "Rule X requires Y" | The cited rule's actual text (`CLAUDE.md`, `AGENTS.md`, `docs/agents/`, linter config). Quote it. Note if the rule is narrower or broader than the finding says |
| "Library/framework behaves like Z" | Official docs or the installed library source for the version in the lockfile (WebFetch/WebSearch for docs) |
| "Elsewhere we do W" | Grep for sibling instances; count how many follow the pattern and how many don't |

Look for what the finding missed as well as what it said: a sibling guard that already does it right is both evidence and the likely fix; a test that covers the path may lower the risk.

Rate the finding:
- `accurate` — every claim holds
- `partly accurate` — the core point holds, but a detail is wrong (wrong line, overstated rule, wrong "new")
- `inaccurate` — the core point does not hold; say what's actually true
- `unverifiable` — the evidence needed isn't available here (runtime data, another repo); say what would settle it

If the finding is `inaccurate`, skip to the report: give the evidence and no solutions.

## Phase 4 — Assess risk and severity

**Risk:** describe the concrete failure, not the category. Name the trigger, what happens, and who notices and when. "Quiet PRs below the research threshold are skipped with no event, so they disappear from the activity log and stay non-idle, getting re-polled every cycle" — not "observability concern". If the risk is only a convention breach with no behavioral effect, say so; that's a legitimate, smaller risk.

**Severity**, on the same scale as `/nit`:
- `blocking` — correctness, security, data loss, or broken behavior; fix before merge
- `major` — meaningfully hurts reliability, observability, or maintainability; should fix
- `minor` — low impact, worth fixing
- `nit` — style or wording only
- `covered` — the PR description already answers it

Weigh the reviewer's framing, but rate on the verified risk: a finding marked "nit" that hides a correctness bug is `blocking`, and a "must fix" that is a pure convention breach is `minor`. A documented repo rule being broken lifts severity to at least `minor`.

## Phase 5 — Propose solutions

Propose one to three high-level fixes, easiest first. Ground each one in research:
- **Repo precedent first** — the sibling code that already handles this correctly (`file:line`). Matching it is usually the easiest and least contentious fix.
- **Then docs or rule text** — the framework API or written convention that prescribes the approach.

For each, give the change in a sentence or a short sketch (not a full patch), its source, and its tradeoff. Mark the one you recommend. If the honest answer is "no change; reply to the reviewer with X", that's a valid solution — say so.

## Phase 6 — Report

Print this, per finding:

```markdown
### /check: <one-line restatement of the finding>

**Verdict:** <accurate | partly accurate | inaccurate | unverifiable> · **Severity:** <level>

**1. Accuracy**
- ✅ <claim> — <evidence, file:line or quote>
- ❌ <claim> — <what's actually true, evidence>

**2. Risk**
<concrete failure: trigger → effect → who notices>

**3. Severity**
<level> — <one-line justification, noting the reviewer's framing if it differs>

**4. Proposed solutions**
1. **(recommended)** <fix> — precedent: <file:line or doc link>. Tradeoff: <...>
2. <fix> — source: <...>. Tradeoff: <...>
```

Keep each section short; the evidence carries the weight. Then ask whether to apply the recommended fix.
