---
description: >-
  This page guides you through configuration files and all the possible ways you
  can customize your MergeQueue experience. Check the main Merge Rules you can
  use.
---

# Configuration Reference MergeQueue

MergeQueue communicates with pull request using GitHub labels, GitHub comments and the [<mark style="color:blue;">Aviator CLI</mark>](../../aviator-cli/). To learn about how to apply the rules, read the [<mark style="color:blue;">intro guide to Merge Rules</mark>](../configuration-file.md).

This page will guide you through the entire configuration files and all the possible ways you can customize your MergeQueue experience.

## Merge Rules

### Labels

```yaml
merge_rules:  
  labels:    
    trigger: "label_name"    
    skip_line: "skip_line"    
    merge_failed: "blocked"    
    skip_delete_branch: "do-not-delete"
```

{% tabs %}
{% tab title="Attributes" %}
<table><thead><tr><th width="212.39999999999998">Name</th><th width="150">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>trigger</strong></td><td>String</td><td>(<em>Required</em>). This label is used to identify that a pull request is ready to be processed by Aviator bot. Once labeled, the bot will verify that the PR has passed all the required conditions and then merge the PR.</td></tr><tr><td><strong>skip_line</strong></td><td>String</td><td>When tagged with this label, Aviator bot will move the PR to the front of the queue.</td></tr><tr><td><strong>merge_failed</strong></td><td>String</td><td>If the pull request fails to merge, Aviator bot will add this label.</td></tr><tr><td><strong>skip_delete_branch</strong></td><td>String</td><td>If <code>delete_branch</code> is enabled, Aviator bot will skip deleting a branch with this label after merging.</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

### Preconditions

```yaml
merge_rules:  
  labels:    
    trigger: "label_name"  
  preconditions:    
    number_of_approvals: 1    
    required_checks:
      # Note: both a string or a more detailed conditional check is accepted
      # for conditional_check, both skipped and success are considered passing      
      - check_1
      - name: conditional_check
        acceptable_statuses:
          - skipped
          - success
      - "golang-*"  # matches golang-test, golang-lint, etc.
    use_github_mergeability: true    
    conversation_resolution_required: false
    require_verified_commits: false
    validations:
    - name: missing JIRA ticket in PR title
      match:
        type: title
        regex:
        - -\s\[[^\]]*\]
        - ()
    - name: validation_body
      match:
        type: body
        regex:
        - -\s\[[^\]]*\]yam
```

{% tabs %}
{% tab title="Attributes" %}
<table><thead><tr><th>Name</th><th width="150">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>number_of_approvals</strong></td><td>Integer</td><td>Minimum number of reviewers that should approve the PullRequest before it can qualify to be merged. Defaults to 1.</td></tr><tr><td><strong>required_checks</strong></td><td>List[Union[String, ConditionalCheck]]</td><td>Checks that need to pass before Aviator bot will merge the PR. Supports shell wildcard (glob) patterns. Also supports other acceptable CI statuses if your repo uses conditional status checks. See the Example tab.</td></tr><tr><td><strong>use_github_mergeability</strong></td><td>Boolean</td><td>Determines whether to use the default required checks specified in branch protection rules on GitHub. When this setting is enabled, Aviator bot will ignore <code>required_checks</code>. Defaults to <code>true</code>.</td></tr><tr><td><strong>conversation_resolution_required</strong></td><td>Boolean</td><td>Determines whether Aviator bot will queue the PR only after all conversations are resolved. Defaults to <code>false</code>.</td></tr><tr><td><strong>require_verified_commits</strong></td><td>Boolean</td><td>Determines whether Aviator bot will require every commit in the PR to be signed with a GPG key that GitHub has verified. Defaults to <code>false</code>.</td></tr><tr><td><strong>validations</strong></td><td>List[Validation]</td><td>Custom validation rules using regexes for the PR body or title. See the Example tab for more details.</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

#### acceptable\_statuses

By default a required status check has to be in `success` or `skipped` state for the check to be considered valid. When `acceptable_statuses` are provided for a check, Aviator will modify that behavior. The possible values of the status are:

* `success`
* `pending`
* `failure`
* `cancelled`
* `timed_out`
* `skipped`
* `neutral`
* `action_required`
* `stale`
* `unknown`
* `error`
* `blocked`
* `missing`

Note that `missing` is a special status that represents that the status check has not been reported at all in GitHub by the CI provider.

#### validations

Custom validation rules let you require the PR title or body to match one or more regexes before the PR can be queued. Each entry has a `name` and a `match` object.

<table><thead><tr><th width="212">Name</th><th width="150">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>name</strong></td><td>String</td><td>A descriptive name for the validation rule. Surfaced in the failure reason when the rule does not match.</td></tr><tr><td><strong>match.type</strong></td><td>String</td><td>Which PR field to match against. One of <code>title</code> or <code>body</code>.</td></tr><tr><td><strong>match.regex</strong></td><td>String or List[String]</td><td>A single regex or a list of regexes to match against the selected field.</td></tr></tbody></table>

### Dequeue Conditions

When a queued pull request stops satisfying a precondition, Aviator normally keeps it in the queue and moves it back to `pending`, so it proceeds on its own once the condition is resolved again. Dequeue conditions change that for specific reasons: instead of waiting in the queue, the pull request is taken out of it and has to be queued again.

```yaml
merge_rules:
  labels:
    trigger: "label_name"
  dequeue_conditions:
    not_approved: true
```

<table><thead><tr><th width="249.86328125">Name</th><th width="120">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>not_approved</strong></td><td>Boolean</td><td>Determines whether Aviator removes a pull request from the queue when it no longer satisfies the approval requirements, instead of leaving it queued as <code>pending</code>. The pull request has to be re-queued once it is approved again. Defaults to <code>false</code>.</td></tr></tbody></table>

A dequeued pull request returns to the open state with the queue and ready labels removed, and Aviator posts a comment naming the reason it was removed.

This applies while the pull request is waiting in the queue. Once it has been tagged for merge — in [parallel mode](../concepts/parallel-mode/README.md), while its draft PR is building — losing approval blocks the PR as usual, so that the in-flight draft PR is reset.

For [stacked PRs](../how-to-guides/merging-stacked-prs.md), the stack is validated as a unit, so the dequeue applies to the whole stack: every other queued member (ancestors and descendants) is removed from the queue as well and gets a comment naming the member that caused it.

### Queue Modes

<table><thead><tr><th width="150">Name</th><th width="150">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>type</strong></td><td>String</td><td>Determines the mode. Options are: default, parallel, no-queue.</td></tr></tbody></table>

#### Parallel Mode

The following are only applicable if the above `merge_mode` is set to `parallel`. You can learn more about [<mark style="color:blue;">Parallel Mode here</mark>](../concepts/parallel-mode/).

```
merge_rules:  
  labels:    
    trigger: "label_name"  
  merge_mode:    
    type: "parallel" # other modes: "default", "no-queue"    
    parallel_mode:      
      use_affected_targets: false
      use_fast_forwarding: true      
      max_parallel_builds: 10
      max_parallel_paused_builds: 1      
      max_requeue_attempts: 3
      update_before_requeue: true
      stuck_pr_label: "label"      
      stuck_pr_timeout_mins: 90
      bypass_stuck_state: false
      draft_checks_started_timeout_mins: 0
      block_parallel_builds_label: "block_batch"      
      check_mergeability_to_queue: false
      wait_for_pending_github_workflows: false
      override_required_checks:
        - "check 1"
        - check_2
        # Note: both a string or a more detailed conditional check is accepted
        # for conditional_check, both skipped and success are considered passing      
        - name: conditional_check
          acceptable_statuses:
            - skipped
            - success
      batch_size: 1
      batch_max_wait_minutes: 0
      batch_wait_when_idle: false
      require_all_draft_checks_pass: false
      skip_draft_when_up_to_date: false
      use_optimistic_validation: true
      optimistic_validation_failure_depth: 2
      use_single_draft_for_stack: false
      reuse_draft_pr_on_failure: true
      use_proactive_dequeue: false
      proactive_dequeue_delay_seconds: 300
      non_destructive_skip_line: false
```

{% tabs %}
{% tab title="Attributes" %}
<table><thead><tr><th>Name</th><th width="150">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>max_parallel_builds</strong></td><td>Integer</td><td>The maximum number of builds that Aviator bot will run at any time. Defaults to no limit.</td></tr><tr><td><strong>max_topup_builds</strong></td><td>Integer</td><td>The number of extra draft PRs that may be tagged on top of <code>max_parallel_builds</code> once their builds have passed CI but are waiting to merge behind earlier PRs. When <code>0</code> (default), <code>max_parallel_builds</code> caps the total number of in-flight draft PRs, whether passed or still running. When set, <code>max_parallel_builds</code> instead caps only the draft PRs actively running CI, and Aviator tops up to keep that many builds running while allowing up to <code>max_parallel_builds + max_topup_builds</code> draft PRs open in total. Requires <code>max_parallel_builds</code> to be set.</td></tr><tr><td><strong>max_parallel_paused_builds</strong></td><td>Integer</td><td>Must be less than <code>max_parallel_builds</code>. Defaults to <code>null</code>.<br><br>The maximum number of PRs in a paused state that Aviator will create draft PRs for. If set to 0, Aviator will not create any draft PRs on paused base branches. If set to <code>null</code> there will be no specific limit for paused PRs.<br><br>The number of paused draft PRs always counts towards the cap set by <code>max_parallel_builds</code>.</td></tr><tr><td><strong>max_requeue_attempts</strong></td><td>Integer</td><td>The maximum number of times Aviator bot will requeue a CI run after failing. Note that PRs will only be requeued if the original PR CI is passing but the draft PR CI fails. Defaults to no requeuing.</td></tr><tr><td><strong>update_before_requeue</strong></td><td>Boolean</td><td>Whether to update the PR with the base branch when doing an auto-requeue. This is only applicable if <code>max_requeue_attempts</code> is set. Defaults to <code>false</code>.</td></tr><tr><td><strong>stuck_pr_label</strong></td><td>String</td><td>The label that Aviator bot will add if it determines a PR to be stuck.</td></tr><tr><td><strong>stuck_pr_timeout_mins</strong></td><td>Integer</td><td>Aviator bot will determine the PR to be stuck after the specified timeout and dequeue it. A stuck state in parallel mode is when the draft PR has passed CI but the original PR's CI is still pending. Defaults to 0, which means that Aviator will dequeue the PR immediately.</td></tr><tr><td><strong>bypass_stuck_state</strong></td><td>Boolean</td><td>If enabled, Aviator will try to bypass the stuck state and try to merge the PR in the stuck state itself. Defaults to <code>false</code></td></tr><tr><td><strong>draft_checks_started_timeout_mins</strong></td><td>Integer</td><td>If a draft (bot) PR's required checks never start (are still missing) after this many minutes, Aviator re-checks GitHub in case a webhook was missed and, if the checks are still missing, dequeues the PR. Distinct from <code>ci_timeout_mins</code>, which applies to checks that have started but stayed pending. Defaults to <code>0</code>, which disables this timeout.</td></tr><tr><td><strong>block_parallel_builds_label</strong></td><td>String</td><td>Once added to a PR, no further Draft PRs will be built on top of it until that PR is merged or dequeued.</td></tr><tr><td><strong>check_mergeability_to_queue</strong></td><td>Boolean</td><td>If enabled, Aviator bot will only queue the PR if it passes all mergeability checks. Defaults to <code>false</code>.</td></tr><tr><td><strong>wait_for_pending_github_workflows</strong></td><td>Boolean</td><td>Hold a PR out of the queue while GitHub has a workflow run for its latest commit that has not started yet. Until those runs report, GitHub treats the checks they will post as missing and declines the merge, so queueing produces a merge GitHub refuses. Useful where CI is re-triggered by events that do not change the commit, such as labelling. Learn more about <a href="../concepts/parallel-mode/pending-workflow-runs.md">pending workflow runs</a>. Defaults to <code>false</code>.</td></tr><tr><td><strong>use_affected_targets</strong></td><td>Boolean</td><td>If enabled, allows using <a href="../concepts/affected-targets/">affected targets</a> in your repo.</td></tr><tr><td><strong>use_fast_forwarding</strong></td><td>Boolean</td><td>If enabled, uses <a href="https://docs.aviator.co/mergequeue/concepts/fast-forwarding">fast forwarding</a> to merge PRs.</td></tr><tr><td><strong>override_required_checks</strong></td><td>List[Union[String, ConditionalCheck]]</td><td>Use this attribute if you would like different checks for your original PRs and draft PRs. The checks defined here will be used for the draft PRs created in Parallel mode. Supports shell wildcard (glob) patterns. Also supports other acceptable CI statuses if your repo uses conditional status checks. See the Example tab.</td></tr><tr><td><strong>batch_size</strong></td><td>Integer</td><td>The number of queued PRs batched together for a draft PR CI run. Defaults to 1.</td></tr><tr><td><strong>batch_max_wait_minutes</strong></td><td>Integer</td><td>The time to wait before creating the next batch of PRs if there are not enough queued PRs to create a full batch. Measured from when the last draft PR was created, so it only applies while a draft PR is in flight unless <code>batch_wait_when_idle</code> is set. Defaults to 0.</td></tr><tr><td><strong>batch_wait_when_idle</strong></td><td>Boolean</td><td>If enabled, <code>batch_max_wait_minutes</code> also applies when no draft PR is in flight, measured from when the oldest waiting PR was queued. A full batch or <code>skip_line</code> PR is still tagged right away, and PRs requeued by bisection skip the wait. Learn more about <a href="../concepts/parallel-mode/batching.md#waiting-on-an-idle-queue">waiting on an idle queue</a>. Defaults to <code>false</code>, which tests the first PR on an idle queue right away.</td></tr><tr><td><strong>require_all_draft_checks_pass</strong></td><td>Boolean</td><td>Determines if Aviator will enforce all checks to pass for the constructed draft PRs. If true, any single failing test will cause the draft PR to fail. These checks include the ones we receive status updates for via GitHub. This may work well if your repo has conditional checks. Requires at least one check to be present. Defaults to <code>false</code>.</td></tr><tr><td><strong>skip_draft_when_up_to_date</strong></td><td>Boolean</td><td>Skips creation of the staging draft PR to validate the CI if the original PR is already up to date and no other PR is currently queued. This is usually a good optimization to avoid running extra CI cycles. Defaults to <code>true</code>.</td></tr><tr><td><strong>use_optimistic_validation</strong></td><td>Boolean</td><td>If the CI of the top staging draft PR is still running or has failed, and any subsequent draft PR passes, then optimistically use that success result to validate the top PR as passing. Defaults to <code>false</code>.</td></tr><tr><td><strong>optimistic_validation_failure_depth</strong></td><td>Integer</td><td>Requires <code>use_optimistic_validation</code> to be <code>true</code>. If the CI of the top staging draft PR has failed, wait for subsequent draft PR CIs to also fail before dequeuing the PR. The number represents how many draft PRs do we wait to fail before dequeuing a PR. For e.g., if set to 1, it will dequeue immediately after the top staging draft PR fails, but if set to 2, it will wait for one more subsequent draft PR to fail before dequeuing the top PR. Only the next <code>max(3, optimistic_validation_failure_depth)</code> draft PRs count, and the wait ends once none of them is still running. Value should always be <code>1</code> or larger. Defaults to <code>1</code>.</td></tr><tr><td><strong>use_single_draft_for_stack</strong></td><td>Boolean</td><td>Validates a stack with one draft PR built from its top PR, instead of one draft PR per PR in the stack, while <code>merge_strategy.use_separate_commits_for_stack</code> still lands one commit per PR. Those commits don't run CI on their own, so if a merge stops partway because of a GitHub error, the base branch holds a state no CI run tested. A failure can't be traced to one PR in the stack, and blocks the whole stack. A new commit pushed to any PR in the stack while its draft PR is running also blocks the whole stack, as does building the draft PR from a top PR that doesn't include a lower PR's latest commits. Has no effect with <code>use_fast_forwarding</code>, or without <code>merge_strategy.use_separate_commits_for_stack</code> and a <code>batch_size</code> of 1, because a stack already gets one draft PR otherwise. Learn more about <a href="../how-to-guides/merging-stacked-prs.md#validating-a-stack-with-one-draft-pr">validating a stack with one draft PR</a>. Defaults to <code>false</code>.</td></tr><tr><td><strong>reuse_draft_pr_on_failure</strong></td><td>Boolean</td><td>Controls draft PR behavior after CI failures in parallel mode. When <code>true</code> (default), force-pushes changes to the same bot PR/branch to resync and retry. When <code>false</code>, closes the previous bot PR and creates a new one with a new branch. This allows starting fresh with a clean CI state after failures.</td></tr><tr><td><strong>use_proactive_dequeue</strong></td><td>Boolean</td><td>If enabled, Aviator will proactively dequeue PRs from the middle of the queue when CI results indicate the batch introduced a failure. This is determined by checking if all dependent draft PRs have no failing CI while the current draft PR has at least one failing required check. Learn more about <a href="../concepts/parallel-mode/proactive-dequeue.md">proactive dequeue</a>. Defaults to <code>false</code>.</td></tr><tr><td><strong>proactive_dequeue_delay_seconds</strong></td><td>Integer</td><td>Number of seconds to wait after a draft PR CI failure is detected before proactively dequeuing. This delay helps avoid false positives from transient or flaky test failures. Only applicable when <code>use_proactive_dequeue</code> is <code>true</code>. Defaults to <code>0</code> (no delay).</td></tr><tr><td><strong>non_destructive_skip_line</strong></td><td>Boolean</td><td>If enabled, <code>skip_line</code> PRs no longer reset the queue. Draft PRs that are already running finish CI and merge as normal, and <code>skip_line</code> PRs are picked ahead of all other queued PRs for the next draft PR. <code>skip_line</code> PRs also respect <code>max_parallel_builds</code> and wait for capacity instead of exceeding it. Learn more about <a href="../concepts/priority-merges/#priority-without-resetting-the-queue">priority without resetting the queue</a>. Defaults to <code>false</code>.</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

#### Parallel Bisection

When a batch of draft PRs fails CI in parallel mode, bisection narrows down which PR introduced the failure by splitting the batch and re-running the pieces. These settings, also nested under `parallel_mode`, control that behavior. They only apply when `merge_mode.type` is set to `parallel`.

```yaml
merge_rules:
  labels:
    trigger: "label_name"
  merge_mode:
    type: "parallel"
    parallel_mode:
      use_parallel_bisection: true
      max_parallel_bisected_builds: 5
      max_bisection_attempts: 3
      max_bisected_batch_size: 4
      block_batch_on_checks:
        - "integration/*"
```

{% tabs %}
{% tab title="Attributes" %}
<table><thead><tr><th width="260">Name</th><th width="120">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>use_parallel_bisection</strong></td><td>Boolean</td><td>If enabled, bisected batches are run in parallel to identify the culprit PR and requeue all the clean PRs. Defaults to <code>null</code> (disabled).</td></tr><tr><td><strong>max_parallel_bisected_builds</strong></td><td>Integer</td><td>A separate quota for bisected builds. When set, bisected builds run in parallel and do not consume the quota for regular builds (<code>max_parallel_builds</code>). Defaults to <code>null</code>.</td></tr><tr><td><strong>max_bisection_attempts</strong></td><td>Integer</td><td>If set, a PR is marked as failed after being bisected this many times. Otherwise, the PR is only marked as failed once it runs alone in a bisected batch of size 1. Defaults to <code>null</code>.</td></tr><tr><td><strong>max_bisected_batch_size</strong></td><td>Integer</td><td>The maximum number of PRs in a bisected batch. If not set, each batch is split into two. Defaults to <code>null</code>.</td></tr><tr><td><strong>block_batch_on_checks</strong></td><td>List[String]</td><td>Required checks whose failure blocks every PR in the batch instead of bisecting it. Use this for checks whose failures can't be pinned on a single PR, where bisecting only re-runs the same failure. Applies to batches of two or more PRs; failures on other checks still bisect. When <code>use_proactive_dequeue</code> is enabled, a listed check that is also in <code>flaky_retry.retriable_checks</code> does not block a batch dequeued from the middle of the queue. Supports shell wildcard (glob) patterns. Defaults to <code>null</code>.</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

### Auto Update

```
merge_rules:  
  labels:    
    trigger: "label_name"  
  auto_update:    
    enabled: true    
    label: "auto_update"    
    max_runs_for_update: 10
```

{% tabs %}
{% tab title="Attributes" %}
<table><thead><tr><th width="237.94339622641508">Name</th><th width="150">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>enabled</strong></td><td>Boolean</td><td>If enabled, Aviator bot will keep your branches up to date with the main branch. Defaults to <code>false</code>.</td></tr><tr><td><strong>label</strong></td><td>String</td><td>Aviator bot will only keep branches with this label up to date with the main branch. Leave empty to auto merge without a label. If no label is provided and <code>auto_update</code> is enabled, by default the Aviator bot will update all PRs.</td></tr><tr><td><strong>max_runs_for_update</strong></td><td>Integer</td><td>The maximum number of times Aviator bot will update your branch. Defaults to no limit.</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

### Merge Commit

```
merge_rules:
  labels:
    trigger: "label_name"
  merge_commit:
    use_title_and_body: true
    cut_body_before: "----"
    cut_body_after: "+++"
    strip_html_comments: false
    include_coauthors: true
    apply_title_regexes:
      - pattern: "AVTR-"
        replace: "AVTR_"
        applies_to: "both"
      - pattern: "MQ-BOT"
        replace: "MQ BOT"
        applies_to: "merge_commit"
      - pattern: '^\[(WIP|Draft)\]\s*'
        replace: ""
        match_type: "regex"
      - pattern: '(\w+)-(\d+)'
        replace: '[\1-\2]'
        match_type: "regex"
```

{% tabs %}
{% tab title="Attributes" %}
<table><thead><tr><th width="226.5463019353641">Name</th><th width="150">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>use_title_and_body</strong></td><td>Boolean</td><td>Determines whether Aviator bot will replace default commit messages offered by GitHub. Defaults to <code>true</code>.</td></tr><tr><td><strong>cut_body_before</strong></td><td>String</td><td>A marker string to cut the PR body description. The commit message will contain the PR body after this marker. Leave empty for no cropping.</td></tr><tr><td><strong>cut_body_after</strong></td><td>String</td><td>A marker string to cut the PR body description. The commit message will contain the PR body before this marker. Leave empty for no cropping.</td></tr><tr><td><strong>strip_html_comments</strong></td><td>Boolean</td><td>Strip out the hidden HTML comments from the commit message when merging the PR. Defaults to <code>false</code>.</td></tr><tr><td><strong>include_coauthors</strong></td><td>Boolean</td><td>Include coauthors (if any) in the commit message when merging the PR. Defaults to <code>false</code>.</td></tr><tr><td><strong>apply_title_regexes</strong></td><td>List[ReplacePattern]</td><td>Contains the strings <code>pattern</code> and <code>replace</code> to indicate what pattern to replace in the PR title, plus an optional <code>applies_to</code> that controls where the regex is applied. <code>applies_to</code> accepts <code>both</code> (default), <code>draft_pr</code> (only the bot/draft PR title in parallel mode), or <code>merge_commit</code> (only the merge commit title). Configs without <code>applies_to</code> behave as <code>both</code>. An optional <code>match_type</code> controls how <code>pattern</code> is matched: <code>string</code> (default) replaces literal occurrences of <code>pattern</code>, while <code>regex</code> treats <code>pattern</code> as a regular expression and <code>replace</code> as a substitution template that can reference capture groups (e.g. <code>\1</code>). Quote regex patterns with single quotes in YAML so backslashes are preserved. Invalid regex rules are rejected when the configuration is saved. See the configuration example above for more details.</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

### Merge Strategy

| Name                                          | Type    | Description                                                                                                                                                                                                                                                                          |
| --------------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **name**                                      | String  | Defines the merge strategy to use, the options are "squash", "merge", and "rebase". See the [GitHub docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github) for more info.   |
| **use\_separate\_commits\_for\_stack**        | Boolean | <p>If enabled, uses independent commits for stacked PRs. This requires setting up</p><p>Rulesets in GitHub and allow Aviator to bypass branch protection rules. Otherwise GitHub blocks commits from merging without approval and CI completion. In parallel mode with a <code>batch_size</code> of 1, each PR in a stack gets its own draft PR unless <code>parallel_mode.use_single_draft_for_stack</code> is enabled. Defaults to <code>false</code>.</p> |
| **update\_pr\_commits\_before\_stack\_merge** | Boolean | If enabled, force updates the commits in the branch of each stacked PR right before merging the PR, so that the PR can be marked as merged instead of closed. This requires `use_separate_commits_for_stack` config to be enabled. Defaults to `false`.                              |

#### Override Labels

You can specify overrides to the above merge strategy using GitHub Labels. When a PR is flagged with these labels along with the trigger label, Aviator bot will merge the PR using this strategy instead of the default strategy. Leave empty for no overrides.

```
merge_rules:
  labels:
    trigger: "label_name"
  merge_strategy:
    name: "squash"
    override_labels:
      squash: "mq-squash"
      merge: "mq-merge-commit"
      rebase: "mq-rebase"
    use_separate_commits_for_stack: true
    update_pr_commits_before_stack_merge: true
```

{% tabs %}
{% tab title="Attributes" %}
<table><thead><tr><th width="150">Name</th><th width="150">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>squash</strong></td><td>String</td><td>If marked with this label, the PR will be squashed and merged.</td></tr><tr><td><strong>merge</strong></td><td>String</td><td>If marked with this label, the PR will be merged using a merge commit.</td></tr><tr><td><strong>rebase</strong></td><td>String</td><td>If marked with this label, the PR will be rebased and merged.</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

### Status Comment

Aviator posts a status comment on every open pull request by default. Aviator automatically updates the status comment whenever the pull request is updated.

Custom messages can be specified (`open_message`, `queued_message`, and `blocked_message`) to add information specific to your organization or repository (such as common troubleshooting steps).

```yaml
merge_rules:
  # Configuration for the Aviator status comment.
  # Optional (defaults to publish: "always" with no custom messages).
  status_comment:
    # When to publish the Aviator status comment.
    # Optional. Valid values are "always", "ready", "queued", or "never".
    # Default value is "always".
    #   - "always": Post the status comment whenever the pull request is opened.
    #   - "ready": Publish the status comment when the pull request is ready for review.
    #   - "queued": Post the status comment when the pull request is queued.
    #   - "never": Disable the status comment.
    publish: "always"
    
    # A message to include in the status comment if the pull request is in the
    # open state. Supports markdown.
    # Optional.
    open_message: "..."
    
    # A message to include in the status comment if the pull request is in the
    # queued state. Supports markdown.
    # Optional.
    queued_message: "..."
    
    # A message to include in the Aviator status comment when the
    # pull request is blocked. The same message is also posted in the GitHub
    # comment associated with the failed reason. Supports markdown.
    # Optional.
    blocked_message: "..."
```

{% tabs %}
{% tab title="Attributes" %}
| Name                 | Type   | Description                                                                                              |
| -------------------- | ------ | -------------------------------------------------------------------------------------------------------- |
| **publish**          | String | One of `always`, `ready`, `queued`, or `never`. Defaults to `always`.                                    |
| **open\_message**    | String | An optional message to include in the Aviator status comment when the pull request is open (not queued). |
| **queued\_message**  | String | An optional message to include in the Aviator status comment when the pull request is queued.            |
| **blocked\_message** | String | An optional message to include in the Aviator status comment when the pull request is blocked.           |
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Pull requests that are part of a stack always get a status comment when they are opened, since the comment carries the stack information. `publish` does not apply to them.
{% endhint %}

### Blocked queue sources

There are multiple sources that can trigger a queue action for a pull request. These properties let you block specific sources from enqueuing a PR.

```yaml
merge_rules:
  blocked_queue_sources:
    - label
    - slash_command
    - graphql_api
    - rest_api
    - chrome_extension
    - pilot
```

<table><thead><tr><th width="249.86328125">Name</th><th>Description</th></tr></thead><tbody><tr><td><strong>label</strong></td><td>Disables all the trigger label, including <code>skip_line</code></td></tr><tr><td><strong>slash_command</strong></td><td>Disables enqueuing using <code>/aviator merge</code></td></tr><tr><td><strong>graphql_api</strong></td><td>Disables enqueuing using <a href="../../api/reference/graphql.md">GraphQL</a>. Also disables enqueuing from the web app</td></tr><tr><td><strong>rest_api</strong></td><td>Disables enqueuing using the <a href="../../api/reference/json-api.md">REST API</a></td></tr><tr><td><strong>chrome_extension</strong></td><td>Disables enqueuing from <a href="../aviator-chrome-extension.md">Chrome extension</a></td></tr><tr><td><strong>pilot</strong></td><td>Disables enqueuing using <a href="../../pilot-automated-actions.md">Pilot actions</a></td></tr></tbody></table>

### Skip blocked label

By default, when a pull request fails to merge, Aviator applies the `blocked` label (configured via `labels.merge_failed`) to the PR. To re-queue the PR, the author must remove the `blocked` label and then re-trigger the queue. Enable `skip_blocked_label` if you prefer to keep the PR in the open state on a merge failure and skip the `blocked` label workflow entirely.

```yaml
merge_rules:
  skip_blocked_label: true
```

<table><thead><tr><th width="249.86328125">Name</th><th width="120">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>skip_blocked_label</strong></td><td>Boolean</td><td>When enabled, Aviator will not add the <code>blocked</code> label to a PR when it fails to merge. The PR is left in the open state (with queue and ready labels removed) and the author is instructed to re-queue the PR to retry. Aviator will still post a GitHub comment describing the reason for the failure, and the PR's status is still recorded as <code>blocked</code> in the Aviator audit trail. Defaults to <code>false</code>.</td></tr></tbody></table>

### Final gates

Final gates run a GitHub Actions workflow as the last step before a PR is merged, once it reaches the top of the queue and all required checks have passed. See [Final Gates](../concepts/final-gates.md) for the full behavior. Requires [parallel mode](../concepts/parallel-mode/README.md).

```yaml
merge_rules:
  final_gates:
    - workflow: run-migration.yml
      timeout_mins: 10
      label: has-migration
```

<table><thead><tr><th width="249.86328125">Name</th><th width="120">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>workflow</strong></td><td>String</td><td>Required. Filename of the workflow under <code>.github/workflows/</code>. Either <code>run-migration.yml</code> or <code>.github/workflows/run-migration.yml</code> is accepted; nested paths are not. The workflow must declare <code>workflow_dispatch</code> as a trigger.</td></tr><tr><td><strong>timeout_mins</strong></td><td>Integer</td><td>Required. How long to wait for the workflow run before treating the gate as failed. Valid range: <code>1</code> to <code>60</code>.</td></tr><tr><td><strong>label</strong></td><td>String</td><td>Optional. Only run this gate when a PR being merged carries this GitHub label. With batching, the gate applies if any PR in the batch carries the label. Matched case-insensitively. When omitted, the gate runs for every merge.</td></tr></tbody></table>

Multiple gates run sequentially in the order listed.

### Flaky retry

Investigate a failing check on a draft PR before resetting the queue, and rerun the check when the failure looks transient. See [Retrying flaky failures in the queue](../concepts/flaky-test-management.md) for the behavior and [How to retry flaky failures in the queue](../how-to-guides/configure-flaky-test-management.md) for the rollout. Beta, off by default, and requires [parallel mode](../concepts/parallel-mode/README.md).

```yaml
merge_rules:
  flaky_retry:
    enabled: true
    shadow_mode: false
    context: |
      All CI runs on self-hosted runners that are occasionally evicted
      mid-build. Runner disconnects are always infrastructure.
    retriable_checks:
      - name: "e2e-*"
        context_file: ".aviator/mergequeue/flake/e2e.md"
      - name: "integration-tests"
    rerun_through_webhook: true
```

<table><thead><tr><th width="249.86328125">Name</th><th width="120">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>enabled</strong></td><td>Boolean</td><td>When enabled, Aviator investigates a draft PR CI failure before resetting the queue. A failure classified as unrelated to the change lets the queue spend more look-ahead instead of dequeuing the PR, and the failed check is rerun. Defaults to <code>false</code>.</td></tr><tr><td><strong>shadow_mode</strong></td><td>Boolean</td><td>Investigate and record verdicts without acting on them, so they can be reviewed before they are trusted. No failure is exonerated and no check is rerun, so PRs are dequeued exactly as they are with the feature off. Aviator still comments on the draft PR when a verdict would have changed a queue decision. Note that failure handling is still held while a verdict is reached — up to two minutes — so a batch is dequeued slightly later than with the feature off entirely. Defaults to <code>false</code>.</td></tr><tr><td><strong>retriable_checks</strong></td><td>List[String or Object]</td><td>The checks eligible for investigation. A failure of a check not listed here always follows the existing dequeue behavior. Glob patterns are supported. Each entry is either the check name as a bare string, or an object with <code>name</code> plus its own <code>context</code> or <code>context_file</code>. Defaults to an empty list, which investigates nothing.</td></tr><tr><td><strong>context</strong></td><td>String</td><td>Free-form prose about how CI in this repository typically flakes, used when classifying a failure. Applies to every retriable check, <em>in addition to</em> any per-check context rather than as a fallback for it. Mutually exclusive with <code>context_file</code>.</td></tr><tr><td><strong>context_file</strong></td><td>String</td><td>Path to a Markdown file in the repository holding that prose instead. Must be under <code>.aviator/mergequeue/flake/</code> and end in <code>.md</code>. Synced from your default branch. Mutually exclusive with <code>context</code>.</td></tr><tr><td><strong>rerun_through_webhook</strong></td><td>Boolean</td><td>Rerun a check judged flaky through the account's flaky check rerun webhook (the <strong>Webhook URL</strong> under <strong>Flaky check reruns</strong> in Settings &gt; Integrations &gt; Webhooks), for checks that are not GitHub Actions jobs, such as Jenkins. Aviator POSTs a signed <code>rerun_check</code> request, and a <code>2xx</code> response within 30 seconds means the rerun started. Requires an account webhook secret. See <a href="../../flaky-tests/non-actions-ci.md#rerunning-checks-through-a-webhook">Rerunning checks through a webhook</a>. Defaults to <code>false</code>.</td></tr><tr><td><strong>rerun_start_timeout_seconds</strong></td><td>Integer</td><td>How long a rerun your CI accepted may take to report a pending status to GitHub. Raise it when your CI takes longer to start a rerun. Defaults to <code>60</code>.</td></tr></tbody></table>

Each entry in `retriable_checks` accepts:

<table><thead><tr><th width="249.86328125">Name</th><th width="120">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>name</strong></td><td>String</td><td>Required. The check name as it appears on the pull request. Glob patterns are supported (for example <code>e2e-*</code>). For GitHub Actions this is the job name; for Buildkite it is typically <code>buildkite/&#x3C;pipeline>/&#x3C;step-key></code>.</td></tr><tr><td><strong>context</strong></td><td>String</td><td>Free-form prose about how this specific check typically flakes, and which of its failure modes are always genuine. Mutually exclusive with <code>context_file</code>.</td></tr><tr><td><strong>context_file</strong></td><td>String</td><td>Path to a Markdown file holding that prose, under <code>.aviator/mergequeue/flake/</code>. Mutually exclusive with <code>context</code>.</td></tr></tbody></table>

### Other

```
merge_rules:
  labels:
    trigger: "label_name"
  update_latest: true
  delete_branch: false
  use_rebase: false
  publish_status_check: "ready"
  enable_comments: true
  ci_timeout_mins: 60
  base_branches:
    - master
    - /release-*/
  command_restrictions:
    - commands:
        - skip_line
        - skip_validation
      allowed_actors:
        - "@username"
        - "@org/team-name"
```

{% tabs %}
{% tab title="Attributes" %}
<table><thead><tr><th width="251.8637200736648">Name</th><th width="132">Type</th><th>Description</th></tr></thead><tbody><tr><td><strong>update_latest</strong></td><td>Boolean</td><td>Determines whether Aviator bot will merge the latest base branch into the current branch of your PR before verifying the CI statuses. This is only compatible with the <code>default</code> and <code>no-queue</code> merge modes. Defaults to <code>true</code>.</td></tr><tr><td><strong>delete_branch</strong></td><td>Boolean</td><td>Determines whether Aviator bot will delete the branch after merging. Defaults to <code>false</code>.</td></tr><tr><td><strong>use_rebase</strong></td><td>Boolean</td><td>Determines if Aviator bot will use rebase to update PRs. This feature is only available in the Pro plan. Please note that you also need to enable <code>update_latest</code> for rebase to work. Defaults to <code>false</code>.</td></tr><tr><td><strong>publish_status_check</strong></td><td>Boolean or String</td><td>Determines if Aviator bot will publish a status check back on the PR. This status check represents the current state of PR in the Aviator queue.<br><br>Possible values:<br><code>always</code>: Post the status check whenever the pull request is opened.<br><code>ready</code>: Publish the status check when the pull request is ready for review.<br><code>queued</code>: Post the status check when the pull request is queued.<br><code>never</code>: Disable the status check.<br><br>For backward compatibility this value also supports boolean.<br><code>true</code> same as <code>ready</code><br><code>false</code> same as <code>never</code><br><br>Defaults to <code>ready</code></td></tr><tr><td><strong>enable_comments</strong></td><td>Boolean</td><td>Determines if Aviator bot can add comments on the PR to describe the actions performed on the PR by the bot. Aviator bot comments include information such as failure reasons and the position of the PR in the queue. Defaults to <code>true</code>.</td></tr><tr><td><strong>ci_timeout_mins</strong></td><td>Integer</td><td>The time before we determine that the CI has timed out. Defaults to 0 that is equivalent to no time out.</td></tr><tr><td><strong>base_branches</strong></td><td>List[String]</td><td>These branches are the ones that Aviator will monitor as valid branches to merge into. Defaults to your repository default branch as configured on GitHub. Regexes are allowed.</td></tr><tr><td><strong>require_all_checks_pass</strong></td><td>Boolean</td><td>Determines if Aviator will enforce all checks to pass. If true, any single failing test will cause the PR to fail. These checks include the ones we receive status updates for via GitHub. This may work well if your repo has conditional checks. Requires at least one check to be present. Defaults to <code>false</code>.</td></tr><tr><td><strong>require_skip_line_reason</strong></td><td>Boolean</td><td>If enabled, a reason is required when marking a PR as skip line. Defaults to false.<br>Provide a reason via Aviator slash command as a GitHub comment:<br><code>/aviator merge --skip-line=&#x3C;insert reason for skipping></code></td></tr><tr><td><strong>command_restrictions</strong></td><td>List[Object]</td><td>Per-command allowlists controlling which GitHub users or teams may run privileged queue commands. Each entry has <code>commands</code> (one or more of <code>skip_line</code>, <code>skip_validation</code>, and <code>dequeue</code>) and <code>allowed_actors</code> (a list of <code>@username</code> or <code>@org/team-name</code> entries). A command with no matching restriction is unrestricted. Enforced across slash commands and the REST and GraphQL APIs.</td></tr><tr><td><strong>auto_detect_stacks</strong></td><td>Boolean</td><td>If enabled, Aviator will automatically detect stacked PRs, this could be useful if you are using a thirdparty tool to stack PRs. This is not needed when using Aviator CLI. Defaults to <code>false</code>. Apply the built-in <code>av-ignore-stack</code> label to a PR to exclude it from automatic stack detection.</td></tr></tbody></table>
{% endtab %}
{% endtabs %}
