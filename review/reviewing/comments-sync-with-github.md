---
description: Read and answer the pull request's GitHub comments from Aviator, and post back to GitHub as yourself.
---

# Comments sync with GitHub

You can read every comment on a pull request in Aviator and answer it without opening GitHub. What you write goes to GitHub under your own account, so people who stay on GitHub see it as usual.

## Where synced comments show up

Click a pull request under **Pull requests** in the review's side panel. That opens the review's code view: the pull request's diff with its comments next to it.

* **Inline threads** sit on the lines they're about. A thread marked **Outdated**, whose code has moved on, is listed above its file instead.
* The **Comments** panel lists everything said on the pull request: review summaries with their state (approved, changes requested, commented), inline threads, and the conversation. Filter it by who wrote each comment (**People**, **Agents**, **Bots**, **Aviator**) and sort it **Oldest first**, **Newest first** or **File order**.

The first time you open a pull request, the panel shows **Syncing reviews and comments** until the copy from GitHub lands. If it takes longer than usual, click **Check again**.

## What syncs in each direction

| | From GitHub to Aviator | From Aviator to GitHub |
| --- | --- | --- |
| Review summaries | Yes | Approve with **Finish review**. See [Commenting, approving and merging](commenting-approving-and-merging.md#finish-your-review). |
| Comments on a line of the diff | Yes | Yes. Click a line and comment. |
| Replies to a thread | Yes | Yes |
| Resolving and reopening a thread | Yes | Yes |
| Conversation comments on the pull request | Yes | Yes |
| Edits and deletions | Yes | No. Edit or delete on GitHub. |

Changes on GitHub reach Aviator within moments, through GitHub's webhooks. Everything you post from Aviator is made on GitHub as you, and shows up there right away.

## What stays in Aviator

Comments on the review page itself, on the intent, a decision, a criterion or a piece of evidence, stay in Aviator. They're about the review, not a line of code, so they don't post to the pull request. [Decisions](../decisions/README.md) don't sync either.

## Limits

* **You need your GitHub account linked** to post, since Aviator posts as you. See [Setting up your machine](../setting-up-your-machine.md#1-sign-in-and-link-github).
* **A pending review on GitHub blocks line comments and replies from Aviator,** since GitHub would only add them to your draft. Submit or discard the pending review on GitHub first. Conversation comments still post.
* **Each line comment posts on its own,** as a one-comment review. There's no draft review to batch them in Aviator.
* **Conversation comments can't be resolved.** GitHub only resolves threads on the diff.
* **A comment on a removed line is refused if the base branch changed** since the diff you're looking at, since it could land on the wrong line. Check the line in the updated diff and comment again.

For the exact messages you might see, see [Troubleshooting](../troubleshooting.md).
