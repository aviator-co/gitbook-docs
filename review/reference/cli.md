---
description: Every aviator command, for you and your coding agent.
---

# Aviator CLI

The `aviator` CLI opens and updates reviews from your terminal or from inside a coding agent: the intent, acceptance criteria and decisions, and the Verify runs that check them. It's the preferred way to talk to Aviator.

This is a different tool from `av`, the [Stacked PRs CLI](../../aviator-cli/). The two are installed separately and don't depend on each other.

### Install

```bash
brew trust aviator-co/tap
brew install aviator-co/tap/aviator
```

`brew trust` is needed on Homebrew 6 and later. Without Homebrew, on Linux or Windows for example, see [Without Homebrew](../setting-up-your-machine.md#without-homebrew), which also covers keeping it up to date. `aviator upgrade` upgrades an install from the install scripts.

Confirm the install:

```bash
aviator version
```

### Authentication

#### OAuth (Preferred)

```bash
aviator login
```

`aviator logout` removes the stored session.

#### API Token

The CLI reads an API token from the `AVIATOR_API_TOKEN` environment variable:

```bash
export AVIATOR_API_TOKEN=<your token>
```

Create a User Access Token at [app.aviator.co/settings/personal/api\_token](https://app.aviator.co/settings/personal/api_token). Submissions are attributed to the user the token belongs to, so each person needs their own — a shared token collapses the audit trail.

You can also put the token in a config file. The CLI reads a `config.yaml` (`.json` and `.toml` also work) from the first of these that exists:

1. `$XDG_CONFIG_HOME/aviator/`
2. `~/.config/aviator/`
3. `~/.aviator/`
4. `$AVIATOR_HOME/`, if that variable is set

```yaml
aviator:
  apiToken: <your token>
```

A repo-local `.git/aviator/config.yaml` is merged on top of the global one, and environment variables override both.

For on-premise installations, point the CLI at your instance with `AVIATOR_API_HOST` (or `aviator.apiHost` in the config file). It defaults to `https://api.aviator.co`.

### Commands

| Command           | What it does                                                                                                                                                    |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `aviator verify`  | Submit intent and acceptance criteria for a change you're writing yourself.                                                                                     |
| `aviator sessions` | List reviews in a repo, or find the one on a branch or PR. See [`aviator sessions`](#aviator-sessions).                                                       |
| `aviator show`    | Show a review, its criteria, its latest verification, and its recent runs, e.g. `aviator show r/123`.                                                           |
| `aviator results` | Show every verdict from a review's latest verification, or from an earlier run with `--run`.                                                                    |
| `aviator verify add`, `aviator verify remove`, `aviator verify ready`, `aviator verify draft` | Group stacked PRs into one review. See [Stacked reviews](#stacked-reviews).                                                       |
| `aviator edit`    | Update a review's intent, replace its acceptance criteria, or switch its preview config. See [`aviator edit`](#aviator-edit).                                                               |
| `aviator dismiss` | Delete or waive acceptance criteria, or waive failing invariants, on a review. See [`aviator dismiss`](#aviator-dismiss).                                        |
| `aviator cancel`  | Cancel the verification run in progress on a review, e.g. `aviator cancel r/123`. A run that already started [still counts](../../verify/pricing-and-limits.md). |
| `aviator scenarios` | Show what a verification run exercised and the evidence it captured. Defaults to the latest run.                                                              |
| `aviator evidence` | Download one piece of evidence, such as a screenshot or a scenario's trace.                                                                                    |
| `aviator evidence submit` | Submit scenarios and evidence from your own run of the change, on any review.                                           |
| `aviator init`    | Set up your coding agents to capture intent before a PR. See [Agent hooks](agent-hooks.md).                                      |
| `aviator hooks`   | Manage the hooks `init` installed — `aviator hooks install` adds them without prompts, `aviator hooks uninstall` removes them.                                                                                     |
| `aviator skill`   | Point an agent without the Aviator plugin at one of its skills. See [`aviator skill`](#aviator-skill).                                                          |
| `aviator decisions` | Read and record a review's [decisions](../decisions/README.md). See [`aviator decisions`](#aviator-decisions).                                            |
| `aviator comments` | Read, open, answer and resolve a review's comment threads. See [`aviator comments`](#aviator-comments).                                  |
| `aviator specbits` | Read and submit a review's [specbits](../specbits/README.md), and find the guidance that applies to a branch. See [`aviator specbits`](#aviator-specbits). |
| `aviator invariants` | Manage your account's [invariants](../../verify/concepts/invariants.md).                                                                                               |
| `aviator version` | Print the CLI version.                                                                                                                                          |

`verify`, `sessions`, `show`, `results`, `edit`, `dismiss`, `scenarios`, `evidence submit`, `decisions`, `comments`, `specbits`, and `invariants` take `--json` to print a single JSON object instead of the human summary. Reviews are identified by `id` (for example `r/123`) and `url`.

### `aviator sessions`

Lists your reviews in a repo, newest first, or everyone's with `--all`. Check here before running `aviator verify`, to find the review a branch already has. A branch is refused when you already have a review on it, or its open PR is in one.

```bash
aviator sessions --repo myorg/myrepo --branch add-rate-limiting
aviator sessions --repo myorg/myrepo --pr 1234
aviator sessions --repo myorg/myrepo --all
```

| Flag       | Required | Description                                          |
| ---------- | -------- | ---------------------------------------------------- |
| `--repo`   | yes      | GitHub repo as `owner/repo`.                         |
| `--branch` | no       | Only reviews on this working branch.                 |
| `--pr`     | no       | Only reviews linked to this PR number, whoever created them. |
| `--all`    | no       | Include everyone's reviews, not just yours.          |
| `--status` | no       | `active` (the default) or `archived`. With `--pr`, any status unless you pass this. |
| `--limit`  | no       | Reviews per page. Defaults to 20, up to 100.         |
| `--page`   | no       | Page number, starting at 1.                          |

### `aviator verify`

Creates a review seeded with your acceptance criteria. The implementation stays with you — Aviator verifies the PR opened from the working branch against the criteria.

```bash
aviator verify \
  --repo myorg/myrepo \
  --intent "Add rate limiting to the public API so one client can't exhaust capacity" \
  --working-branch add-rate-limiting \
  --criteria-file criteria.txt
```

| Flag               | Required | Description                                                                                                                                                         |
| ------------------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--repo`           | yes      | GitHub repo as `owner/repo`.                                                                                                                                        |
| `--intent`         | yes      | Short, plain-language description of what the change is for.                                                                                                        |
| `--criteria`       | one of   | A single acceptance criterion. Repeatable.                                                                                                                          |
| `--criteria-file`  | one of   | Path to a file with one criterion per line. Preferred for more than two or three criteria — it avoids shell-quoting problems. Mutually exclusive with `--criteria`. |
| `--working-branch` | no       | The branch the work lives on, so a PR opened from it is verified against these criteria.                                                                            |
| `--target-branch`  | no       | Base branch to verify against. Defaults to the repo default.                                                                                                        |
| `--spec`           | no       | Path to a spec file carrying the key decisions and architecture.                                                                                                    |
| `--scenario-guidance` | no | A note on how to verify the change, such as which seeded user to log in as. It's read until the review's first scenarios are written, and it can't be changed after. |
| `--preview`        | no       | One of the repo's preview configs for the review's runs to use instead of the repo default. It sticks until changed. |
| `--external-evidence` | no    | Creates the review as a draft that runs nothing until you submit evidence with `aviator evidence submit`. See [Submitting evidence from your own run](../../verify/how-to-guides/submitting-evidence-from-your-own-run.md). |
| `--draft`          | no       | Creates a draft [stacked review](#stacked-reviews) that holds PRs and criteria and runs nothing until marked ready. `--working-branch` isn't needed. Can't be combined with `--external-evidence`. |

The command prints the review URL and the number of criteria it recorded. When the workspace's verification is set to Automatic, the first verification run happens when the PR is marked ready for review. With Manual only, it happens when you start one with `aviator verify r/123`. With Off, the review still works but nothing runs.

Each PR gets one review, and a review tracks one PR unless it's a [stacked review](#stacked-reviews). Running `aviator verify` again for a branch that already has a review is refused with a `409 session-exists` error that names the existing review. Use [`aviator edit`](#aviator-edit) to change it, and [`aviator sessions`](#aviator-sessions) to find it. See [How a PR gets its review](github-integration.md#how-a-pr-gets-its-review).

For stacked PRs, either submit once per PR, each with its own `--working-branch`, intent, and criteria, with the parent branch as `--target-branch`, or group them into a [stacked review](#stacked-reviews).

To start a verification run on an existing review, pass its ID: `aviator verify r/123`. If an equivalent run already exists for the current commit and criteria, you get that run back instead of a new one. `--force` starts a fresh full run anyway. `--evaluator-only` re-judges the evidence an earlier run collected instead of collecting it again. It's refused once criteria have been added or reworded, since those need a full run. `--regenerate-scenarios "<feedback>"` rewrites the review's scenarios before the run, with the feedback saying what the new ones should do differently. When verification is Off, it's refused with a `409 verification-off` error. The command prints the run's ID, and `aviator results r/123 --run <id>` follows that run even after a newer one starts.

### Stacked reviews

A stacked review holds up to 10 stacked PRs under one intent and one set of criteria, and runs on the top PR. See [Verifying a stack of PRs](../../verify/how-to-guides/verifying-a-stack.md).

For example, to group PRs #101 and #102 into one review, then split #102 into its own review and move the first one back to draft:

```bash
aviator verify --draft --repo myorg/myrepo --intent "..." --criteria-file criteria.txt
aviator verify add r/123 --pr 101 --pr 102 --criteria-file criteria.txt --expected-version 1
aviator verify ready r/123
aviator verify remove r/123 --pr 102 --criteria-file criteria.txt --expected-version 2
aviator verify add --new --repo myorg/myrepo --pr 102 --intent "..." --criteria-file criteria-102.txt --from r/123
aviator verify draft r/123
```

| Command | What it does |
| ------- | ------------ |
| `aviator verify add r/123` | Adds the `--pr` PRs to a draft or ready review. Adding to a ready review cancels a running verification and holds the PRs' checks until the next run. |
| `aviator verify add --new` | Opens a new ready review from the `--pr` PRs, with `--repo`, `--intent` and criteria. `--from` links it to the review the PRs were removed from. |
| `aviator verify remove r/123` | Removes the `--pr` PRs. The PRs left must still form one chain. A running verification is cancelled. |
| `aviator verify ready r/123` | Marks a draft review ready. It starts no run. |
| `aviator verify draft r/123` | Moves a ready review back to draft. A running verification finishes. |

`add` and `remove` replace the review's full criteria list, like `aviator edit`. Pass `--criteria` or `--criteria-file` with the criteria for every PR the review will hold, and `--expected-version` from `aviator show`. Without `--intent`, the intent stays as it was. `--pr` is repeatable, in any order. Every command takes `--json`.

### `aviator edit`

Updates the intent of an existing review, replaces its acceptance criteria, or switches the preview config its runs use (`--preview`), in any combination.

```bash
aviator edit r/123 --intent "Rate limit the public API per client"
aviator edit r/123 --expected-version 4 --criteria-file criteria.txt
```

Replacing criteria replaces the whole list, so pass the complete new set. `--expected-version` is required with criteria. Read the current version from `aviator show r/123`. If the criteria changed since you read it, the edit is refused and nothing is written, so read the version again and retry. Edits don't start a verification run; run `aviator verify r/123` when you're ready.

A criterion whose text is unchanged keeps its key and the way it's checked. A reworded criterion counts as new. It gets a new key, and the next full run plans how to check it. See [Understanding verification results](../../verify/how-to-guides/understanding-verification-results.md#the-criterion-is-wrong).

### `aviator dismiss`

Clears acceptance criteria off a review so they no longer gate the PR. A task criterion is deleted, or waived with a justification. An invariant is waived for this PR, with a category and a justification. `aviator show` and `aviator results` print each criterion's handle as `[key ...]` or `[invariant ...]`.

```bash
aviator dismiss r/123 --key 3f2a9c...
aviator dismiss r/123 --criteria-json '[
  {"stable_key": "3f2a9c...", "action": "waive", "justification": "Verify can't reach the payment sandbox from the preview"},
  {"baseline_invariant_id": 42, "category": "flaky", "justification": "Known flake, tracked separately"}
]'
```

`--criteria-json` (or `--criteria-json-file`) takes a JSON array. Each entry is `{"stable_key": "..."}` to delete a criterion, `{"stable_key": "...", "action": "waive", "justification": "..."}` to waive one, or `{"baseline_invariant_id": 42, "category": "...", "justification": "..."}` to waive an invariant. A waived task criterion stays waived on later runs until its text is edited. The categories are `false_positive`, `doesnt_apply`, `flaky`, `accepted_risk`, and `fix_in_followup`; see [Understanding verification results](../../verify/how-to-guides/understanding-verification-results.md#the-invariant-doesnt-fit-this-change) for when to use each. `--key` is shorthand for a `stable_key` entry and is repeatable.

`dismiss` needs a user access token, from `aviator login` or a personal token. An account-scoped API token is refused.

### `aviator scenarios` and `aviator evidence`

`aviator scenarios r/123` shows what the review's latest verification run exercised: each scenario's status, the criteria it covers, and the evidence it captured, with an ID for each piece of evidence. Every scenario that ran records a trace of the verifier's actions. Pass `--run <id>` to see an earlier run instead. `aviator show r/123` lists a review's recent runs with their IDs.

```bash
aviator scenarios r/123
aviator scenarios r/123 --run 887
aviator evidence 4567 -o trace.json
```

`aviator evidence <id>` prints a short-lived signed URL for the file. With `-o <path>` it downloads the file instead, or writes it to stdout with `-o -`. Like `curl -o`, it overwrites an existing file at that path once the download starts.

For scenarios you submitted, `aviator scenarios` shows who submitted each scenario and for which commit in place of the tool call count.

### `aviator evidence submit`

Submits the scenarios you ran yourself and the evidence each step produced. Any review takes a submission; one created with `--external-evidence` is a draft waiting for its first.

```bash
aviator evidence submit r/123 evidence.json
```

The manifest is a JSON file: scenarios with a summary and ordered steps, each step listing evidence files with a `type`, a `file` path relative to the manifest, and a `label` saying what the file shows. A scenario may pin the criteria it covers. The CLI uploads every file the review doesn't already have and confirms the uploads. Submitting replaces the review's previous submission. Once every file is uploaded, a draft review becomes active and a run starts if the evidence is for the pull request's head commit, unless verification is Off.

| Flag       | Description                                                                                          |
| ---------- | ---------------------------------------------------------------------------------------------------- |
| `--commit` | The full 40-character SHA the evidence was captured against. Overrides the manifest's `commit_sha`; one of the two is required. |
| `--json`   | Print a single JSON object with the scenario and scenario run ids and one `files` entry per declared file, giving its `path`, `evidence_id` and `status`. |

The manifest format and the evidence types are in [Submitting evidence from your own run](../../verify/how-to-guides/submitting-evidence-from-your-own-run.md).

With `--json`, `aviator scenarios` also lists each scenario's steps. Each piece of evidence carries the `step_id` it was captured on. See [Understanding verification results](../../verify/how-to-guides/understanding-verification-results.md#reading-a-scenario-trace) for the trace format.

### `aviator decisions`

Reads and records a review's [decisions](../decisions/README.md). Requires v0.0.29 or later. `aviator decisions apply --help` prints the current batch format.

| Subcommand | What it does |
| ---------------------------------------------- | ------------------------------------------------------------------- |
| `list <review>` | List a review's decisions, each with its comment count. |
| `show <review> <decision-id>` | Show one decision with its comment thread. |
| `apply <review> --file <path>` | Create, change, settle, reopen, and comment from a JSON batch. `--file -` reads stdin. |

```bash
aviator decisions list r/123 --status open --json
aviator decisions show r/123 7 --json
aviator decisions apply r/123 --file batch.json --json
```

`list` flags:

| Flag       | Description                                |
| ---------- | ------------------------------------------ |
| `--status` | `open` or `settled`. Defaults to both.     |
| `--limit`  | Decisions per page. Defaults to 20, up to 100. |
| `--page`   | Page number, starting at 1.                |

#### Batch format

A batch is `{"decisions": [...]}` with at least one item, and it's all or nothing.

| Key | Applies to | Description |
| ------------ | ---------------- | --------------------------------------------------------------------------------- |
| `id` | Existing decision | The decision to change. Leave it out to create a decision. |
| `author` | Create or change | `{"role": ..., "model": ..., "harness": ..., "skills": [...]}`. `role` is required: `person`, `coding_agent`, or `review_agent`. |
| `type` | Create or change | `question`, `possible_bug`, `risk`, or `choice`. Required to create. |
| `title` | Create or change | Required to create. |
| `summary` | Create or change | Null clears it. |
| `anchor` | Create or change | `{"commit_sha", "file_path", "start_line", "end_line"}`, replaced as a whole. Null clears it. |
| `outcome` | Create or change | `decided`, `fixed`, `intended`, `accepted_risk`, `follow_up`, or `withdrawn`. Settles the decision and needs a `resolution`. Null reopens it and needs a new comment. |
| `resolution` | Create or change | Why it was settled this way. |
| `comments` | Any item | New comments, or edits to existing ones. Applied after the decision's change. A new comment reopens a settled decision, unless the item settles it. |
| `reopen` | Existing decision | `false` keeps a settled decision settled when you comment on it. Defaults to `true`. |

An item with an `id` changes only the keys it has.

Each entry in `comments` is one of:

* **A new comment:** `{"author": {...}, "body": "...", "model_metadata": {...}}`. Without an `author` it takes the item's. `model_metadata` is optional.
* **An edit:** `{"id": 23, "body": "..."}`, with no other keys.

The rules the server enforces:

* Anyone can settle, reopen, and comment.
* Only the user who raised a decision can change its type, title, summary, or anchor.
* A settled decision has to be reopened before it can change.
* Only the user who wrote a comment can edit it.

`apply` needs a user access token, from `aviator login` or a personal token. An account-scoped API token can run `list` and `show`, but `apply` is refused.

The response has each item's decision in request order, with its comments. In `list` and `show` output, `raised_by` is the account that raised the decision, and `author` is the role and agent details of whoever wrote its current version. For a settled decision, that's who settled it. `author` here means who wrote the entry, not the PR's author.

See [Work with decisions](../decisions/working-with-decisions.md#batch-recipes) for examples and errors.

### `aviator comments`

Reads and answers the comment threads on a review: the ones written in Aviator on the intent, a criterion, a scenario, a piece of evidence or a decision, and the ones on its pull requests from GitHub. `aviator comments apply --help` prints the current batch format.

| Subcommand | What it does |
| --- | --- |
| `list <review>` | List a review's threads with their comments. |
| `show <review> <comment-id>` | Show the thread that holds a comment. |
| `apply <review> --file <path>` | Open, reply to, edit and resolve threads from a JSON batch. `--file -` reads stdin. |

```bash
aviator comments list r/123 --status open --json
aviator comments show r/123 av_45 --json
aviator comments apply r/123 --file batch.json --json
```

A comment's id starts with `av_` if it was written in Aviator, or `gh_` if it came from GitHub. Replying to or resolving a GitHub thread does it on the pull request as you.

`list` flags:

| Flag | Description |
| --- | --- |
| `--status` | `open` or `resolved`. Defaults to both. |
| `--source` | `aviator` or `github`. Defaults to both. |
| `--limit` | Threads per page. Defaults to 20, up to 100. |
| `--page` | Page number, starting at 1. |

Each item in a batch is applied on its own, so one can fail while the rest go through. Resend only the ones that failed. One that failed as `unconfirmed` may already be on GitHub, so check there first.

On a self-hosted instance that doesn't support comments yet, the CLI says so.

### `aviator specbits`

Reads and submits a review's [specbits](../specbits/README.md): the short tables, notes, and diagrams in its Overview. Requires v0.0.41 or later. `aviator specbits submit --help` prints the current file format.

Before v0.0.41 the command was `aviator artifacts`.

| Subcommand | What it does |
| ---------------------------------------------- | ------------------------------------------------------------------- |
| `list <review>` | List a review's current specbits. |
| `show <review> <specbit-id>` | Show one specbit in full, with its Mermaid source. |
| `submit <review> --file <path>` | Replace the review's specbits with the set in a JSON file. `--file -` reads stdin. |
| `guidance` | List the [guidance files](../specbits/specbit-guidance-files.md) that apply to the current branch's changed files. Runs locally. |

```bash
aviator specbits list r/123 --json
aviator specbits show r/123 31
aviator specbits submit r/123 --file specbits.json
aviator specbits guidance --base main
```

#### File format

```json
{
  "summary": "Signed webhooks are checked before they reach the queue",
  "head_sha": "abc1234",
  "author": {"role": "coding_agent", "model": "...", "harness": "...", "skills": ["..."]},
  "specbits": [
    {
      "category": "Flow",
      "title": "Webhook signature gate",
      "diagram": "flowchart LR\n  hook[Webhook] --> gate[Verify signature]:::new\n  gate --> queue[Queue]:::changed",
      "body": "Requests with a bad signature get a 401 and [never reach the queue](src/webhooks/gate.py:40-48).",
      "pr_numbers": [123]
    }
  ]
}
```

| Key | Description |
| ------------ | --------------------------------------------------------------------------------- |
| `summary` | Optional, up to 500 characters. A short primer on what the specbits cover. |
| `head_sha` | Optional. The commit the specbits were written against. Links to files go to the PR's diff only when this is the PR's head. |
| `author` | Required. `role` is `person`, `coding_agent`, or `review_agent`, with optional `model`, `harness`, and `skills`. |
| `specbits` | 1 to 30 specbits. |

Each specbit:

| Key | Description |
| ------------ | --------------------------------------------------------------------------------- |
| `category` | Required, up to 100 characters. Specbits with the same category share a tab. |
| `title` | Required, up to 200 characters. |
| `body` | Markdown, up to 20,000 characters. A link whose target is `path`, `path:40`, or `path:40-48` from the repo root becomes a link to that file. |
| `diagram` | Mermaid source, up to 20,000 characters. Nodes with the classes `:::new`, `:::changed`, and `:::removed` are highlighted. |
| `pr_numbers` | Optional, up to 50. The pull requests this specbit covers, on a review with several. |

A specbit needs a `body`, a `diagram`, or both. Keys not listed here are rejected.

A submit replaces the whole set, so send every specbit every time. To change one, take the `specbit_set` from `aviator specbits list <review> --json`, drop its `id` and `created_at` and each specbit's `id`, edit it, and submit the result.

`submit` needs a user access token, from `aviator login` or a personal token.

#### `guidance` flags

| Flag | Description |
| -------- | ------------------------------------------------------------------- |
| `--base` | The branch or commit to compare against. Defaults to the repo's default branch. |
| `--all` | List every guidance file in the repo, whatever the branch changed. |

### `aviator invariants`

Manages your account's [invariants](../../verify/concepts/invariants.md). `list`, `categories`, `owner-teams`, `insights`, `show`, `reviews`, and `waivers` work with any API token. The other subcommands need a user signed in with `aviator login` or a personal access token: anyone can `create`, and the rest need a maintainer, an admin, or a direct member of the invariant's [owner team](../../verify/concepts/invariants.md#owner-teams). Every subcommand takes `--json` to print the result as JSON.

| Subcommand                    | What it does                                                                                    |
| ----------------------------- | ----------------------------------------------------------------------------------------------- |
| `list`                        | List invariants, newest first.                                                                  |
| `categories`                  | List the category slugs that `create` and `edit` accept.                                       |
| `create`                      | Create an invariant. It's active immediately unless you pass `--disable`.                       |
| `edit <id>`                   | Change only the fields you pass.                                                                |
| `approve <id>...`             | Set invariants to `active`.                                                                     |
| `reject <id>...`              | Set invariants to `rejected`. They stop applying but stay on record.                            |
| `set-status <status> <id>...` | Set invariants to `pending`, `active`, or `rejected`.                                           |
| `delete <id>`                 | Set an invariant to `rejected`. `set-status pending <id>` restores it.                          |
| `list --usage`                | Add applied, failed, failure rate, and waived counts to each row.                                |
| `insights`                    | Rank active invariants by times applied, failure rate, and waivers, and list the never-applied ones. |
| `show <id>`                   | One invariant with its usage, by version and optionally by repository, and its latest waivers.  |
| `reviews <id>`                | The reviews an invariant applied to, with the outcome on each.                                   |
| `waivers`                     | Waivers across the account, newest first.                                                        |
| `owner-teams`                 | List the teams invariants can be owned by, with how many each owns. Takes `--limit` and `--page` like `list`. |
| `set-owner <team\|default> <id>...` | Hand invariants to an owner team (`org/team-slug`), or `default` to fall back to the account's default owner team. |

`list` flags:

| Flag       | Description                                                                                                                  |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `--status` | `pending`, `active`, or `rejected`.                                                                                          |
| `--repo`   | Only invariants that apply to this `owner/repo`, including account-wide ones.                                                |
| `--source` | Comma-separated sources: `manual`, `ai_generated`, `ai_generated_docs`, `ai_generated_pr_comments`, `template`, `slack`, `github_comment`. |
| `--ids`    | Comma-separated invariant IDs.                                                                                               |
| `--owner-team` | Comma-separated `org/team-slug` teams. The default owner team includes the invariants that fall back to it.              |
| `--unowned` | Only invariants with no owner team and no default to fall back to.                                                          |
| `--limit`  | Invariants per page. Defaults to 20, up to 100.                                                                              |
| `--page`   | Page number, starting at 1. The JSON response's `has_more` says whether another page exists.                                 |
| `--usage`  | Add usage counts to each row, and show only active invariants unless `--status` is passed.                                   |
| `--sort`   | With `--usage`: `applied`, `failure_rate`, `waived`, or `waive_rate`, highest first.                                         |
| `--never-applied` | With `--usage`: only enabled invariants no review has applied.                                                        |

`create` and `edit` flags:

| Flag                        | Description                                                                                                                  |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `--title`                   | Short name for the rule. Required on `create`.                                                                               |
| `--category`                | Category slug from `aviator invariants categories`. Required on `create`.                                                   |
| `--body`, `--body-file`     | The rule itself, inline or from a file. One is required on `create`.                                                         |
| `--repo`                    | Limit the invariant to this `owner/repo`. Repeatable. On `edit`, replaces the existing set.                                  |
| `--condition`               | `file_path_glob=<glob>` or `language=<tag>` to include, `file_path_glob!=<glob>` to exclude. Repeatable. On `edit`, replaces the existing set. See [Invariant conditions](../../verify/reference/invariant-conditions.md). |
| `--disable`                 | Turn the invariant off. On `edit`, only works on active invariants.                                                          |
| `--enable`                  | Turn an active invariant back on. Use `approve` for a pending one. `edit` only.                                             |
| `--account-scoped`          | Apply the invariant to every repository. `edit` only.                                                                        |
| `--no-conditions`           | Remove all conditions. `edit` only.                                                                                          |
| `--owner-team`              | Set the owner team to this `org/team-slug`. Repeatable, and replaces the existing set. `edit` only.                          |
| `--default-owner`           | Remove the owner teams so the default owner team applies. `edit` only.                                                       |

`insights`, `show`, `reviews`, and `waivers` flags:

| Flag            | Description                                                                                                                  |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `--since`       | `insights` only. Count only reviews since `<N>d` ago (for example `7d`), a `YYYY-MM-DD` date, or `all`. The last 30 days by default. |
| `--repo`        | Only reviews in this `owner/repo`. `insights`, `reviews`, and `waivers`.                                                     |
| `--status`      | `insights` only. Which invariants to rank. `active` by default.                                                              |
| `--limit`       | Rows per table on `insights`, rows per page on `reviews` and `waivers`. Defaults to 20, up to 100.                           |
| `--page`        | Page number, starting at 1. `reviews` and `waivers`.                                                                         |
| `--by-repo`     | `show` only. Add a per-repository breakdown.                                                                                 |
| `--outcome`     | `reviews` only. `pass`, `fail`, `warn`, `error`, `waived`, `fixed` (failed on an earlier run, passes now), or `not_run`. |
| `--invariant`   | `waivers` only. Only waivers of this invariant ID.                                                                           |
| `--user`        | `waivers` only. `me`, or an email on the account. `me` needs a user token.                                                   |
| `--category`    | `waivers` only. `false_positive`, `doesnt_apply`, `flaky`, `accepted_risk`, or `fix_in_followup`.                            |

See [Managing invariants with the CLI](../../verify/how-to-guides/managing-invariants-with-the-cli.md) for what makes a good invariant.

### `aviator skill`

Prints where one of the Aviator plugin's skills is, so an agent without the plugin can read it and follow it. The [agent hooks](agent-hooks.md) point agents at it, so you rarely run it yourself.

```bash
aviator skill verify-submit
```

It takes `verify-submit`, `verify-review`, `decisions`, `specbits` or `verify-evidence`, also written the way the skills name each other, such as `/aviator:decisions`. It downloads the skills from [aviator-co/agent-plugins](https://github.com/aviator-co/agent-plugins) to your user cache folder, again only when they've changed, and uses the last download with a warning if GitHub can't be reached. The first run needs network access. It works before you sign in and outside a repository.

### Using the CLI from a coding agent

You rarely type `aviator verify` by hand. The `/verify-submit` skill reads the change, drafts the intent and acceptance criteria with you, and calls the CLI for you. It comes with the Aviator plugin from [aviator-co/agent-plugins](https://github.com/aviator-co/agent-plugins), and an agent without the plugin gets it from [`aviator skill`](#aviator-skill).

Run `aviator init` once per repo to have your agent remind you before a PR is opened. See [Agent hooks](agent-hooks.md).

The `/aviator:decisions` skill records the decisions from your session with `aviator decisions apply`, and `/verify-submit` uses it to record them with the submission. See [Record decisions with /aviator:decisions](../decisions/recording-decisions.md).

The `/aviator:verify-review` skill reads someone else's review with you and posts the feedback you approve. See [Reviewing with your agent](../reviewing/reviewing-with-your-agent.md).

The `/aviator:specbits` skill writes a review's specbits and submits them with `aviator specbits submit` once you approve them. See [Add specbits to a review](../specbits/adding-specbits-to-a-review.md).

### See also

* [Agent hooks](agent-hooks.md) — the pre-PR reminder
* [Your first review](../your-first-review.md) — hands-on tutorial
* [Work with decisions](../decisions/working-with-decisions.md) — read, answer, and record decisions
* [Writing effective acceptance criteria](../../verify/how-to-guides/writing-effective-acceptance-criteria.md)
