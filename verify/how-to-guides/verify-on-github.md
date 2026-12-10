---
description: Read results, rerun and waive from the Verify tab on the pull request.
---

# Review verification on the pull request

With the [Aviator Chrome extension](../../mergequeue/aviator-chrome-extension.md), a **Verify** tab appears in the pull request's tab row, next to Files changed. It's a trimmed-down, live view of the review page, so you can see why verification failed and unblock the PR without leaving GitHub.

<figure><img src="../../.gitbook/assets/verify-tab-pull-request.png" alt="The Verify tab selected on a GitHub pull request, showing a failed run header with rerun and open-in-Aviator buttons, four passing acceptance criteria, a failing invariant with its reason, and a waived invariant struck through with its category and reason"><figcaption><p>The Verify tab on a pull request with a failing run</p></figcaption></figure>

### Prerequisites

* The [Aviator Chrome extension](../../mergequeue/aviator-chrome-extension.md) installed and signed in to Aviator.
* The pull request has a verification run. The tab only appears once a run exists; PRs without one show nothing.
* An Aviator backend on version `2026.07.16-2` or newer. Aviator Cloud is always current. A self-hosted deployment older than that doesn't serve the data the tab reads, so the tab stays hidden.

### What it shows

The tab opens in place of GitHub's content and mirrors the review page:

* **The run outcome** — passed, passed with N accepted failures, failed, errored, in progress, deferred (waiting on invariant selection), cancelled, or nothing to verify.
* **The verified commit** and when and why the run happened (for example, "9 days ago on queue").
* **Every criterion and invariant** with its verdict icon and, for failing rows, the reason it failed. Invariants appear in their own section and link to their invariant page.
* **Waived rows** are struck through and show the waiver's category and reason.

The outcome tracks the `aviator/verify` check, so the tab never disagrees with it — a run that failed but has every failure waived reads as passed with accepted failures. Live updates arrive on their own; you don't need to refresh.

Use **Open in Aviator** for the full review page (evidence, scenarios, run history).

### Rerun verification

Select **Rerun verification** to start a new run against the PR's latest commit. It's unavailable while a run is in progress, and when the review has no open PR to verify against it explains why.

### Waive an invariant failure

Failing invariant rows offer **Waive…**. Invariants are account-wide rules you can't edit here, so failures clear by waiving them:

1. Pick a category — **False positive**, **Doesn't apply**, **Flaky**, **Accepted risk**, or **Fix in follow-up**.
2. Give a reason (required).
3. Confirm. The failure clears, the counter and header update, and the `aviator/verify` check is re-posted.

<figure><img src="../../.gitbook/assets/verify-tab-waive-dialog.png" alt="The waive dialog showing the invariant text, a category dropdown set to False positive, and a required reason field" width="496"><figcaption><p>Waiving an invariant failure with a category and a reason</p></figcaption></figure>

### Waive an acceptance criterion

Failing acceptance-criteria rows also offer **Waive…**. Use it when the code meets the criterion but Verify can't confirm it. If the code doesn't meet it, remove the criterion instead.

1. Give a reason (required).
2. Confirm. The failure clears, the counter and header update, and the `aviator/verify` check is re-posted.

The waiver lasts until the criterion's text changes, so it also covers later pushes and runs.

### Remove an acceptance criterion

Failing acceptance-criteria rows offer **Remove…**, which drops a criterion you don't want verified. The last remaining criterion and account invariants can't be removed; when the backend refuses, the tab tells you why.

### Related

* [Understanding verification results](understanding-verification-results.md): reading results and fixing failures.
* [GitHub integration](../../review/reference/github-integration.md) — the `aviator/verify` check and its states.
