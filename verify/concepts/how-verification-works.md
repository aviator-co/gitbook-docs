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
| **Invariants** | Your team's [catalog](invariants.md). For each commit it verifies, Verify picks the ones that apply to the change. | Every matching change. |

Put a check in an invariant when it recurs: if you'd write the same criterion on the next ten changes, it's a team rule. Keep checks that only make sense for this change as acceptance criteria. Invariant criteria can't be edited on a review. If one is wrong, fix the invariant.

See [Writing effective acceptance criteria](../how-to-guides/writing-effective-acceptance-criteria.md).

## 2. Scenarios and evidence

### The criterion pipeline

Verify picks a method for each criterion. On the review, each criterion row shows it as an icon, Runtime or Code scan. Click the icon to see why Verify picked that method.

<figure><img src="../../.gitbook/assets/verify-pipeline.svg" alt="Each criterion is classified and routed to a verifier path"><figcaption><p>Each criterion goes through one method</p></figcaption></figure>

| Method | Used for | Evidence |
| --- | --- | --- |
| **Code scan** | Claims about the code itself: which files change, function signatures, dependencies. | The code that shows the claim holds, or doesn't. |
| **Runtime** | Claims about behavior: API responses, error handling, side effects, what the UI does. | Screenshots, console logs, API calls and responses, and the full trace of what the agent did. |

For runtime criteria, Verify writes **scenarios**: concrete steps that would show whether the criterion holds. Then it opens the change in a [preview](previews.md), and an agent runs each scenario against the running app and captures evidence as it goes. Your [Verify skill](../how-to-guides/writing-a-skill-md.md) tells it how to sign in and find its way around. When a result cites scenario evidence, expand the criterion and click **How this was verified** to see the scenario's steps.

If there's no preview, or the preview doesn't come up, runtime criteria fall back to code scan. The expanded criterion says so, with the reason.

You can also run the scenarios yourself and [submit the evidence](../how-to-guides/submitting-evidence-from-your-own-run.md) instead.

## 3. Results

Once the evidence is in, Verify judges the criteria from it. Each criterion shows one of these:

| Result | Meaning | Blocks the run? |
| --- | --- | --- |
| **Passed** | The evidence shows the criterion holds. | No |
| **Warning** | Something looks off, but not enough to fail it. | No |
| **Failed** | The evidence shows it doesn't hold, or Verify couldn't evaluate it. | Yes, until it's fixed, waived or removed |
| **Waived** | Someone cleared a failure for this pull request, with a reason. | No |
| **Not verified** | No result yet, for example while a run is still going or before the first run. | |

A criterion Verify couldn't evaluate shows as **Failed** and blocks like a real failure, since your next step is the same: rerun, waive or remove it. Its reason says it couldn't be evaluated.

A run passes when every criterion and applied invariant has passed, warned or been waived. Failures don't merge into one: three failing criteria show as three results. The `aviator/verify` check on the pull request follows the run. See [GitHub integration](../../review/reference/github-integration.md#the-pr-check).

A result is a judgment from evidence, so it can be wrong. Read the evidence for the criteria you care about most. See [Understanding verification results](../how-to-guides/understanding-verification-results.md) for reading results and fixing failures.

Once a review has a run, you can follow it in the review's **Activity** panel: analyzing the code, generating scenarios, preparing the environment, running each scenario, collecting evidence, and deciding.

## When a run is triggered

Verify runs against an open pull request. Aside from runs you start yourself, it runs on its own at a few moments in the pull request's life, not on every push. This is the **Automatic** mode, the default. An admin can switch the workspace to **Manual only** or **Off** in [Verification settings](../verification-settings.md).

| Moment | Runs when | Run label |
| --- | --- | --- |
| **PR ready** | A PR with acceptance criteria first becomes ready for review (leaves draft), or a ready PR gets its first criteria. | `on PR ready` |
| **Approval** | The PR receives code-owner approval. | `on approval` |
| **Queued** | The PR is added to the merge queue. | `on queue` |
| **PR linked** | An externally opened PR is linked to a review. | `on PR link` |
| **Evidence submitted** | Every file of an [evidence submission](../how-to-guides/submitting-evidence-from-your-own-run.md) for the PR's head commit has uploaded. | `from submitted evidence` |
| **Preview registered** | Your CI [registers a preview](../how-to-guides/registering-an-external-preview.md) for a commit that was already judged without one. The new run uses the preview. | `on preview registration` |
| **Push during a run** | A push lands while a run is going on the old head. That run stops and a new one starts on the new head. | `via push` |

A push doesn't start a run when none is going. The result you have stands until one of the moments above. Editing criteria doesn't start a run either.

**Reviews with submitted evidence wait for it.** Once you've submitted scenarios for a review, automatic triggers skip a commit until a complete evidence submission for that commit is uploaded. That way the run judges your evidence instead of falling back to code scan.

Verify doesn't verify the same change twice:

* **PR ready** fires once per PR. Flipping it back to draft and ready again, or amending the commit, won't re-run it.
* **Approval**, **queued** and **PR linked** each run once per commit and set of criteria. Duplicate webhooks, repeated approvals or re-queues on the same commit do nothing.

A failed run doesn't count, so starting again after a pipeline problem works. If the invariants for a commit haven't been picked yet, the run is **deferred** and starts on its own once they are.

**Stacks.** One review can hold a stack of pull requests. A run verifies the top PR's head and reports on every PR in the stack. An event on a lower PR waits for the top PR, unless the lower PR is being queued or the top PR already has code-owner approval or is queued. A review that's still a draft runs nothing until it's marked ready.

### Verification mode

An admin picks when verification runs, for every repository in the workspace, under **When verification runs** in [Verification settings](../verification-settings.md):

| Mode | What runs |
| --- | --- |
| **Automatic** (default) | The moments above, plus runs anyone starts. |
| **Manual only** | Only runs someone starts from the review or with `aviator verify`, and runs from [submitted evidence](../how-to-guides/submitting-evidence-from-your-own-run.md). |
| **Off** | Nothing. Reviews, comments, decisions and approvals keep working. |

When the mode skips a run, or the workspace is out of Verify runs, the review still works and says why nothing was verified. The `aviator/verify` check reports **Review ready, not verified** as neutral, which passes a required check. Running out of runs doesn't change the mode: runs resume when more are available.

### Starting a run yourself

Use **Rerun verification** on the review, or [`aviator verify r/<n>`](../../review/reference/cli.md#aviator-verify). The CLI gives you back the existing run when an equivalent one already exists for the current commit and criteria, unless you pass `--force`.

A run you start can still be refused:

| Case | What you see | What to do |
| --- | --- | --- |
| A run is already going | "A verification run is already in progress for this session. Wait for it to finish before starting another." | Wait for it to finish. |
| The run is waiting for invariants to be picked | "Baselines are still being generated for this review. Verify will start automatically when ready." | Nothing. It starts on its own. |
| Verification is **Off** | "Verification is turned off for this workspace. The review still works, and an admin can turn verification back on in Verification settings." | Ask an admin to change the mode in [Verification settings](../verification-settings.md). |
| The account is out of Verify runs | "You've used 100% of the included verification runs, so this isn't verified. The review itself works as usual", followed by the next step for your plan. | See [Getting more runs](../pricing-and-limits.md#getting-more-runs). |
| The review is waiting for evidence for the PR's current commit | "This review is waiting for evidence to be submitted for the pull request's current commit." | Upload the evidence, or run without it with `aviator verify r/<n> --force`. |
| The review has no open pull request | "No open PR for this review yet. Open a pull request to run verification." | Open the pull request. |

## What makes runs slow

Most runs finish in a few minutes. Runtime criteria and preview start-up take most of the time. If runs are slow, look at how many criteria need runtime checks and how long your preview takes to boot. See [Managing previews](../how-to-guides/managing-previews.md).

## See also

* [Invariants](invariants.md)
* [Previews](previews.md)
* [What a review shows](../../review/concepts/what-a-review-shows.md)
