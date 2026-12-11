# review-pull-request

An agent skill for reviewing GitHub pull requests for bugs, project conventions, regressions, and unnecessary complexity. Reviews stay local: the skill does not post comments or approvals to GitHub.

## Install

Requires Node.js and npm to run the installer. Using the skill requires Git and an authenticated [GitHub CLI](https://cli.github.com/).

Install globally to make the skill available across projects, then select your agents when prompted:

```sh
npx skills add younghoandrewchaa/review-pull-request -g
```

To explicitly install for both Claude Code and Codex:

```sh
npx skills add younghoandrewchaa/review-pull-request -g -a claude-code -a codex
```

## Update

Check periodically for available skill updates:

```sh
npx skills check
```

Update this globally installed skill:

```sh
npx skills update review-pull-request -g
```

To update all globally installed skills, run `npx skills update -g`.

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
