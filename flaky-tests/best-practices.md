---
description: A recommended starting config for Flaky Tests and how to roll it out safely.
---

# Best practices

## A good starting config

```yaml
flaky_tests:
  enabled: true
  quarantine:
    shadow_mode: true        # flip to false once you trust what it reports
  key_normalization:
    - '\[[^\]]*\]$'          # pytest parameters: test_parse[case-17] -> test_parse*
  collections:
    - key: payments
      owners: ['@acme/payments']
      match:
        paths: ['services/payments/**']
    - key: e2e
      owners: ['@acme/qa']
      match:
        classnames: ['e2e.*']
      quarantine:
        auto: false          # only tests a maintainer sets to Always
```

Everything else, including the monitors that decide when a test is flaky, starts from Aviator's defaults. See the [configuration reference](reference/configuration.md) for every field.

## Start in shadow mode

Shadow mode is the default. Aviator decides what it would quarantine and shows it on each test, but no build changes. Leave it on for a week or two of normal traffic, then check that the tests it would have quarantined really are flaky before you set `shadow_mode: false`.

## Give every test an owner

Split tests into [collections](collections.md) by suite or by the team that owns them, and set `owners`. Owners can then decide, test by test, whether a test quarantines automatically or never, without asking an admin. For suites where a missed failure is expensive, set `quarantine.auto: false` on the collection, so nothing is quarantined unless a maintainer sets a test to **Always**.

## Keep test names stable

A test is identified by its classname and name. If a name carries a value that changes on every run, such as a timestamp, a random seed or a generated id, every run creates a new test with no history. Add a `key_normalization` regex for it. Changing `key_normalization` later starts those tests over, without their history or quarantine settings, so get it right early.

## Wrap one test runner

`--quarantine` can only judge the tests that reported. Wrap a single test runner whose failing exit code means "tests failed" and nothing else:

* **Not a build tool.** `make`, Gradle and Maven exit the same way for a compile error as for a failed test, and a compile error writes no report. Compile in an earlier step.
* **Not a fail-fast run.** `pytest -x` or `jest --bail` skips the tests after the first failure.
* **Nothing else in the same command.** A lint step or a coverage threshold failing would look like a test failure.

Make the test reporter report a file that fails to load as a failure. jest-junit leaves those out unless `reportTestSuiteErrors` is on.

## Scope each upload to its own reports

Point `--junit` at the reports this command writes, not a broad glob such as `'**/*.xml'`. A broad glob can pick up another step's reports from the same workspace.

If the same tests run in several environments, such as a matrix over Python versions or operating systems, pass `--variant` on each leg so each keeps its own history. Two legs with the same `--check` and no variant look like retries of each other, and their test counts mix, so a short run goes unnoticed. On Jenkins, `--variant` defaults to the stage's name.

## Turn on flaky retry in the queue

AI detects flakiness through the merge queue's [flaky retry](../mergequeue/concepts/flaky-test-management.md): it reads a failed check on a draft and, when one test failed, marks that test flaky on the first failure, with no history needed, then reruns the check. The draft's build has to upload JUnit under the same `--check` name. List your test checks under `merge_rules.flaky_retry.retriable_checks`. Without it, Flaky Tests only learns from history, so a test has to flake more than once before anything notices.

## Run it everywhere

Upload from every build. The merge queue's drafts and the default branch are where most evidence comes from: a pass on retry on two different queue commits, or on the default branch, or a failure-rate monitor on the default branch, is what makes a test eligible for quarantine. Pull request builds are tracked but never count as evidence, since a failure there may be the pull request's own change.

## Fix what's quarantined

Quarantine keeps builds green; it doesn't fix the test. Review the **Flaky tests** page regularly, sort out the worst offenders, and keep an eye on **Broken** tests, which are never quarantined automatically.
