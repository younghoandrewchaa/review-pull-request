# review-pull-request

An agent skill for reviewing GitHub pull requests for bugs, project conventions, regressions, and unnecessary complexity. Reviews stay local: the skill does not post comments or approvals to GitHub.

## Install

Requires Git and an authenticated [GitHub CLI](https://cli.github.com/).

Clone this repository using its URL, then link it into your agent’s skills directory:

```sh
git clone <repository-url> review-pull-request
mkdir -p ~/.agents/skills
ln -s "$PWD/review-pull-request" ~/.agents/skills/review-pull-request
```

For Claude Code, use `~/.claude/skills` as the target directory instead.

## Use

Ask your agent to use `review-pull-request` with a PR number or GitHub URL and an optional intensity:

```text
Use review-pull-request to review https://github.com/owner/repo/pull/123 full
```

- `lite`: brief simplification suggestions.
- `full` (default): check for speculative abstractions and unnecessary dependencies.
- `ultra`: also challenge non-essential requirements and upfront architecture.

See [SKILL.md](SKILL.md) for the complete workflow.

## Origin

Extracted from an existing `review-pr` skill with a fresh Git history. The skill is now named `review-pull-request`.
