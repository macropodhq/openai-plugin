---
name: bugherd-create-tasks
description: Create BugHerd tasks from reviews, audits, checklists or user requests, including feedback pinned to a page element with a screenshot. Use when the user asks to log, report, raise or capture feedback, bugs or issues in BugHerd.
---

# Creating BugHerd tasks

## Before you start

1. Find the project and call `get_project_details` (see `bugherd-projects`). Note its websites, statuses and, if you'll tag tasks, call `list_project_tags`.
2. Check the page URL is on one of the project's websites.
3. Pin every task about something on the page. Call `get_pin_script` and follow the instructions it returns.

## Write good tasks

- **One issue per task.** Split a review into separate tasks so each can be assigned and closed on its own.
- **Description** (required, up to 2000 characters): what's wrong, what was expected, and how to see it. Include the checklist item or review rule it came from.
- **Title** (optional, up to 200 characters): short and specific, such as "Checkout button unreadable on mobile".
- **url**: the page the issue is on. For pinned tasks the page comes from the capture instead.
- **severity**: `critical`, `important`, `normal` or `minor`. Leave it out if you're unsure.
- **status**: leave it out to use the project's first column. Pass `"feedback"` to send it to the Feedback inbox for someone to triage, or a column name from the project's `statuses`. An unknown name is refused with the closest match.
- **tags** and **assignees**: use existing tags and project users. Assignees take `{ id }` or `{ email }`.
- **metadata**: key-value details such as the audit tool, rule id or console errors.

When the signed-in user is a client, BugHerd ignores title, severity, status, tags and assignees.

## One task or many

- `create_task` creates one task.
- `bulk_create_tasks` creates up to 40 tasks in one project in a single call, and people get one email listing their new tasks instead of one per task. Use it for audit and checklist runs. Each result has its own `index` and either `task` or `error`, so check every result and retry only the ones that failed.

Before a large batch, tell the user how many tasks you're about to create and in which project.

## Pinned tasks

Call `get_pin_script` once and follow the `instructions` it returns. That is the only pinning procedure.

If `get_pin_script` is missing from your tool list, reconnect the BugHerd MCP server or start a new chat. If it is still missing, create an unpinned task with `url` and tell the user it could not be pinned. Don't attach a file with `get_attachment_upload_url` instead of pinning.

For a page behind a sign-in, a script that cannot run, no way to run code, `screenshot` set to `auto` or `none`, or any other `pin_quality`, follow [references/pinned-feedback.md](references/pinned-feedback.md).

## After creating

- Check `pin_quality` on each created task. `pinned_with_screenshot` means the image is stored, or BugHerd will take it. `pinned_awaiting_upload` means the pin is saved and the screenshot is still pending: follow `screenshot_upload.instructions` before you stop. For any other value, tell the user, and follow the `warnings`.
- To give an existing task a screenshot, or to move its pin, measure the element again and call `update_task` with `capture` and `screenshot: "upload"`. Follow `screenshot_upload.instructions` on the response. The PUT replaces any older screenshot. Don't create a duplicate task.
- Read the `warnings` on each created task. They explain anything that didn't go to plan, such as a pin that wasn't saved, and how to fix it.
- Share the `view_in_bugherd_url` of each created task, or a summary for a batch.

## Attachments

To attach a local file, such as a log:

1. Call `get_attachment_upload_url` to get a `put_url` and `public_url` for each file.
2. HTTP PUT the file bytes to `put_url`. Send only the headers in `headers`. Do not add `x-amz-acl`: it is already in the URL, and S3 rejects the upload if you send it again.
3. Call `update_task_attachments` with `action: "add"` and `attachments: [{ file_name, url: public_url }]`.

For a file that's already online, pass its HTTPS `url` directly in step 3. This adds a file to the task. It does not pin the task, and it does not become the screenshot in the sidebar. That screenshot comes from the `screenshot_upload` form on the `create_task` response, described in the reference.
