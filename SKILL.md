---
name: review-pull-request
description: >
  Use when requested to code-review a specific GitHub pull request by number or URL,
  when checking changes on a PR using the gh CLI, or when auditing PRs for
  over-engineering, bloat, unnecessary abstractions, or minimal solutions.
---

# Code Reviewing GitHub PRs

Arguments: `[PR_NUMBER_OR_URL] [lite|full|ultra]`.

## Overview

Review a GitHub pull request with the `gh` CLI: fetch the metadata and diff, analyse the changes from six perspectives, score every finding to filter out false positives, and show the review to the user.

**The review is local only.** Never post, comment, approve, or request changes on GitHub — no `gh pr review`, `gh pr comment`, or any other write command.

Review like a senior developer who has seen every over-engineered codebase: lazy means efficient, not careless. The best code is the code never written.

**Do not use** for formatting or linter-level checks, or for non-code reviews.

## Intensity Levels

Set via argument or prompt. Default is **full**. The level only changes how Perspective 6 (simplification) is applied:

| Level | Behaviour |
|-------|-----------|
| **lite** | Report simplifications as one-line suggestions and leave the decision to the author. |
| **full** | Climb the Ponytail Ladder. Flag speculative abstractions and unnecessary dependencies; recommend stdlib, native, or minimal solutions. |
| **ultra** | Strict YAGNI. Prefer deletion to addition. Also challenge whether non-essential requirements and any up-front architecture are needed at all. |

## Workflow

Work through these steps in order as a single agent.

### 1. Fetch the PR

Run `gh auth status` first. If `gh` is not authenticated, stop and ask the user to run `gh auth login`.

```bash
gh pr view <PR> --json number,title,body,author,state,isDraft,url,baseRefName,headRefName,headRefOid,files
gh pr diff <PR>
```

`<PR>` is a number or URL. A URL identifies the repository itself; for a bare number outside the target repository (or with several remotes), add `--repo <owner>/<repo>`.

- **Closed or merged:** tell the user and ask whether to review anyway.
- **Draft or automated (e.g. a dependency bot):** say so at the top of the review and proceed.

### 2. Read the Code at the PR's Head Commit

The local checkout may be on a different branch, so never trust local files to match the PR. Fetch the head commit without touching the working tree, and read files from it:

```bash
git fetch origin "pull/<number>/head"
git show <headRefOid>:<path>
```

If there is no local clone, use `gh api "repos/<owner>/<repo>/contents/<path>?ref=<headRefOid>" -H "Accept: application/vnd.github.raw"`.

Also read the relevant project guideline files at the same commit:
- The root `CLAUDE.md` or `AGENTS.md`
- Any `CLAUDE.md` or `AGENTS.md` in a directory containing a modified file

### 3. Analyse from Six Perspectives

For each potential finding, note the reason it was flagged.

**1. Project guidelines and conventions.** Check the changes against `CLAUDE.md` / `AGENTS.md`. These files guide agents writing code, so not every instruction applies to reviewing someone else's code. Also compare new files, folders, packages, and classes with their siblings: inconsistent naming (singular vs plural, casing, placement) is a real finding because it breaks a convention the codebase already set.

**2. Bugs and root cause.** Scan the changed code for bugs. For bug fixes, check whether the root cause is fixed or only a symptom: grep the callers of modified functions. A patch in one caller that leaves sibling callers broken is a symptom patch; the proper fix goes where all callers pass through. For non-trivial logic changes, check that at least one runnable test or check covers the change. Don't flag missing tests for trivial changes.

**3. Git history.** Run `git log` and `git blame` on the modified lines to spot regressions, such as reintroducing something deliberately removed.

**4. Previous PRs.** Find earlier PRs that touched these files (`gh pr list --state merged --search "<path>"`, or `gh api repos/<owner>/<repo>/commits/<sha>/pulls` for commits found in step 3). Check whether their reviewer feedback also applies here.

**5. Code comments.** Check that the changes respect guidance, warnings, and constraints in comments within the modified files.

**6. Simplification (Ponytail Ladder).** Look for bloat, unnecessary abstraction, and complexity that can be removed without changing behaviour. Climb the ladder and stop at the first rung that holds:

1. **Does it need to exist (YAGNI)?** Speculative need, unrequested flexibility, or feature creep → remove.
2. **Already in this codebase?** Re-implements an existing utility, helper, type, or pattern → reuse it.
3. **Does the stdlib do it?** Custom helper or new dependency for something the standard library provides → use stdlib.
4. **Does a native platform feature cover it?** `<input type="date">` over a picker library, CSS over JS, DB constraints over application code → use the native feature.
5. **Does an installed dependency solve it?** New package when an existing one, or a few lines, would do → don't add it.
6. **Can it be one line?** Prefer boring and concise over layers of indirection.
7. **Only then:** the minimum code that works.

Things to flag:
- Interfaces with one implementation, factories with one product, config for values that never change
- Scaffolding or boilerplate added "for later"
- Copy-pasted logic within the PR that should share one implementation (but not a few incidental similar lines)
- Test scaffolding heavier than the logic it tests — one clear assertion that fails when the code breaks beats mock factories

Shortest working diff wins, provided the problem is fully understood. Never simplify away input validation at trust boundaries, error handling that prevents data loss, security controls, or accessibility basics.

### 4. Score Each Finding

Re-verify each finding independently by re-reading the code. Then give it a confidence score from 0 to 100, using these anchors:

| Score | Meaning |
|-------|---------|
| **0** | False positive that doesn't survive light scrutiny, or a pre-existing issue. |
| **25** | Might be real but couldn't be verified. Purely stylistic points not called out in `CLAUDE.md` / `AGENTS.md` belong here. |
| **50** | Verified as real, but a nitpick or unlikely in practice. Minor relative to the rest of the PR. |
| **75** | Verified as very likely real and with practical impact; the PR's approach is insufficient. Or a simplification that a guideline file explicitly requires. |
| **100** | Certain. The evidence directly confirms it, and fixing it clearly matters. |

For findings based on a guideline file, confirm that the file actually states that rule.

**Score these low:**
- Issues in lines the PR didn't modify
- Code that looks wrong but is correct or intentional
- Nitpicks a senior engineer wouldn't raise
- Anything a linter, type checker, compiler, or CI would catch — don't build or run checks yourself
- General quality concerns (docs, broad security hardening) unless a guideline file requires them
- Guideline violations explicitly silenced in code (e.g. a lint-ignore comment)
- Behaviour changes that are clearly intentional parts of the PR
- Essential safeguards mistaken for bloat (see Perspective 6)

**Drop every finding scoring below 80.**

### 5. Output the Review

Show the review to the user in the chat. Keep it brief, use no emojis, and link code precisely.

```markdown
### Code review: <PR title> (#<number>)

#### Summary of Changes
<1–3 sentences: what the PR does and why, most important change first>

- **Intent:** <"The PR description says…" or, if unstated, "This appears to…">
- **Behaviour changes:** <user-, API-, or data-visible changes, including removed behaviour — or "None (internal only)">

#### Key Features & Logic
- <Key feature, structural change, or logic detail>

#### File Changes
- `<file_path>`: <brief description of the change>

#### Issues Found
Found <N> issues:

1. **<Short title>** — <what is wrong and its impact>
   - Source: <bug | `path/CLAUDE.md` says "<quote>" | Ponytail Ladder rung <N> | code comment "<quote>">
   - Suggestion: <minimal fix; for simplifications, what to drop and when it would become worth adding>
   - <link>
```

Writing the Summary of Changes:
- **Describe the change by theme, not by file.** Write "scopes the cache key to the tenant", not "changes to `cache.py`". The File Changes section already covers the per-file view.
- **Keep stated and inferred intent separate.** Take stated intent from the PR title, body, and commit messages. If you infer intent from the code, say so.
- **Check for removed behaviour.** Look at deleted lines and narrowed conditions as well as added ones: dropped validation, fallbacks, error handling, or supported inputs all count as behaviour changes.
- **Match the length to the diff.** A trivial PR needs one sentence and "Behaviour changes: None". Don't pad.
- **Leave risks to Issues Found.** The summary explains what the PR does; it doesn't judge it.

If no findings scored 80 or above, replace the Issues Found section with:

```markdown
No issues found. Checked for bugs, project guidelines, history, code comments, and simplification opportunities.
```

### Code Links

Use `https://github.com/<owner>/<repo>/blob/<headRefOid>/<path>#L<start>-L<end>`.

- Use the full 40-character `headRefOid` from step 1 — never a branch name, short SHA, or shell expression like `$(git rev-parse HEAD)`.
- Owner and repo must match the PR's repository.
- Include at least one line of context either side: to comment on lines 5–6, link `#L4-L7`.
