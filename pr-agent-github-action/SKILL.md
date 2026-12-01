---
name: pr-agent-github-action
description: "Use when adding PR-Agent to a GitHub repository as a GitHub Action: the workflow file, required permissions and secrets, env-based configuration, synchronize and review_requested triggers, and the security trade-offs of pull_request_target for fork PRs."
version: 1.0.0
author: The-PR-Agent community
license: MIT
---

# PR-Agent as a GitHub Action

Use this skill when an agent should wire automatic PR-Agent reviews into a GitHub repository. Follow the docs for the current workflow YAML; do not invent a second copy of the action setup.

## Docs

- [GitHub installation — Run as a GitHub Action](https://docs.pr-agent.ai/installation/github/#run-as-a-github-action) — workflow, secrets, permissions, fork PRs
- [Automations and usage](https://docs.pr-agent.ai/usage-guide/automations_and_usage/) — `pr_actions`, push triggers, and auto commands
- [Configuration file](https://docs.pr-agent.ai/usage-guide/configuration_options/) — env and `.pr_agent.toml` overrides

## Decisions and gotchas

- Add an `OPENAI_KEY` (or other model) repository secret. Pass `GITHUB_TOKEN` through `env` even though Actions provides it; without that, targeted events fail with `GITHUB_TOKEN not set`.
- Grant `contents: read`, `issues: write`, and `pull-requests: write`. Prefer pinning `uses: the-pr-agent/pr-agent@...` to a release tag or SHA instead of `@main`.
- `issue_comment` enables `/review`, `/describe`, `/ask ...` from PR comments. Skip bot senders (`github.event.sender.type != 'Bot'`).
- Push reviews need two places: add `synchronize` to the workflow `on.pull_request.types` list **before** enabling push behavior, then either add `"synchronize"` to `github_action_config.pr_actions` or set `github_action_config.handle_push_trigger` for `push_commands`. Leaving it out of the workflow types means GitHub never delivers the event.
- With both `opened` and `review_requested` enabled, the Action skips the initial `review_requested` when it coincides with open, so commands run once.
- Fork PRs on `pull_request` get no secrets and a read-only token. `pull_request_target` restores secrets but runs with base-repo privileges on untrusted contributions — explain that trade-off before switching, and never check out and execute fork code in that job.
