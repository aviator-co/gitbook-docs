---
description: Group tests by suite or team, each with its own owners, quarantine and monitors.
---

# Collections

A collection is a named group of tests, usually one suite or the tests one team owns. Each collection can have its own owners, its own auto-quarantine setting and its own monitors. Tests outside every collection use the repository's settings.

```yaml
flaky_tests:
  enabled: true
  collections:
    - key: payments
      owners: ['@acme/payments']
      match:
        paths: ['services/payments/**', '!services/payments/vendor/**']
    - key: e2e
      owners: ['@acme/qa']
      match:
        classnames: ['e2e.*', 'tests.e2e.*']
      quarantine:
        auto: false
```

## Which collection a test belongs to

Collections are checked in the order they're listed, and **the first match wins**. A test matches a collection when any of its patterns match:

* `paths` match the test's file, as gitignore-style patterns. `!` excludes. Only reports with a `file` attribute have one: pytest's default report doesn't, so match pytest tests by classname.
* `classnames` match the JUnit classname, with shell wildcards such as `e2e.*`.

Put narrow collections before broad ones. A test that matches none uses the repository's settings.

Membership is read from the current config, so moving a pattern moves existing tests too, history included. On the **Flaky tests** page, filter by collection to see one team's tests.

## Owners

`owners` lists GitHub teams as `@org/team-name`. Members of those teams can change a test's quarantine setting between **Auto** and **Never**. Maintainers can also choose **Always**. Every change is recorded on the test's history and in the audit log.

## Per-collection settings

| Field | What it changes |
| --- | --- |
| `quarantine.auto` | Overrides `flaky_tests.quarantine.auto` for these tests. `false` means nothing in the collection is quarantined unless someone sets a test to **Always**. |
| `monitors` | Replaces the repository's monitors for these tests, defaults included. A list without a `consecutive_failures` monitor never marks these tests broken. See [How tests are marked flaky](how-tests-are-marked-flaky.md#monitors). |

Shadow mode, key normalization and the mass-failure limits apply to the whole repository and can't be set per collection.
