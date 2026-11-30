---
description: When a flaky test's failure is quarantined, and how CI passes the build.
---

# Quarantine

A quarantined test still runs, and its failures are still recorded. But when it's the only thing that failed, CI passes the build.

This applies to every build that runs [`aviator-ci`](reference/aviator-ci-cli.md) with `--quarantine`: pull requests, the merge queue's drafts and the default branch.

## How a build passes

1. The test command fails. `aviator-ci` uploads the reports and the failed tests to Aviator.
2. Aviator answers with the failed tests that are quarantined.
3. If every failed test is quarantined, `aviator-ci` exits 0. Otherwise it exits with the test command's code.

When Aviator can't be reached, or anything is in doubt, the build keeps its real exit code. Quarantine fails safe: it can let a known flake through, but never a failure it can't account for.

## When a failure is quarantined

All of these must hold:

* **The test may be quarantined.** Its setting is **Always**, or it's **Auto**, the test is [flaky](how-tests-are-marked-flaky.md), and its collection quarantines automatically. Broken tests are never quarantined automatically.
* **The flakiness was observed where it counts.** A pass on retry on the default branch, passes on retry on at least two different merge queue commits, or an active `failure_rate` or `failure_count` monitor on the default branch. Pull request branches and AI verdicts don't count.
* **It failed the same way.** Each failure matches an earlier flaky failure of that test, by its error and stack. A new way of failing still fails the build.
* **The run is trustworthy.** Every report uploaded and parsed, and was written after the command started. Fewer tests failed than `mass_failure.min_failures`. And the run didn't report fewer tests than the last 10 runs of the same check and variant on the default branch or in the queue, when those all reported about the same number. Until a check and variant have those 10 runs, none of their failures are quarantined. On Jenkins each stage is its own variant by default, so each stage needs its own 10 runs.
* **The build acted on it.** The exit code is one of `--quarantine-exit-codes` (by default `1`).

**Always** skips the evidence and matching checks, but not the run checks. Only maintainers can set it.

## Shadow mode

`shadow_mode` is on by default. Aviator decides what it would quarantine and records it on each test, but CI keeps every build's result, and `aviator-ci --quarantine` prints what would have passed. Turn it off once you trust the answers:

```yaml
flaky_tests:
  enabled: true
  quarantine:
    shadow_mode: false
```

## Choosing per test

On a test's page, choose its quarantine setting:

| Setting | Quarantined when |
| --- | --- |
| **Auto** (default) | it's flaky, its evidence qualifies and each failure matches |
| **Never** | never |
| **Always** | it fails in a trustworthy run, whatever its status |

Collection owners can choose **Auto** or **Never** for their tests. Maintainers can choose any. One setting covers every variant of the test.

To keep a whole suite from being quarantined unless someone chooses it, set `quarantine.auto: false` on its [collection](collections.md), or on `flaky_tests.quarantine` for the whole repository.

## What CI must look like

Quarantine can only judge the tests that reported. Wrap one test runner, not a build tool or a fail-fast run, and scope `--junit` to its own reports. See [Best practices](best-practices.md#wrap-one-test-runner).
