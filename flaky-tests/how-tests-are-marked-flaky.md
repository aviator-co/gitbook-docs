---
description: The evidence that marks a test flaky or broken, and the monitors that weigh it.
---

# How tests are marked flaky

Every test has a status: **Healthy**, **Flaky** or **Broken**. Monitors decide it. Each monitor watches one kind of evidence, turns on when it sees enough, and resolves when the evidence goes away.

<figure><img src="../.gitbook/assets/flaky-test-lifecycle.svg" alt="Healthy to flaky to quarantined to a passing build; consecutive failures make a test broken"><figcaption><p>A test's lifecycle</p></figcaption></figure>

## The evidence

1. **AI, on the first failure.** When a check fails on a merge queue draft, [flaky retry](../mergequeue/concepts/flaky-test-management.md) has AI read the failure and judge whether a rerun of the same code would pass. It needs no history, so a test is marked flaky the first time it flakes. The verdict covers the whole check, so it marks a test only when that test was the one that failed, and the draft's build must upload JUnit under the same `--check` name. Since the verdict is a judgment rather than an observation, it never makes a test eligible for quarantine on its own; the reruns it triggers count toward that when they pass.
2. **Pass on retry.** The test failed and then passed on the same commit, with the same code. Nothing changed between the two runs, so this is the evidence quarantine relies on. It counts when the test reruns within one report, or when another run of the same check started after the failure finished.
3. **Failure rate.** On the default branch, the test fails more often than a threshold over the last few days.
4. **Consecutive failures.** The test failed in every recent default-branch run of a check. That marks it **broken**, not flaky.

Where a run came from matters. Runs on the default branch and on the merge queue's drafts count. Runs on pull request branches are tracked but never count, because a failure there may be the pull request's own change. A run is counted as the default branch only once a push to the default branch confirms its commit.

Two jobs running at the same time aren't retries of each other. If the same tests run in several environments, give each its own `--variant` so their histories stay apart.

Runs where a large share of tests fail together, by default at least 50 tests and 30% of the run, are left out entirely. That's an outage, not a flaky test.

## Monitors

Without a `monitors` list, every test uses these defaults:

| Key | Type | Marks a test | When |
| --- | --- | --- | --- |
| `agent` | `agent_verdict` | Flaky | AI judged a queue failure flaky, on the first failure |
| `retry` | `pass_on_retry` | Flaky | it failed and passed on the same commit |
| `rate` | `failure_rate` | Flaky | it fails in 10% or more of at least 20 default-branch runs over 7 days; resolves below 2% |
| `broken` | `consecutive_failures` | Broken | it failed in the last 3 default-branch runs of a check |

`agent_verdict`, `pass_on_retry` and `consecutive_failures` resolve after `recovery_days` (14 by default) with no new evidence, or for `consecutive_failures`, on a pass. `failure_rate` and `failure_count` resolve by their own thresholds, which are kept apart so a test doesn't flip back and forth.

A `monitors` list **replaces** the defaults, so include every monitor you want:

```yaml
flaky_tests:
  monitors:
    - key: retry
      type: pass_on_retry
    - key: rate
      type: failure_rate
      activate_pct: 5
      resolve_pct: 1
    - key: trial
      type: failure_count
      failures: 3
      window_days: 7
      effect: label        # record it, don't change the status
    - key: broken
      type: consecutive_failures
      failures: 3
      effect: broken
```

`effect: label` records when a monitor would have fired without changing the test's status, to try a rule out first. Renaming a monitor's `key` starts it over. A [collection](collections.md) can set its own list.

## Seeing why

Open a test on the **Flaky tests** page for every status change, which monitor caused it, and the runs behind it. On the merge queue's **Flaky patterns** tab, failures are grouped by signature, and a signature labelled **not flaky** there is never quarantined automatically. A test set to **Always** is still quarantined.
