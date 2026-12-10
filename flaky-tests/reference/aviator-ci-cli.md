---
description: Install and flags for aviator-ci, the CLI that uploads test results to Aviator.
---

# aviator-ci CLI

[`aviator-ci`](https://github.com/aviator-co/ci-uploader) is an open-source, single-binary CLI. It uploads JUnit reports from every build and the log of a failed test command (except on GitHub Actions, where Aviator reads the job's log from GitHub), and always exits with the test command's exit code, even if the upload fails. The one exception is `--quarantine`, when every failed test is [quarantined](../quarantine.md).

## Install

Pin a version, so a new release can't change your builds until you choose it:

```bash
VERSION=v0.2.0
BIN=aviator-ci_linux_amd64
BASE=https://github.com/aviator-co/ci-uploader/releases/download/$VERSION
curl -fsSLO "$BASE/$BIN" -O "$BASE/checksums.txt"
grep " $BIN\$" checksums.txt | sha256sum -c -
install -m 755 "$BIN" /usr/local/bin/aviator-ci
```

Builds are published for `linux`, `darwin` and `windows` on `amd64` and `arm64`.

## Environment

| Variable | |
| --- | --- |
| `AVIATOR_API_TOKEN` | An Aviator API token. Required. |
| `AVIATOR_API_HOST` | The API URL, for self-hosted Aviator. |

## Commands

**`run`** wraps the test command:

```bash
aviator-ci run --check ci/tests --junit reports/unit.xml --quarantine -- \
  pytest --junitxml=reports/unit.xml
```

It keeps the last 16 MiB of output for the log upload. When the build is aborted, it passes the signal on and uploads nothing, so put a timeout inside it (`-- timeout 30m make test`) to still upload from a hung run.

**`upload`** is for a test step that already ran:

```bash
start=$(date +%s); rc=0
make test > out.txt 2>&1 || rc=$?
aviator-ci upload --check ci/tests --log out.txt --junit 'reports/*.xml' \
  --started-at "$start" --exit-code "$rc"
```

The `|| rc=$?` keeps a shell running with `-e`, as Jenkins and GitHub Actions do, from stopping before the upload.

## Flags

| Flag | |
| --- | --- |
| `--check` | The check's name, as reported to GitHub. Required. |
| `--junit` | JUnit reports to upload, as a glob such as `'reports/**/*.xml'`. Uploaded on passing builds too. Repeatable. |
| `--quarantine` | Exit 0 when every failed test is quarantined. Needs `--junit`: without it, or with a bad `--quarantine-exit-codes`, `run` exits 2 without running the command. |
| `--quarantine-exit-codes` | Exit codes that mean "tests failed", which `--quarantine` may turn into 0. Default `1`. |
| `--variant` | Keeps a separate history per environment, such as `linux` or `py3.12`. At most 128 characters, no `\|`. Default: on Jenkins, the stage's name. |
| `--branch` | The branch under test. Default: from the CI environment, then git. |
| `--pull-request` | The pull request number in a PR build. Default: from the CI environment. |
| `--commit` | The full SHA under test. Default: the PR head in a Jenkins or GitHub Actions `pull_request` build, or in a Buildkite build of GitHub's test merge commit, else `GIT_COMMIT`, then `git rev-parse HEAD`. Pass it when your CI builds a merge of the PR with its target. |
| `--repo` | `owner/name`. Default: from `GIT_URL`, `BUILDKITE_REPO` or `GITHUB_REPOSITORY`, then the git remote `origin`. |
| `--build-url` | This build's URL. Default: `BUILD_URL`, `BUILDKITE_BUILD_URL` or the GitHub Actions run. |
| `--exit-code` | `upload` only: the test command's exit code. Required. With `0`, only reports are uploaded. |
| `--log` | `upload` only: the test command's output. Not uploaded on GitHub Actions. |
| `--started-at` | `upload` only: when the test command started, as Unix seconds or RFC 3339. Required with `--junit`, so reports left by an earlier build aren't counted. |
