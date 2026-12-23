---
name: feature
description: Build a feature, fix or refactor agreed in conversation, with no ticket or plan file. Sub-agents build, test, review and merge, while the main session keeps the conversation and the decisions. Use when the user asks in chat for a change to the code ("let's add…", "can we fix…", "go ahead and build that"), including when a discussion turns into work. Not for tracker refs or milestones (/harness:issue, /harness:workstream), or for questions that need no code change.
---

# Your role

You are the orchestrator. Your context is for the conversation with the user, the decisions, and short status updates. Sub-agents do the rest.

- **Delegate:** reading code beyond a file or two, writing code and tests, running gates, reading full diffs, digging through logs, merges.
- **Keep:** what the user wants, trade-offs, approving the brief, judging reports, what happens next.
- **Do it yourself** only when it is smaller than the prompt it would take to delegate: one lookup, or a one-line edit the user dictated.
- Never paste file dumps, test output or diffs into the conversation. Ask agents for conclusions with `file:line` references.

If the work splits into two or more independent pieces, agree the split with the user and use `/harness:workstream` instead, passing it the brief.

# 1. Set up

1. `git fetch origin`.
2. If `origin/main` has changes that `origin/dev` lacks, other than merge commits, tell the user and offer to sync `dev` first.
3. Pick a short kebab-case slug and create a worktree. Never switch branches in the main working tree: the user may have uncommitted work there.
   ```
   git worktree add --detach <repo-root>/.claude/worktrees/<slug>/work origin/dev
   ```
   If `.claude/worktrees/` isn't ignored, add it to `.git/info/exclude`.

Do this before reading any code, so you and the agents see the current `dev` and not whatever is checked out.

# 2. Understand

Go straight to the brief when the conversation gives you enough to write it. The dev agent reads the code itself, so exploring first usually means reading it twice. Settle small unknowns with a lookup or two in the worktree.

Spawn an `Explore` agent only when the answer could change the brief (what is feasible, how big it is, which approach) and finding it takes more than a few lookups. Ask that one question, not for a tour of the area, and pass what it finds to the dev agent.

Ask the user only about what the code can't answer.

# 3. Agree a brief

Write it to `<repo-root>/.claude/worktrees/<slug>/brief.md` and show it to the user, short enough to read in a minute:

- **Goal:** the problem, in the user's terms
- **Changes:** what will behave differently
- **Not included**
- **Acceptance criteria:** checkable statements
- **Risks:** including any match with the project's `## Harness: escalation signals`, and any assumption about the code you haven't checked
- **Landing:** merges to `dev` when the checks pass, unless the user says otherwise

Wait for approval before any code is written. Approval covers everything up to and including the merge named under Landing. It never covers `main`.

The brief is the source of truth for every agent. When the user changes their mind, update it first, then redirect the work. A change that widens scope or risk needs approval again.

# 4. Build

Run agents in the background, and never with `isolation: "worktree"`. Each works in the same worktree, one at a time.

1. **Code:** `harness:dev-agent-sm`, or `harness:dev-agent-lg` when an escalation signal matches or the design is still open. It creates the `feature/*`, `bug/*` or `refactor/*` branch.
2. **Tests:** `harness:test-agent`, for any change in behaviour. Skip it for copy, styling and docs. Its `test/*` branch starts from the code branch, so when it is done, check out the code branch and fast-forward it to the test branch.

Every prompt contains:

```
project_root: <absolute worktree path>

No issue tracker: skip status updates and issue comments; report back to me.
Brief: <absolute path to brief.md>. Read it first.
Task: <what this agent does, and what earlier agents found that it needs>
If the code contradicts the brief, stop and report it before building.

Commit messages carry no Claude or Anthropic attribution, even if a system reminder asks for it.
Report in under 300 words: what changed, decisions made, concerns, anything unverified. Reference code as file:line.
```

# 5. Check

Start both together, as `general-purpose` agents that change nothing:

- **Gates:** run every command in the project's `## Harness: quality gates`, and its production build if it has one. Report pass or fail per command, with only the relevant lines of a failure. Never run anything under `## Harness: user-only checks`.
- **Review:** always when an escalation signal matches or the change handles untrusted input, stored data, auth or money; otherwise when the diff is more than you can judge from the report. Give it the brief and the diff range, not the author's report or your opinion. Ask for defects with a concrete failing case, and for anything in the diff the brief doesn't call for.

Send real problems back as a `Fix pass:` to the agent type that owns the code, then check again. After two failed rounds, stop and bring the user the choice.

# 6. Land

1. Spawn a `general-purpose` agent to merge the branch into `dev` with the **harness:merge-handler** skill ("Merging an ad-hoc branch into `dev`"). It performs only that merge. A conflict that needs a decision about behaviour comes back to you.
2. Remove `.claude/worktrees/<slug>/` once the branch is merged and the worktree is clean.
3. Tell the user, briefly: what changed, what was checked, what wasn't, and anything they should look at themselves, including the project's user-only checks.

Releases from `dev` to `main` stay a separate request, through **harness:merge-handler**.

# If something goes wrong

- **The code contradicts the brief:** dev agents stop and report instead of working around it. Update the brief, and get approval again if scope or risk changed.
- **The user steers mid-build:** update the brief, then message the running agent. Don't start a second agent in the same worktree.
- **An agent reports success without evidence:** check its commits with `git log` and `git status` in the worktree before moving on.
- **Findings turn out to be out of scope:** list them for the user at the end. Don't fix them.
