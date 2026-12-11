---
name: bugherd-setup-copilot
description: Connect GitHub Copilot as a BugHerd developer agent. Use when the user wants to set up, connect, or configure Copilot for a BugHerd organisation or project.
---

# Set up GitHub Copilot

Copilot runs on the customer's GitHub account. BugHerd does not sign in to GitHub from chat. Confirm the repository and branch with the user before saving.

## 1. See what's already connected

Call `get_copilot_setup`.

- If `github_account.connected` is false, stop. Send the user to `settings_url` and ask them to choose GitHub Copilot, then Connect GitHub. When they say that is done, call `get_copilot_setup` again.
- If `next_step` says to pass `integration_id`, ask which GitHub connection to use.

## 2. Choose the repository and branch

Call `list_copilot_repositories`. Ask which repository this project uses.

Call `list_copilot_branches` with that `repository`. Ask which base branch to use. Leaving it unset uses the repository default.

## 3. Save

Call `update_copilot_setup` with `project_id` and `repository`. Include `base_ref` when they chose a branch, and `instructions` only when they asked for extra rules.

This enables Copilot, creates the GitHub Copilot agent, links the repository to the project, and registers the reporting webhook.

Tell the user the agent's `handle`. They assign work by assigning that agent or mentioning `@handle` on a task. A webhook that is not yet `reporting_verified` is waiting on GitHub.
