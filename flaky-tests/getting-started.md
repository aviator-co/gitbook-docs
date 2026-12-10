---
description: Upload JUnit reports from CI and see every test's history in Aviator.
---

# Getting started with Flaky Tests

This takes a CI change and a few lines of config. Nothing changes for your builds until you turn quarantine on at the end.

## 1. Turn it on

Ask Aviator to enable the Flaky Tests add-on on your account. Then add this to the repository's Aviator config, in `.aviator/config.yml` or the config page in the app:

```yaml
flaky_tests:
  enabled: true
```

Quarantine starts in shadow mode: Aviator records what it would have quarantined without changing any build.

## 2. Upload reports from CI

Create an API token under **Settings > API tokens** and store it as a secret named `AVIATOR_API_TOKEN` in your CI. On self-hosted Aviator, also set `AVIATOR_API_HOST` to its API URL.

Install [`aviator-ci`](reference/aviator-ci-cli.md#install), pinned to a release, and wrap your test command with it. Point `--junit` at the report the command writes:

```bash
aviator-ci run --check ci/tests --junit reports/unit.xml --quarantine -- \
  pytest --junitxml=reports/unit.xml
```

`--check` is the name your CI reports to GitHub for this check. `aviator-ci` uploads the report on every build, passing or failing. It reads the repository and commit from Jenkins, GitHub Actions or Buildkite, and elsewhere from the git checkout. Pass `--repo` and `--commit` only when those are wrong.

`--quarantine` is safe to add now: while shadow mode is on, it never changes the exit code, and prints which failures would have been quarantined.

Run it on every build: pull requests, the merge queue's drafts and the default branch. The default branch and the queue are where most of the [evidence](how-tests-are-marked-flaky.md) comes from.

To detect flakiness with AI on a test's first failure, also turn on the merge queue's [flaky retry](../mergequeue/how-to-guides/configure-flaky-test-management.md) for the same checks. It's enabled separately and only runs on a parallel-mode queue.

## 3. See your tests

Open **Flaky tests** in the Aviator sidebar. Each test shows its status, quarantine state, failures over the last 7 days and its last failure. Open one for its history and every status change with the evidence behind it.

The list shows tests that need attention by default. Pick **All** to search every test.

## 4. Turn quarantine on

Once you've seen what shadow mode would have quarantined, let CI act on it by setting `shadow_mode: false`:

```yaml
flaky_tests:
  enabled: true
  quarantine:
    shadow_mode: false
```

From then on, a build whose only failures are quarantined tests passes. Read [Quarantine](quarantine.md) for exactly when, and [Best practices](best-practices.md) before rolling it out widely.
