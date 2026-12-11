---
name: bugherd-setup-claude
description: Connect Claude as a BugHerd developer agent. Use when the user wants to set up, connect, or configure Claude for a BugHerd organisation or project.
---

# Set up Claude

Claude runs as a scheduled task in the customer's own Claude account. BugHerd does not call Claude or store a Claude Platform API key. Each project has its own routine. Confirm the project and the Fire URL before saving. The trigger token is only shown once.

## 1. See what's already connected

Call `get_claude_setup`. Pass `project_id` when the user named a project. If they did not, call `list_projects` and ask which project this routine is for, then call `get_claude_setup` again with that id.

Organisation-wide setup needs permission to edit the organisation. A project member passes `project_id` for a project they manage.

## 2. Open the setup prompt

When the project is not connected, `setup_prompt` and `open_in_claude_url` are in the response.

- If you are Claude, follow `setup_prompt` in this conversation. Do not start coding.
- Otherwise, open `open_in_claude_url`, or give the user `setup_prompt` to paste into a new Claude session.

The prompt asks which GitHub repository the project uses and creates an API-only scheduled task. BugHerd does not pick the repository.

## 3. Save the routine

Ask the user for the Fire URL and the trigger token. Pass them only to `update_claude_setup` with `project_id`. Do not repeat the token, write it to a file, or put it on a BugHerd task.

Optional fields match the project screen: `instructions`, `assignment_enabled`, `mention_enabled`, `enabled`, and `post_complete_column_id` from `review_columns`. Leave the column unset to keep the task where it is.

A second call for the same project updates that connection and does not create another agent. Pass `agent_id` when the project has more than one Claude connection. Omit `trigger_token` to keep the stored token. Changing the URL needs a new token.

Tell the user the agent's `handle`. They assign work by assigning that agent or mentioning `@handle` on a task.
