---
description: Ask questions on a review, approve on GitHub or pass it back, and merge.
---

# Commenting, approving and merging

This page covers what you can do from a review page once you've read it: ask questions, approve or hand it back, and merge.

## Comment on any part of the review

Use the comment button next to the intent, the overview, a decision, a criterion, a scenario or a piece of evidence to start a thread on it. Every thread shows up in the **Conversation** tab in the side panel. Pick a thread there to jump to what it's about, or use **Show N resolved** to see threads that are done.

Comments support Markdown. Resolve a thread when it's answered, and reopen it if it comes back.

These comments are about the review, so they stay in Aviator. To comment on the code, open a pull request's diff from the review. Those comments sync with the pull request on GitHub. See [Comments sync with GitHub](comments-sync-with-github.md).

A comment on a decision is part of that decision's thread. Replying on a settled decision's thread reopens it. A new comment on a settled decision offers **Comment and reopen** or **Comment**, which leaves it settled. See [Work with decisions](../decisions/working-with-decisions.md).

## Finish your review

When you're done, open **Finish review** at the top of the page:

* **Approve** approves the review's pull requests on GitHub, as you. If the review holds several pull requests, it reads **Approve N PRs** and approves all of them. If GitHub refuses any of them, the page tells you which and why.
* **Pass to author** hands the pull requests back to the author in Aviator, so they show up in the author's [Inbox](../../inbox/README.md) as waiting on them.

Approving needs your GitHub account linked to Aviator. If it isn't, the page asks you to reconnect it. **Finish review** only shows for pull requests you can review, so you won't see it on your own.

## Merge

The header has a merge button next to **Finish review** while the review's pull requests are open.

If the repository uses [MergeQueue](../../mergequeue/README.md):

* **Queue PR** adds the pull request to the queue, which merges it once CI passes on the latest base branch. When the review holds a stack, it reads **Queue N PRs** and queues the top pull request with every one below it, including any that aren't in this review. Aviator asks you to confirm when it would queue pull requests from outside the review.
* The button is disabled, with the reason, while a pull request is a draft or still needs approval. Mark drafts ready for review on GitHub first.
* Once queued, it reads **Waiting to queue** or **In queue** with its place in the queue. Open it to **Remove from the queue**. **Queue Timeline** in the **Info** tab shows its progress.
* **Requeue PR** appears when the queue blocked it.

If MergeQueue doesn't manage the repository, the button reads **Merge**, or **Merge N PRs** for a stack, and merges on GitHub as you. A stack merges from its top pull request.

## See also

* [Reading a review](reading-a-review.md)
* [Sharing a review](sharing-a-review.md)
* [Understanding verification results](../../verify/how-to-guides/understanding-verification-results.md), for waiving a failed result
