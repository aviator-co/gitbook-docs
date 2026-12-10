---
description: Give every change a review page your reviewer reads instead of the diff.
icon: file-magnifying-glass
---

# Review

Aviator Review gives every change a review page your reviewer reads instead of the diff. This page covers what's on it and how to get your first one.

## Why not the diff

A diff shows what changed. It doesn't say what the change was for, why it was built this way, or whether it works. With a coding agent, that reasoning lives in a session nobody else sees, and the author may not have read every line either.

A review puts that reasoning on one page. Your coding agent writes it while the context is still fresh, and your reviewer starts there.

## What a review shows

* **[Intent](concepts/intent.md).** What the change is for, in a few sentences.
* **[Decisions](decisions/README.md).** The calls made along the way, why, and whether a person or the agent made each one.
* **[Acceptance criteria](../verify/how-to-guides/writing-effective-acceptance-criteria.md).** What the change must do, written so it can be checked.
* **Verify results.** With [Verify](../verify/README.md), whether the running code does what the criteria say, with evidence.
* **The pull requests.** Their status, checks and reviewers, and the diff with its GitHub comments, which [sync both ways](reviewing/comments-sync-with-github.md).

The diff is still there when you need it. It just isn't where review starts.

## How it works

1. You build the change with Claude Code, Codex or Cursor.
2. Your agent writes the intent, criteria and decisions, shows them to you, and opens the review.
3. You share the review with your reviewer.
4. Your reviewer reads it, comments on any part or on the code, and approves on GitHub from the review page. Comments on the code sync with GitHub.

Review is free.

## Get started

* [Your first review](your-first-review.md): sign up, connect GitHub, set up your agent and open a review. About 10 minutes.
* [Setting up your team](setting-up-your-team.md): turn on the agent hooks for everyone working in a repository.
* [Troubleshooting](troubleshooting.md): the messages you might see, and what to do.

## Learn more

* [Reading a review](reviewing/reading-a-review.md)
* [What a review shows](concepts/what-a-review-shows.md)
* [Decisions](decisions/README.md)
* [Aviator CLI](reference/cli.md)
