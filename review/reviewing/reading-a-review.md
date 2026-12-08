---
description: What's on a review page, and the order that gets you to a verdict fastest.
---

# Reading a review

This page is for the reviewer. It covers what's on a review page and the order that gets you to a verdict fastest.

A review lives at `app.aviator.co/r/<number>`. You get there from the link the author sends, the link at the top of the pull request's description, or your [Inbox](../../inbox/README.md).

## What's on the page

The main column reads top to bottom:

| Section | What it tells you |
| --- | --- |
| **Intent** | What the change is for, and the constraints the diff doesn't show. See [Intent](../concepts/intent.md). |
| **Overview** | Notes or diagrams the author's agent added to explain the change. Not every review has one. |
| **Decisions** | The calls made along the way: what was picked, what risk was accepted, what's still open, and whether a person or the agent made each call. See [Decisions](../decisions/README.md). |
| **Acceptance criteria** | What the change must do. With [Verify](../../verify/README.md), each one has a result: **Passed**, **Failed**, **Warning** or **Waived**. |
| **Scenarios** and **Evidence** | With Verify, what was run against the change and what it captured: screenshots, logs, API calls. |

The side panel has the **Pull requests** in the review with their status and checks, the **Participants** and who has approved, the **Activity** of the latest verification run, and the **Conversation**, which holds every comment thread on the review.

## Where to start

1. **Read the intent.** If you don't agree with what the change is for, stop there and say so.
2. **Read the open decisions.** These are questions the author hasn't settled, or calls someone reopened. They're where your judgment matters most.
3. **Check failed results.** With Verify, open the evidence for anything that failed or that you care about most. See [Understanding verification results](../../verify/how-to-guides/understanding-verification-results.md).
4. **Skim the settled decisions.** Pay more attention to risks the agent accepted on its own than to ones a person weighed in on.
5. **Read the code where you need to.** Click a pull request under **Pull requests** to open its diff, with the GitHub comments next to it. See [Comments sync with GitHub](comments-sync-with-github.md).

A review has limits, like criteria nobody wrote and calls nobody recorded. See [Limits](../concepts/what-a-review-shows.md#limits).

## Next

* [Commenting, approving and merging](commenting-approving-and-merging.md)
* [Work with decisions](../decisions/working-with-decisions.md)
