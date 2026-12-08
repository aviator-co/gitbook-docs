---
description: How a run goes from acceptance criteria to scenarios, evidence and results, and when it runs.
---

# How verification works

This page follows one verification run from start to finish: which criteria it checks, how it gathers evidence, how it reaches a result, and when it runs.

<figure><img src="../../.gitbook/assets/verify-how-it-works.svg" alt="Four-stage workflow: build, submit intent, verify, review"><figcaption><p>Where Verify sits between the author's agent and the reviewer</p></figcaption></figure>

## 1. Criteria

A run checks two kinds of acceptance criteria, listed separately on the review:

| | Where it comes from | Applies to |
| --- | --- | --- |
| **Acceptance criteria** | The author's agent writes them with `/verify-submit`, or someone adds them with [`aviator edit`](../../review/reference/cli.md#aviator-edit). | This change only. |
| **Invariants** | Your team's [catalog](invariants.md). When a review is created, Verify picks the ones that apply to this change. | Every matching change. |

Put a check in an invariant when it recurs: if you'd write the same criterion on the next ten changes, it's a team rule. Keep checks that only make sense for this change as acceptance criteria. Invariant criteria can't be edited on a review. If one is wrong, fix the invariant.

See [Writing effective acceptance criteria](../how-to-guides/writing-effective-acceptance-criteria.md).

## 2. Scenarios and evidence

Verify picks a method for each criterion. The review shows it on each one, under **How this was verified**.

<figure><img src="../../.gitbook/assets/verify-pipeline.svg" alt="Each criterion is classified and routed to a verifier path"><figcaption><p>Each criterion goes through one method</p></figcaption></figure>

| Method | Used for | Evidence |
| --- | --- | --- |
| **Code scan** | Claims about the code itself: which files change, function signatures, dependencies. | The code that shows the claim holds, or doesn't. |
| **Runtime** | Claims about behavior: API responses, error handling, side effects, what the UI does. | Screenshots, console logs, API calls and responses, and the full trace of what the agent did. |

For runtime criteria, Verify writes **scenarios**: concrete steps that would show whether the criterion holds. Then it opens the change in a [preview](previews.md), and an agent runs each scenario against the running app and captures evidence as it goes. Your [Verify skill](../how-to-guides/writing-a-skill-md.md) tells it how to sign in and find its way around.

If there's no preview, or the preview doesn't come up, runtime criteria fall back to code scan. The review says so on each criterion.

You can also run the scenarios yourself and [submit the evidence](../how-to-guides/submitting-evidence-from-your-own-run.md) instead.

## 3. Results

Once the evidence is in, Verify judges each criterion from it:

| Result | Meaning |
| --- | --- |
| **Passed** | The evidence shows the criterion holds. |
| **Failed** | The evidence shows it doesn't. |
| **Warning** | Something's off, but not enough to fail it. |
| **Waived** | Someone cleared a failure for this pull request, with a reason. |

A run passes only when every criterion and every applied invariant passes or is waived. Failures don't merge into one: three failing criteria show as three results. The `aviator/verify` check on the pull request follows the run. See [GitHub integration](../../review/reference/github-integration.md#the-pr-check).

A result is a judgment from evidence, so it can be wrong. Read the evidence for the criteria you care about most. See [Understanding verification results](../how-to-guides/understanding-verification-results.md) for reading results and fixing failures.

You can follow a run as it goes in the review's **Activity** panel: analyzing the code, generating scenarios, preparing the environment, running each scenario, collecting evidence, and deciding.

## When a run is triggered

Verify runs against an open pull request. Aside from runs you start yourself, it runs on its own at a few moments in the pull request's life, not on every push:

| Moment | Runs when | Run label |
| --- | --- | --- |
| **PR ready** | A PR with acceptance criteria first becomes ready for review (leaves draft). | `on PR ready` |
| **Approval** | The PR receives code-owner approval. | `on approval` |
| **Queued** | The PR is added to the merge queue. | `on queue` |
| **PR linked** | An externally opened PR is linked to a review. | `on PR link` |

A plain push doesn't start a run. The result you have stands until one of the moments above. Editing criteria doesn't start a run either.

To start one yourself, use **Rerun verification** on the review, or [`aviator verify r/<n>`](../../review/reference/cli.md#aviator-verify). A run started from the review always runs. The CLI gives you back the existing run when an equivalent one already exists for the current commit and criteria, unless you pass `--force`.

Verify doesn't verify the same change twice:

* **PR ready** fires once per PR. Flipping it back to draft and ready again, or amending the commit, won't re-run it.
* **Approval**, **queued** and **PR linked** each run once per commit and set of criteria. Duplicate webhooks, repeated approvals or re-queues on the same commit do nothing.

A failed run doesn't count, so starting again after a pipeline problem works. If the invariants for a commit haven't been picked yet, the run is **deferred** and starts on its own once they are.

## What makes runs slow

Most runs finish in a few minutes. Runtime criteria and preview start-up take most of the time. If runs are slow, look at how many criteria need runtime checks and how long your preview takes to boot. See [Managing previews](../how-to-guides/managing-previews.md).

## See also

* [Invariants](invariants.md)
* [Previews](previews.md)
* [What a review shows](../../review/concepts/what-a-review-shows.md)
