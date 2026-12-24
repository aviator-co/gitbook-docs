---
description: Upload JUnit reports from CI and see every test's history in Aviator.
---

# Getting started with Flaky Tests

Enable Flaky Tests in your Aviator config and send your CI results to Aviator to evaluate your tests. Start quarantining whenever you want. 

## 1. Turn it on

Ask Aviator to enable the Flaky Tests add-on on your account. Then add this to the repository's Aviator config, in `.aviator/config.yml` or the config page in the app:

```yaml
flaky_tests:
  enabled: true
  quarantine:
    shadow_mode: true
```

Quarantine starts in shadow mode. Aviator records what it would have quarantined without changing any signals.

## 2. Upload reports from CI

Create an API token under **Settings > API tokens** and store it as a secret named `AVIATOR_API_TOKEN` in your CI. On self-hosted Aviator, also set `AVIATOR_API_HOST` to its API URL.

Install [`aviator-ci`](reference/aviator-ci-cli.md#install) and wrap your test command with it. Select a test report file with `--junit`:

```bash
aviator-ci run --check ci/tests --junit reports/unit.xml --quarantine -- \
  pytest --junitxml=reports/unit.xml
```

`--check` is the name your CI reports to GitHub. `aviator-ci` uploads the report on every build, passing or failing. It reads the repository and commit from Jenkins, GitHub Actions or Buildkite, and elsewhere from the git checkout. Pass `--repo` and `--commit` when the detected ones are wrong, for example on another CI that builds a merge commit.

`--quarantine` is safe to add while shadow mode is on. It never changes the exit code, and prints which failures would have been quarantined.

Run it on every build: pull requests, the merge queue's drafts and the default branch. Only the default branch and the queue count as [evidence](how-tests-are-marked-flaky.md). Pull request runs are tracked but never count, so if you only wrap your pull request workflow, no test gets marked flaky.

To detect flakiness with AI on a test's first failure, also turn on the merge queue's [flaky retry](../mergequeue/how-to-guides/configure-flaky-test-management.md) for the same checks. It's enabled separately and only runs on a parallel-mode queue.

## 3. See your tests

Open **Flaky tests** in the Aviator sidebar. Each test shows its status, quarantine state, failures over the last 7 days and its last failure. Click on a test for more information like status changes and the evidence behind it.

The list shows tests that need attention by default. Pick **All** to search every test.

## 4. Turn quarantine on

Once you've seen what shadow mode would have quarantined, set `shadow_mode: false` to activate:

```yaml
flaky_tests:
  enabled: true
  quarantine:
    shadow_mode: false
```

When a build's only failures are quarantined tests, it passes. Read [Quarantine](quarantine.md) for exactly when, and [Best practices](best-practices.md) before rolling it out widely.
