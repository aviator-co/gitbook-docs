# Reading a review

This page is for the reviewer. It covers what's on a review page and the order that gets you to a verdict fastest.

A review lives at `app.aviator.co/r/<number>`. You get there from the link the author sends, the link at the top of the pull request's description, or your [Inbox](../../inbox/README.md).

## What's on the page

The main column reads top to bottom:

| Section | What it tells you |
| --- | --- |
| **Intent** | What the change is for, and the constraints the diff doesn't show. |
| **Overview** | Notes or diagrams the author's agent added to explain the change. Not every review has one. |
| **Decisions** | The calls made along the way: what was picked, what risk was accepted, what's still open, and whether a person or the agent made each call. |
| **Acceptance criteria** | What the change must do. With [Verify](../../verify/README.md), each one has a result: **Passed**, **Failed**, **Warning** or **Waived**. |
| **Scenarios** and **Evidence** | With Verify, what was run against the change and what it captured: screenshots, logs, API calls. |

The side panel has the **Pull requests** in the review with their status and checks, the **Participants** and who has approved, the **Activity** of the latest verification run, and the **Conversation**, which holds every comment thread on the review.

## Where to start

1. **Read the intent.** If you don't agree with what the change is for, stop there and say so.
2. **Read the open decisions.** These are questions the author hasn't settled, or calls someone reopened. They're where your judgment matters most.
3. **Check failed results.** With Verify, open the evidence for anything that failed or that you care about most. See [Understanding verification results](../../verify/how-to-guides/understanding-verification-results.md).
4. **Skim the settled decisions.** Pay more attention to risks the agent accepted on its own than to ones a person weighed in on.
5. **Read the code where you need to.** Each pull request links to its diff on GitHub.

## What a review doesn't tell you

* **A criterion nobody wrote isn't checked.** Ask whether the criteria cover the right things.
* **A call nobody recorded doesn't appear.** No decisions doesn't mean no calls were made.
* **A result is a judgment from evidence, and it can be wrong.** A criterion judged by code scan hasn't been run, even when it passes.

## Next

* [Commenting, approving and merging](commenting-approving-and-merging.md)
* [Work with decisions](../decisions/working-with-decisions.md)
