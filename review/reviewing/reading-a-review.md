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
| **Evidence** | With [Verify](../../verify/README.md), the screenshots captured while the change ran. Only shows once there are some. |
| **Decisions** | The calls made along the way: what was picked, what risk was accepted, what's still open, and whether a person or the agent made each call. See [Decisions](../decisions/README.md). |
| **Acceptance criteria** | What the change must do. With Verify, each one has a result: **Passed**, **Failed**, **Warning** or **Waived**. A criterion with no result yet reads **Not verified**. |
| **Scenarios** | With Verify, what was run against the change, step by step. Only shows once a run exists. |

If no run has checked the review, the criteria say why: verification is off for the workspace, it only runs when someone starts it, the review is a draft, or the pull request isn't ready for review yet. The review still works without a run. You can read, comment and approve as usual. See [When verification runs](../connect-a-repository.md#when-verification-runs).

The side panel has two tabs. **Info** holds the **Queue Timeline** once a pull request is queued with [MergeQueue](../../mergequeue/README.md), the preview if there is one, the **Pull requests** in the review with their status and checks, the **Participants** and who has approved, and, once a run exists, the **Activity** of the latest verification run. **Conversation** holds every comment thread on the review.

## Where to start

1. **Read the intent.** If you don't agree with what the change is for, stop there and say so.
2. **Read the open decisions.** These are questions the author hasn't settled, or calls someone reopened. They're where your judgment matters most.
3. **Check failed results.** If the review was verified, open the evidence for anything that failed or that you care about most. See [Understanding verification results](../../verify/how-to-guides/understanding-verification-results.md).
4. **Skim the settled decisions.** Pay more attention to risks the agent accepted on its own than to ones a person weighed in on.
5. **Read the code where you need to.** Click a pull request under **Pull requests** to open its diff, with the GitHub comments next to it. See [Comments sync with GitHub](comments-sync-with-github.md).

## When a review isn't verified

A review doesn't need a verification run. Verification can be off or manual for your workspace, or the workspace can be out of runs. See [Verification settings](../../verify/verification-settings.md).

Everything on the review page still works with no runs at all:

* The intent, decisions and acceptance criteria the author's agent sent. Criteria show as **Not verified**.
* Comments, including the ones that [sync with GitHub](comments-sync-with-github.md).
* **Finish review** to approve or pass to the author, and merging.

What you don't get is Aviator's result on each criterion and team rule, or evidence Aviator collected itself. On the pull request, the `aviator/verify` check is neutral, titled **Review ready, not verified**, and doesn't block merging.

A review has limits, like criteria nobody wrote and calls nobody recorded. See [Limits](../concepts/what-a-review-shows.md#limits).

## Next

* [Reviewing with your agent](reviewing-with-your-agent.md)
* [Commenting, approving and merging](commenting-approving-and-merging.md)
* [Work with decisions](../decisions/working-with-decisions.md)
