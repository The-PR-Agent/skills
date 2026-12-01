---
name: pr-agent-cli
description: "Use when running PR-Agent from the command line against a hosted PR/MR (GitHub, GitLab, Bitbucket, Gitea, Azure DevOps) or a local branch: review, describe, improve, ask, add_docs, generate_labels, similar_issue, via Docker, pip or uv, including saving a review to a file without publishing."
version: 1.0.0
author: The-PR-Agent community
license: MIT
---

# PR-Agent CLI

Use this skill when an agent should run [PR-Agent](https://github.com/The-PR-Agent/pr-agent) from a terminal against a PR/MR URL or a local branch. Prefer the official docs for install steps and command flags rather than inventing workflows.

## Docs

- [Run locally](https://docs.pr-agent.ai/installation/locally/) — Docker, pip extras, uv from source, secrets, env overrides
- [Commands](https://docs.pr-agent.ai/commands/) — `describe`, `review`, `improve`, `ask`, and the rest
- [Local git provider](https://docs.pr-agent.ai/usage-guide/local_git_provider/) — review a clean local branch with no hosted PR
- [Automations and usage](https://docs.pr-agent.ai/usage-guide/automations_and_usage/#local-repo-cli) — CLI overview

## Decisions and gotchas

- You need an LLM key (for example `OPENAI__KEY`) and, for hosted PRs, a git token with repo scope. Any setting can be an env var `SECTION__KEY=value`.
- Install the provider extra that matches the host (`pr-agent[github]`, `gitlab`, `bitbucket`, `azure`, `gitea`, or `all`). `similar_issue` needs `uv sync --group similar-issue`.
- Hosted commands publish comments and labels. To inspect privately, put `--output review.md` before the command: `pr-agent --pr_url <url> --output review.md review`.
- For a local branch with no PR, set `CONFIG__GIT_PROVIDER=local` and pass the target branch as `--pr_url`. The working tree must be clean; shallow clones need enough history for `git merge-base`.
- Opaque litellm errors such as `OpenAIException - Connection error.` almost always mean a wrong key, token, or provider setting — check those before deeper debugging.
