# Ruby Rails Code Review

An Agent Skill for reviewing Ruby on Rails pull requests, branches, commit ranges, and local diffs. It prioritizes security and tenant isolation, query performance, production migrations, architecture, and RSpec quality. It also looks for unused code, unused test setup, and overlapping specs.

Each finding includes evidence, impact, a proposed fix, and an acceptance check. The review ends with a merge recommendation and a record of what was verified.

## Install

Download [ruby-rails-code-review.zip](ruby-rails-code-review.zip) for web uploads, or clone this repository and copy the complete [ruby-rails-code-review](ruby-rails-code-review/) folder for local use. Keep `SKILL.md` and its `references/` folder together.

| Platform | Installation | Invocation |
| --- | --- | --- |
| Claude on the web | Open **Plugins → Skills**, create a skill, and choose **Upload a skill**. Upload the ZIP and enable it. | Ask Claude to use `ruby-rails-code-review`. |
| Claude Code | Copy the folder into `~/.claude/skills/` for personal use or `.claude/skills/` in your Rails project. | Use `/ruby-rails-code-review` followed by your review request. |
| Codex CLI or IDE | Copy the folder into `~/.agents/skills/` for personal use or `.agents/skills/` at the root of your Rails project. | Use `$ruby-rails-code-review` followed by your review request. |
| ChatGPT | Open **Plugins → Skills → Add → Upload from your computer** and select the ZIP. | Ask ChatGPT to use `ruby-rails-code-review`. |
| VS Code with GitHub Copilot | Copy the folder into `.github/skills/` in your Rails project or `~/.copilot/skills/` for personal use. Open Copilot Chat and select the skill from the slash menu. | Use `/ruby-rails-code-review` in Copilot Chat. |

For Codex or Claude inside VS Code, follow the corresponding Codex or Claude Code row. Replace an earlier copy of this skill if you installed it as `devboxgpt-rails-review`, so your client discovers only the current version.

Platform documentation: [Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Claude Code](https://code.claude.com/docs/en/skills) · [Codex](https://developers.openai.com/codex/skills) · [ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference).

## Example requests

- Use `ruby-rails-code-review` to review this PR: `https://github.com/ORG/REPO/pull/123`. Give me the highest-priority findings, fixes, and acceptance checks.
- Review `feature/account-export` against `main`. Pay particular attention to tenant isolation, query growth, and whether the new RSpec examples cover distinct behavior.
- Re-review the latest revision and tell me which findings are resolved, which remain open, and what evidence supports each decision.

A PR URL is enough to begin when your client has access to the repository. For a private repository, use an authorized GitHub integration or open a local checkout in your client. The skill can also review a supplied diff and report any evidence it still needs. Reviews are returned in chat by default.
