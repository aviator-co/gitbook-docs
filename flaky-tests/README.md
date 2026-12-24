---
icon: vial
description: >-
  Track every test across your CI builds, find the flaky ones, and quarantine
  them so a known flaky failure stops failing builds.
---

# Flaky Tests \[Beta]

Flaky Tests keeps a history of every test from the JUnit reports your CI uploads, and marks a test **flaky** or **broken**.

**Detect flakiness with AI.** You don't have to wait for a test to flake again and again. When a check fails in the merge queue, AI investigates the failure right away. If the agent thinks it should pass, the check is rerun. When a single test fails in it, that test is marked flaky right away.

History-based detection keeps track of tests and marks them flaky or broken from their history. A test that fails and then passes on the same code, or fails inconsistently, is marked flaky. A flaky test can then be quarantined, so that when it fails again, CI passes the build instead of failing it. Whether a failure is quarantined depends on the evidence and your settings. See [Quarantine](quarantine.md#when-a-failure-is-quarantined) for when.

It works on every build, not just the merge queue.

{% hint style="info" %}
Flaky Tests is in beta and is a paid add-on. Ask Aviator to enable it on your account, then turn it on per repository. It starts in [shadow mode](quarantine.md#shadow-mode), so it doesn't affect anything by default.
{% endhint %}

## How it fits with the merge queue

<figure><img src="../.gitbook/assets/flaky-tests-two-layers.svg" alt="Flaky Tests works on every build; the merge queue's flaky retry works on queue drafts"><figcaption><p>Flaky Tests acts on every build. Flaky retry acts on the queue's drafts, and its reruns feed Flaky Tests.</p></figcaption></figure>

Aviator handles flakiness at two levels:

| | Flaky Tests | [Flaky retry](../mergequeue/concepts/flaky-test-management.md) (MergeQueue) |
| --- | --- | --- |
| Unit | One test, from JUnit reports | One CI check |
| Where it acts | Every build: pull requests, queue drafts, the default branch | The queue's draft pull requests |
| What it does | Quarantines a flaky test, so CI passes the build | Detects flakiness with AI on the first failure, reruns the check and keeps the pull request queued |
| Needs | [`aviator-ci`](reference/aviator-ci-cli.md) with `--junit` | GitHub Actions or Buildkite, or `aviator-ci` and a [rerun webhook](non-actions-ci.md) |

They work best together. Flaky retry is where AI detects flakiness: its verdict marks the failed test flaky on the first failure, and each rerun that passes is an observed retry. Once retries have passed on two queue commits, or the default branch shows the test is flaky, it can be quarantined.

## In this section

* [Getting started](getting-started.md): upload reports and see your tests.
* [Best practices](best-practices.md): a recommended starting config and how to roll it out.
* [Collections](collections.md): group tests by suite or team, each with its own owners and settings.
* [How tests are marked flaky](how-tests-are-marked-flaky.md): the evidence and the monitors that weigh it.
* [Quarantine](quarantine.md): when a failure is quarantined, and what CI does with the answer.
* [Non-Actions CI](non-actions-ci.md): Jenkins and other CI providers.
* Reference: the [`aviator-ci` CLI](reference/aviator-ci-cli.md) and the [`flaky_tests` configuration](reference/configuration.md).
