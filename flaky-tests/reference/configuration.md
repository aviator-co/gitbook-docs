---
description: Every field of the flaky_tests block in the Aviator config.
---

# flaky\_tests configuration

`flaky_tests` sits at the top level of the Aviator config, next to `merge_rules`. For a recommended starting point, see [Best practices](../best-practices.md).

```yaml
flaky_tests:
  enabled: true
  key_normalization: []
  quarantine:
    shadow_mode: true
    auto: true
  mass_failure:
    min_failures: 50
    min_failed_pct: 30
  monitors: []          # unset: Aviator's defaults
  collections: []
```

## Top level

| Field | Default | |
| --- | --- | --- |
| `enabled` | `false` | Track each test from uploaded JUnit reports, detect flaky tests and quarantine them. |
| `key_normalization` | `[]` | Up to 10 regexes, each replaced with `*` in test names before identifying a test, so values like timestamps don't make a new test each run. Editing it starts the renamed tests over, without their history or quarantine settings. |
| `quarantine` | | See below. |
| `mass_failure` | | See below. |
| `monitors` | Aviator's defaults | How a test becomes flaky or broken. A list replaces the defaults entirely. See [Monitors](../how-tests-are-marked-flaky.md#monitors). |
| `collections` | `[]` | See below. |

## `quarantine`

| Field | Default | |
| --- | --- | --- |
| `shadow_mode` | `true` | Record what would be quarantined without changing any build. Set to `false` to let `aviator-ci --quarantine` pass builds. |
| `auto` | `true` | Quarantine flaky tests without anyone choosing it. Broken tests are never quarantined automatically. |

## `mass_failure`

| Field | Default | |
| --- | --- | --- |
| `min_failures` | `50` | A run with at least this many failed tests quarantines none of them. With `min_failed_pct`, it's also left out of flaky detection. |
| `min_failed_pct` | `30` | The share of a run's tests that must fail, together with `min_failures`, for the run to be left out of flaky detection. |

## `monitors[]`

| Field | Default | |
| --- | --- | --- |
| `key` | | Unique name, lowercase letters, digits, `_` and `-`. Renaming it starts the monitor over. |
| `type` | | `pass_on_retry`, `failure_rate`, `failure_count`, `consecutive_failures` or `agent_verdict`. |
| `effect` | `flaky` | `flaky`, `broken`, or `label` to record the monitor without changing the status. |
| `recovery_days` | `14` | `pass_on_retry`, `agent_verdict` and `consecutive_failures`: days without new evidence before it resolves. |
| `window_days` | `7` | `failure_rate` and `failure_count`: days of default-branch history counted. |
| `activate_pct` | | `failure_rate`, required: activate at or above this failure rate. |
| `resolve_pct` | | `failure_rate`, required: resolve below this rate. Lower than `activate_pct`. |
| `min_runs` | `20` | `failure_rate`: runs needed in the window before the rate counts. |
| `failures` | | `failure_count`: failures needed in the window. `consecutive_failures`: failed runs needed in a row. Required for both. |

## `collections[]`

| Field | | |
| --- | --- | --- |
| `key` | required | Unique name, lowercase letters, digits, `_` and `-`. |
| `owners` | | GitHub teams, as `@org/team-name`, who may set their tests to **Auto** or **Never**. |
| `match.paths` | | gitignore-style patterns for the test's file. `!` excludes. |
| `match.classnames` | | Shell wildcard patterns for the JUnit classname. |
| `quarantine.auto` | | Overrides `flaky_tests.quarantine.auto` for these tests. |
| `monitors` | | Replaces the repository's monitors for these tests, defaults included. |

A collection needs at least one `paths` or `classnames` pattern. Collections are checked in order and the first match wins. See [Collections](../collections.md).
