---
name: token-max
description: >
  Use the plan budget left at the end of the day: read the 5-hour and weekly
  limits, then propose work that runs without the user (code review of
  unmerged local branches, tasks from ~/.claude/ostack-todo.md) and run the
  chosen items while the weekly budget allows it. Use for "token max", "il me
  reste des tokens", "utilise le budget restant", "lance du travail pour ce
  soir".
---

# Token max

Spend the budget left in the plan on work the user reads later. You only
read, review and write reports: you never change code, commit, push, or write
to an outside service.

## 1. Check the budget

Call `mcp__ccd_session_mgmt__get_usage` (load it with ToolSearch if it is
deferred). Not available, or `plan.status` is not `ok` → say the plan limits
cannot be read in this session, and stop.

The 5-hour window is not a budget of its own: every token spent also counts in
the weekly windows. Spend only what the week has not used yet.

For each weekly window, with the current time from `date -u +%s`:
- elapsed % = 100 × (1 − (`resetsAt` − now) / 7 days)
- margin = elapsed % − `percentUsed`

Keep the smallest margin. Margin ≤ 0, or 5-hour window ≥ 90 % → show the
numbers, say there is no budget to spend, and stop.

## 2. Read the todo file

Read `~/.claude/ostack-todo.md`. Missing → say so and stop.

- `## Repos`: root folders that hold the Git repos.
- `## Tâches`: one task per line, `- [ ] <repo> : <task>`. Keep only the
  unchecked lines.

List the repos under each root:

```bash
find <root> -maxdepth 5 -name .git -prune -print 2>/dev/null
```

`<repo>` in a task is a folder name from that list, or an absolute path. No
match, or more than one → skip the task and say why at step 4.

## 3. Find the branches to review

The base is the branch feature branches are merged into, from the user's
instructions or the `CLAUDE.md` files. A repo without that branch is skipped.

For each repo:

```bash
git -C <repo> fetch -q origin <base>
git -C <repo> for-each-ref --format='%(refname:short) %(objectname) %(committerdate:unix)' refs/heads
```

Keep a local branch only if:
- it is not a long-lived branch of the user's branch flow (e.g. `develop`,
  `release`, `main`);
- its last commit is less than 14 days old;
- it has commits not in the base: `git -C <repo> rev-list --count origin/<base>..<branch>` > 0;
- it was not reviewed at the same commit already:
  `grep -rlx "Commit: <sha>" ~/.claude/ostack-token-max 2>/dev/null` finds
  nothing.

## 4. Propose

Write the list in the user's language. Number items 1, 2, 3… across the
whole list, todo tasks first, then branches from the most recent commit:

```
Budget: 5-hour <x> %, weekly <y> % for <z> % of the week elapsed → margin <m> %.

### Tasks (~/.claude/ostack-todo.md)
1. <repo> : <task>

### Branches to review
2. <repo> — <branch> (<n> commits, last one <d> days ago)

Skipped: <task or repo, and why>
Already reviewed at the same commit: <N>
```

Nothing to propose → say so and stop.

End with "Which ones shall I run? (e.g. 1, 3, or all)" in the user's
language, and wait. This is the only question: after the answer, run
everything without asking again.

## 5. Run

One item at a time, in the order of the list. Before each item, call
`get_usage` again and compute the margin as in step 1. Margin ≤ 0, or 5-hour
window ≥ 90 % → stop: the items left are not run.

Write the reports in `~/.claude/ostack-token-max/<YYYY-MM-DD>/`.

**Branch review.** Check out the branch in a temporary worktree, so the
user's working copy is never touched:

```bash
w=$(mktemp -d "${TMPDIR:-/tmp}/ostack-token-max.XXXXXX") && git -C <repo> worktree add -q --detach "$w" <branch>
f=$(mktemp "${TMPDIR:-/tmp}/ostack-review.XXXXXX") && git -C "$w" diff $(git -C "$w" merge-base HEAD origin/<base>)...HEAD > "$f" && echo "$f"
```

Follow steps 2 to 4 of `${CLAUDE_SKILL_DIR}/../code-review/SKILL.md` (as an
absolute path), with `$w` as the repository and `$f` as the diff file. Write
the step 4 report to `<repo>--<branch>.md` (`/` in the branch replaced by
`-`) instead of the chat, without its closing question, starting with:

```
# <repo> — <branch>
Commit: <sha>
Base: origin/<base>
```

Then remove the worktree, even if the review failed:

```bash
git -C <repo> worktree remove --force "$w"
```

**Todo task.** Launch one `general-purpose` agent with exactly this prompt:

```
Repository: <absolute path of the repo>
Task: <the task, as written>

Analyze only. Do not edit any file. Do not run a command that changes the
repo (commit, push, checkout, reset, stash…) or writes to an outside service.
If the task asks for a change, describe it and give the diff in your answer
instead of applying it.

Answer in <the user's language>: what you found, with path:line references,
then what to do next.
```

Write its answer to `todo-<n>.md` (`<n>` = the item number), starting with
`# <repo> : <task>`. Then check the task in `~/.claude/ostack-todo.md`:
`- [ ]` → `- [x]`.

## 6. Report

In the user's language:
- One line per item run: `<item> — <report file>`, plus the verdict for a
  branch review.
- The items not run, and why (budget, error).
- The budget at the end: 5-hour %, weekly %, margin.

## Rules

- Never change code, commit, push, check out, stash or reset in the user's
  repos: reviews run in a temporary worktree.
- Never write to an outside service (issue tracker, Git host, chat).
- In `~/.claude/ostack-todo.md`, only check done tasks. Change nothing else.
