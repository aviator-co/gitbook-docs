---
description: >-
  Use Flaky Tests and the merge queue's flaky retry with Jenkins and other CI
  that Aviator can't read or rerun on its own.
---

# Non-Actions CI

Aviator reruns GitHub Actions jobs itself. Every other CI, Buildkite included, reruns through a webhook, and CI such as Jenkins also needs `aviator-ci` to send its results:

| | What it gives you | Needed for |
| --- | --- | --- |
| [`aviator-ci`](reference/aviator-ci-cli.md) | uploads JUnit reports and the log of a failed test command | Flaky Tests on any CI; flaky retry reading the failure |
| A rerun webhook | Aviator calls your endpoint to start a check again | flaky retry rerunning a check |

## Uploading reports and logs

Wrap the test command in every build:

```bash
aviator-ci run --check continuous-integration/jenkins/tests \
  --junit reports/unit.xml -- make test-unit
```

* `--junit` feeds Flaky Tests, on every build.
* On a failed build, `aviator-ci` also uploads the command's output, so the merge queue's [flaky retry](../mergequeue/concepts/flaky-test-management.md) can read the failure on a draft. Without `--junit`, a passing build makes no network call.

`--check` must be the exact name your CI reports to GitHub, and for flaky retry the same name you list under `retriable_checks`.

## Rerunning checks through a webhook

For CI Aviator can't retry, host an endpoint that starts the check again: an AWS Lambda, a small proxy in front of your CI, or anything else that receives HTTPS. This is part of the merge queue's flaky retry and doesn't need the Flaky Tests add-on.

1. Under **Settings > Integrations > Webhooks**, set your endpoint as the **Webhook URL** in **Flaky check reruns**, and create the signing secret there. Requests are signed with it; without a secret Aviator sends nothing.
2. Opt the repository in:

```yaml
merge_rules:
  flaky_retry:
    enabled: true
    retriable_checks:
      - continuous-integration/jenkins/tests
    rerun_through_webhook: true
    rerun_start_timeout_seconds: 60   # how long your CI may take to report the rerun
```

The webhook is used for every retriable check that isn't a GitHub Actions job, Buildkite included, so your endpoint has to rerun each CI you list. The URL must be `https://` and a public host.

### The request

When a check on a draft is judged flaky, Aviator sends a signed `POST`:

```json
{
  "version": 1,
  "action": "rerun_check",
  "rerun_id": "inv_8812",
  "repository": "acme/app",
  "check_name": "continuous-integration/jenkins/tests",
  "head_commit_sha": "3f9c2e1d7b5a4c8e9f0a1b2c3d4e5f6a7b8c9d0e",
  "branch": "mq-bot-4f2c9e-1234-5678",
  "bot_pr_number": 5679,
  "failed_run_url": "https://jenkins.acme.internal/job/app/42/"
}
```

| Field | Description |
| --- | --- |
| `rerun_id` | Identifies this rerun. A repeated `rerun_id` is the same request sent again: start the build once. |
| `check_name` | The check to rerun, as reported to GitHub. |
| `head_commit_sha` | The commit the check failed on. |
| `branch`, `bot_pr_number` | The merge queue's draft pull request. |
| `failed_run_url` | The link on the failing status, usually the build to rerun. |

Verify `X-Aviator-Signature-SHA256` before acting on a request; see [webhook signatures](../api/reference/webhooks.md#webhook-signatures).

### Responding

* Start the check and reply with any `2xx` within 30 seconds. Redirects aren't followed. Anything else means no rerun is coming, but the failure still doesn't count toward the queue's failure depth.
* The rerun must report a pending status to GitHub within `rerun_start_timeout_seconds`. Queuing the build is enough.
* A second failure counts as a real one, and the pull request is dequeued.

### Example: Jenkins behind AWS Lambda

```python
import base64, hashlib, hmac, json, os, urllib.request

SECRET = os.environ["AVIATOR_WEBHOOK_SECRET"]
AUTH = base64.b64encode(
    f"{os.environ['JENKINS_USER']}:{os.environ['JENKINS_TOKEN']}".encode()
).decode()


def handler(event, context):
    body = event["body"]
    # API Gateway REST APIs keep each header's original case.
    headers = {k.lower(): v for k, v in event["headers"].items()}
    expected = hmac.new(SECRET.encode(), body.encode(), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, headers.get("x-aviator-signature-sha256", "")):
        return {"statusCode": 401}
    payload = json.loads(body)
    # .../job/app/42/ or, from multibranch, .../job/app/42/display/redirect -> .../job/app
    run_url = payload["failed_run_url"].rstrip("/").removesuffix("/display/redirect")
    job_url = run_url.rsplit("/", 1)[0]
    req = urllib.request.Request(
        f"{job_url}/build", method="POST", headers={"Authorization": f"Basic {AUTH}"}
    )
    with urllib.request.urlopen(req, timeout=10):
        pass
    return {"statusCode": 202}
```

For a parameterized job, call `buildWithParameters` instead of `build`.
