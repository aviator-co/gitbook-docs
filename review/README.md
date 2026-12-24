---
description: Review pages written for humans instead of code.
icon: file-magnifying-glass
---

# Review

Traditional review pages are built around the code. Aviator reviews are built around the intentions, decisions, and proof behind every change. Each review is supported by verifiable results.

## Why not the diff

A diff shows what changed. It doesn't say what the change was for, why it was built this way, or whether it works. It's more important for human reviewers to understand and agree with what is being changed and why. With a coding agent, that reasoning is recorded in more detail than a human can be expected to write down. A review puts that reasoning on one page.

## What a review shows

* **[Intent](concepts/intent.md).** What the change is for.
* **[Decisions](decisions/README.md).** The calls made along the way, why, and whether a person or the agent made each one.
* **[Acceptance criteria](../verify/how-to-guides/writing-effective-acceptance-criteria.md).** Testable claims about the changes.
* **[Verify results](../verify/README.md).** Whether the running code does what the criteria say, with evidence.
* **The pull requests.** Their status, checks, reviewers, and code comments.

The diff is still there when you need it. It just isn't where review starts.

## How it works

1. You build the change with Claude Code, Codex or Cursor.
2. Your agent summarizes the intent, criteria, and decisions.
3. You share the review.
4. Your reviewer reads it, comments on any part or on the code, and approves on GitHub from the review page. Comments on the code sync with GitHub.
5. With Verify, Aviator checks the running code against the criteria.

Review is free.

## Get started

* [Your first review](your-first-review.md): sign up, connect GitHub, set up your agent and open a review.
* [Connect a repository](connect-a-repository.md): connect a repository and enable the agent hooks.
* [Troubleshooting](troubleshooting.md): the messages you might see, and what to do.

## Learn more

* [Reading a review](reviewing/reading-a-review.md)
* [What a review shows](concepts/what-a-review-shows.md)
* [Decisions](decisions/README.md)
* [Aviator CLI](reference/cli.md)
