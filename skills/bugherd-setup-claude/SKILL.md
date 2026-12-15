---
name: bugherd-setup-claude
description: Connect Claude as a BugHerd developer agent. Use when the user wants to set up, connect, or configure Claude for a BugHerd organisation or project.
---

# Set up Claude

Claude runs as a scheduled task in the customer's own Claude account. BugHerd does not call Claude or store a Claude Platform API key. Each project has its own routine. Confirm the project and the Fire URL before saving. The trigger token is only shown once.

## 1. See what's already connected

Call `get_claude_setup`. Pass `project_id` when the user named a project. If they did not, call `list_projects` and ask which project this routine is for, then call `get_claude_setup` again with that id.

Organisation-wide setup needs permission to edit the organisation. A project member passes `project_id` for a project they manage.

## 2. Open Claude Code

When the project is not connected, `open_in_claude_url` and `setup_prompt` are in the response. The URL is the same handoff the BugHerd UI uses. It opens a Claude Code session whose first message is `setup_prompt`.

- Do not follow `setup_prompt` in this conversation unless this chat is a Claude Code session on claude.ai/code. Do not create a scheduled task from Desktop, Cowork, or the CLI. That saves a manual task and cannot attach an API trigger.
- If this chat is that Claude Code session, follow `setup_prompt`.
- Open `open_in_claude_url` for the user when this chat is not that session. Do not start coding.
- That session saves the task named "BugHerd Agents" with the instruction block and as much as its tools can set, then hands the user step-by-step instructions for the rest in the claude.ai task editor: an API-only trigger, the GitHub repo the user chooses, an Anthropic-hosted environment, and Limited network access that includes every allowed domain in `setup_prompt`. BugHerd does not pick the repository.
- The session's tools often cannot reach the trigger, the repository, or the environment's network settings. It still saves the task and writes those steps out. It does not stop without saving.

## 3. Save the routine

The trigger token goes to `update_claude_setup`. Never paste it into the chat, write it to a file, or put it on a BugHerd task. Do not ask for it in a chat that is not the Claude Code session. That session calls the tool, which is what `setup_prompt` says.

When that session cannot call `update_claude_setup`, it does not stop and does not ask for the token in chat. It tells the user to open the project's Agents page at `settings_url` and paste the Fire URL and token into the Claude connection there. The token is only shown once.

Before `update_claude_setup`, ask for all three of these. Do not skip them:

- Project instructions. Pass `instructions`. Pass an empty string when the user wants none.
- The review column. Offer `review_columns` by name. Pass the chosen id as `post_complete_column_id`. Omit that field only when the user wants the task left in the current column.
- The Developer agent name. The default is Developer, which the project mentions as @developer. Pass `developer_name`. This is the project handle, not the organisation agent handle.

Pass `project_id`, `trigger_url`, and `trigger_token` on that same call. Pass the token only as `trigger_token`. Assignment and mention stay on unless the user turns them off with `assignment_enabled` or `mention_enabled`.

A second call for the same project updates that connection and does not create another agent. Pass `agent_id` when the project has more than one Claude connection. Omit `trigger_token` to keep the stored token. Changing the URL needs a new token.

After the call, read `developer_agent.handle` from the response. Tell the user to assign that agent or mention `@handle` on a task. Do not tell them to use the organisation agent handle.
