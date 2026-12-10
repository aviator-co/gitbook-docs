# Verifying a stack of PRs

When a change is split into stacked PRs, one review can cover the whole stack. The review holds up to 10 PRs and one intent and set of acceptance criteria for all of them. Each run checks the top PR's head, which contains every PR below it, and the result shows up on every PR in the stack.

A stack can also be split across several reviews, each holding a run of consecutive PRs. Group PRs that only make sense together, and give a PR that stands on its own its own review.

**Prerequisites:**

* The [Aviator CLI](../../review/reference/cli.md), logged in.
* PRs you opened, stacked on each other in one chain, for example with the [`av` CLI](../../aviator-cli/README.md).

### How a stacked review works

* **One run for the stack.** A run checks the top PR's head against every criterion and the invariants that apply. It starts from the branch the bottom PR targets.
* **The check on every PR.** The `aviator/verify` check of the run is copied onto each lower PR whose head the run's commit contains, with a note that it ran as part of the review.
* **Results on every PR.** The top PR gets the full results comment. Each open lower PR gets a short comment with the verdict and the commit checked, pointing to the top PR for the full results.
* **The review page** lists the PRs top first and tags the one Verify runs on as **Top**. A run card lists every PR the run checked.

### Create a stacked review

1. Open a draft review with the intent and criteria for the whole stack. A draft holds PRs and criteria but never runs.

   ```bash
   aviator verify --draft \
     --repo myorg/myrepo \
     --intent "Add per-client rate limiting to the public API" \
     --criteria-file criteria.txt
   ```

2. Add the stack's PRs, in any order. `--pr` is repeatable. Every add replaces the review's full criteria list, so pass the criteria for all the PRs, and the version `aviator show` printed.

   ```bash
   aviator verify add r/123 --pr 101 --pr 102 --pr 103 \
     --criteria-file criteria.txt --expected-version 1
   ```

   A review link (`<your Aviator URL>/r/123`) in a PR's body also adds that PR to the draft.

3. Mark the review ready:

   ```bash
   aviator verify ready r/123
   ```

While the review is a draft, each PR's check reads **Draft: not verified yet**. Once it's ready, the checks read **Ready: not verified yet** until the first run.

The PRs must form one chain, each containing the head of the PR below it. If a PR isn't restacked on its parent, the add or ready is refused with the PR to fix. Run `av sync` and retry.

### When a stacked review runs

A stacked review runs on its top PR. PR events start runs only when verification is set to **Automatic**; see [Verification settings](../verification-settings.md). These start a run on the top PR's head:

* The top PR is marked ready for review, approved, queued, or linked to the review.
* Any PR in the stack is queued.
* A lower PR is marked ready, approved, or linked after the top PR is approved by a code owner or queued.
* `aviator verify r/123`, or **Run** on the review page.

Until one of these happens, the lower PRs' checks read **Waiting for Verify on #&lt;top PR&gt;**. A PR whose head a run already checked keeps that run's check. While the top PR is a GitHub draft, the check says so; run the review with `aviator verify r/123`.

One run happens at a time. A trigger that arrives while a run is going doesn't start a second one.

### Change the PRs in a review

**Add a PR** to a draft or a ready review with `aviator verify add`, again passing the criteria for every PR. Adding to a ready review cancels a running verification and holds every PR's check pending until you run the review again with `aviator verify r/123`.

**Remove a PR** with `aviator verify remove`, passing the criteria for the PRs that stay. The review keeps its decisions and the remaining PRs, which must still form one chain. A running verification is cancelled, and the remaining PRs' checks read **Stack changed: not verified** until the next run.

```bash
aviator verify remove r/123 --pr 103 --criteria-file criteria.txt --expected-version 2
```

**Split a review** by removing PRs and opening a new review for them. `--from` links the new review to the one the PRs left. The new review is ready and starts no run until you run it.

```bash
aviator verify add --new --repo myorg/myrepo --pr 103 \
  --intent "Show rate limit headers in API responses" \
  --criteria-file criteria-103.txt --from r/123
```

**Move a ready review back to draft** with `aviator verify draft r/123`, for example to regroup its PRs. A running verification finishes, and the checks stay as they are. Mark it ready again with `aviator verify ready r/123`.

### When the stack changes on GitHub

A push, a closed or reopened PR, or a changed base on any PR in the review makes Aviator check the stack again. If the stack is broken, for example a PR is no longer restacked on its parent, Aviator cancels the review's running verification, holds each open PR's check pending, and puts a note naming the PR to fix in each PR's Verify comment.

A closed PR stays in the review and blocks it until you reopen it or remove it with `aviator verify remove`.

### Merging with MergeQueue

MergeQueue keeps a PR from a stacked review pending, and says why, until the rest of its stack is queued or, for a draft review, the review is marked ready.

### Slack notifications

A run that checked several PRs names the review and each PR it checked in the [Slack notification](../reference/slack-notifications.md), as in "Verify failed on r/123 (#101, #102, #103)". The review's notifications stay in one thread, even after its top PR changes.

### See also

* [Aviator CLI](../../review/reference/cli.md#stacked-reviews)
* [GitHub integration](../../review/reference/github-integration.md)
* [Understanding verification results](understanding-verification-results.md)
