# Ruby Rails Code Review

An Agent Skill for reviewing Ruby on Rails pull requests, branches, commit ranges, and local diffs. It prioritizes security and tenant isolation, query performance, production migrations, architecture, and RSpec quality. It also looks for unused code, unused test setup, and overlapping specs.

Each finding includes evidence, impact, a proposed fix, and an acceptance check. The review ends with a merge recommendation and a record of what was verified.

## Install with one command

With Node.js 22.20 or newer, run this once to install the skill for Claude Code, Codex, and GitHub Copilot in VS Code:

```sh
npx skills add mhussain654/ruby-rails-code-review-skills --skill ruby-rails-code-review -a claude-code codex github-copilot -g -y
```

Keep only the agent identifiers you use to install for fewer clients. Remove `-g` and run from your Rails project root for a project-local install. The installer fetches the [skill](SKILL.md) from GitHub. See the [skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md).

| Client | Start a review |
| --- | --- |
| Claude Code | Type `/ruby-rails-code-review` followed by your review request. |
| VS Code with GitHub Copilot | Select `/ruby-rails-code-review` in Copilot Chat. |
| Codex CLI or IDE | Type `$ruby-rails-code-review` followed by your review request. |

Use `npx skills list -g` to verify a global install.

## Install in Claude or ChatGPT on the web

Use the [upload ZIP](ruby-rails-code-review.zip) for web apps.

| Client | Installation |
| --- | --- |
| Claude | Open **Plugins → Skills**, choose **Upload a skill**, and enable the uploaded skill. |
| ChatGPT | Open **Plugins → Skills → Add → Upload from your computer** and select the ZIP. |

Platform documentation: [Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Claude Code](https://code.claude.com/docs/en/skills) · [Codex](https://developers.openai.com/codex/skills) · [ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference).

## Review a PR or branch

Pass a PR URL or branch name after the skill command. For Claude Code or VS Code with Copilot, use the examples below in chat. In Codex, replace the leading `/` with `# Ruby Rails Code Review

An Agent Skill for reviewing Ruby on Rails pull requests, branches, commit ranges, and local diffs. It prioritizes security and tenant isolation, query performance, production migrations, architecture, and RSpec quality. It also looks for unused code, unused test setup, and overlapping specs.

Each finding includes evidence, impact, a proposed fix, and an acceptance check. The review ends with a merge recommendation and a record of what was verified.

## Install with one command

With Node.js 22.20 or newer, run this once to install the skill for Claude Code, Codex, and GitHub Copilot in VS Code:

```sh
npx skills add mhussain654/ruby-rails-code-review-skills --skill ruby-rails-code-review -a claude-code codex github-copilot -g -y
```

Keep only the agent identifiers you use to install for fewer clients. Remove `-g` and run from your Rails project root for a project-local install. The installer fetches the [skill](SKILL.md) from GitHub. See the [skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md).

| Client | Start a review |
| --- | --- |
| Claude Code | Type `/ruby-rails-code-review` followed by your review request. |
| VS Code with GitHub Copilot | Select `/ruby-rails-code-review` in Copilot Chat. |
| Codex CLI or IDE | Type `$ruby-rails-code-review` followed by your review request. |

Use `npx skills list -g` to verify a global install.

## Install in Claude or ChatGPT on the web

Use the [upload ZIP](ruby-rails-code-review.zip) for web apps.

| Client | Installation |
| --- | --- |
| Claude | Open **Plugins → Skills**, choose **Upload a skill**, and enable the uploaded skill. |
| ChatGPT | Open **Plugins → Skills → Add → Upload from your computer** and select the ZIP. |

Platform documentation: [Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Claude Code](https://code.claude.com/docs/en/skills) · [Codex](https://developers.openai.com/codex/skills) · [ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference).

.

```text
/ruby-rails-code-review https://github.com/ORG/REPO/pull/123
/ruby-rails-code-review branch feature/account-export
/ruby-rails-code-review branch feature/account-export against develop
```

A PR review uses the base branch configured on the PR. For a branch review, pass an explicit base to override automatic selection. If you omit it, the skill uses the intended target when it can determine one from PR or repository metadata. Otherwise, it uses the repository’s default branch, such as `main`. The review reports which base it used.

## Example requests

- Use `ruby-rails-code-review` to review this PR: `https://github.com/ORG/REPO/pull/123`. Give me the highest-priority findings, fixes, and acceptance checks.
- Review `feature/account-export` against `main`. Pay particular attention to tenant isolation, query growth, and whether the new RSpec examples cover distinct behavior.
- Re-review the latest revision and tell me which findings are resolved, which remain open, and what evidence supports each decision.

A PR URL is enough to begin when your client has access to the repository. For a private repository, use an authorized GitHub integration or open a local checkout in your client. The skill can also review a supplied diff and report any evidence it still needs. Reviews are returned in chat by default.
