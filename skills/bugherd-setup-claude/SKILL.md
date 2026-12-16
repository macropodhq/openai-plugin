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
- That session saves the task named "BugHerd Agents" with the instruction block and as much as its tools can set, then hands the user step-by-step instructions for the rest in the claude.ai task editor: an API-only trigger, the GitHub repo the user chooses, an Anthropic-hosted environment, and Limited network access that includes every allowed domain in `setup_prompt`. Anything else about the task itself is refined there, not here.
- The session's tools often cannot reach the trigger, the repository, or the environment's network settings. It still saves the task and writes those steps out. It does not stop without saving.
- It then sends the user back here with the Fire URL. It does not ask for the trigger token, because the token cannot travel through a chat.

## 3. Save the routine and hand over the link

Setup ends the same way every time: you save everything except the trigger token, and the user opens one link and pastes the token there. Call `update_claude_setup` with `trigger_url`, the repository the user picked as `repository`, and the three answers below. Leave `trigger_token` out unless this chat is the Claude Code session that can read the token itself; never ask for it here, never put it in a file or on a BugHerd task.

BugHerd then stores the connection waiting for that token, and the project row carries `awaiting_token` and `finish_setup_url`. Give the user `finish_setup_url` and nothing else to navigate. It opens that project's Claude connection with the trigger URL and repository already filled in, so the only empty field is the token. Do not send them to the Agents page to find it, and do not start them at the beginning of the connect wizard: the instructions, review column and Developer agent are already saved, and the Developer agent goes live the moment the token does.

Before `update_claude_setup`, ask for all three of these. Do not skip them:

- Project instructions. Pass `instructions`. Pass an empty string when the user wants none.
- The review column. Offer `review_columns` by name. Pass the chosen id as `post_complete_column_id`. Omit that field only when the user wants the task left in the current column.
- The Developer agent name. The default is Developer, which the project mentions as @developer. Pass `developer_name`. This is the project handle, not the organisation agent handle.

Pass `project_id`, `trigger_url` and `repository` on that same call, with those three answers. Assignment and mention stay on unless the user turns them off with `assignment_enabled` or `mention_enabled`.

A second call for the same project updates that connection and does not create another agent. Pass `agent_id` when the project has more than one Claude connection. Omitting `trigger_token` keeps the token already stored for a connected project. Changing the URL needs a new token.

After the call, read `next_step` and relay it as it stands. While the project row says `awaiting_token` the agent is inert: nothing runs, and it is neither assignable nor mentionable until the token is saved. Once the token is in, read `developer_agent.handle` and tell the user to assign that agent or mention `@handle` on a task. Do not tell them to use the organisation agent handle.
