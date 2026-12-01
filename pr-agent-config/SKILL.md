---
name: pr-agent-config
description: "Use when configuring PR-Agent with .pr_agent.toml, a global configuration, or an external URL: precedence, per-command sections, extra_instructions, host-controlled settings the repo file cannot set, changing the model, and testing config from a branch."
version: 1.0.0
author: The-PR-Agent community
license: MIT
---

# Configuring PR-Agent

Use this skill when an agent should tune PR-Agent output or debug why a setting has no effect. Keep `.pr_agent.toml` minimal and link to the docs for the full option list.

## Docs

- [Configuration file](https://docs.pr-agent.ai/usage-guide/configuration_options/) — local, global, external URL, and precedence
- [Configuration reference](https://docs.pr-agent.ai/usage-guide/configuration_reference/) — every option by section
- [Changing a model](https://docs.pr-agent.ai/usage-guide/changing_a_model/) — `config.model`, fallbacks, and provider keys
- Defaults live in [`pr_agent/settings/configuration.toml`](https://github.com/The-PR-Agent/pr-agent/blob/main/pr_agent/settings/configuration.toml)

## Decisions and gotchas

- Precedence (later wins over earlier layers for the same key): built-in defaults, then `--extra_config_url`, then org/global settings, then repo `.pr_agent.toml`, then env (`SECTION__KEY`) and CLI args (`--section.key=value`).
- Each command reads its own section (`review` → `[pr_reviewer]`, `describe` → `[pr_description]`, and so on). Prefer `extra_instructions` and a few toggles over copying the whole defaults file.
- Host-controlled settings are ignored in `.pr_agent.toml` and rejected in command arguments: provider endpoints (`openai.api_base`, `ollama.api_base`, …), auth/TLS (`github.deployment_type`, `gitlab.auth_type`, …), and Jira credentials. Set those on the host. Gitea also needs `GITEA__REPO_SETTING=.pr_agent.toml` on the host before a repo file is read.
- The repo file is normally read from the default branch. To try a branch first (GitHub/GitLab CLI): `--config-branch=<branch>`. Never point that at untrusted or PR-derived refs.
- Set `config.output_relevant_configurations = true` when debugging which settings a command actually used.
