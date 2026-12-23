---
description: What aviator init installs in your coding agent, who it covers, and how to remove it.
---

# Set up agent hooks

Intent is easiest to capture while the reasoning behind a change is still in the agent's context. Once the PR is open and the session has moved on, it has to be reconstructed from the diff — which is exactly what a review needs and the diff doesn't carry.

`aviator init` sets up your coding agents to capture that intent as you open a pull request. It installs three hooks: a standing instruction at the start of every session, a reminder when the agent opens a PR, and a check-in after each commit or push, which also points the agent at a PR's review when it pulls one up to look at.

### Prerequisites

* The [Aviator CLI](cli.md)
* Credentials: `aviator init` signs you in, or set an API token as `AVIATOR_API_TOKEN` or in `~/.config/aviator/config.yaml` — see [Authentication](cli.md#authentication)
* A supported agent — Claude Code, Codex, or Cursor

### Run init

```bash
aviator init
```

This sets up your own agents, in every repository on this machine. It asks which agents to cover, opens your browser if you need to sign in, then writes the hook configuration. Re-run it any time to add an agent or reconcile existing config. It's idempotent, and reports whether each hook was added, updated, or already in place.

To set up a repository for your whole team, run `aviator init --scope team` from inside it.

#### Who the setup covers

`--scope` decides where the configuration lands.

| `--scope`        | Where the hook is written                                                  | Who it covers                                              |
| ---------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `self` (default) | Your own agent config: `~/.claude/settings.json`, `~/.codex/hooks.json`, `~/.cursor/hooks.json` | You, in every repository on this machine |
| `team`           | `.claude/settings.json`, `.codex/hooks.json` or `.cursor/hooks.json` in the repository | Everyone who works on this repo, once you commit the files |
| `local`          | `.claude/settings.local.json` in the repository. Claude Code only.         | You, in this repository only                               |

Use `team` to roll Aviator out to a team. Committing the files is what shares it. Use `self` to get the hooks without adding anything to any repository, in every repo you work in on this machine. Use `local` to try it in one repo without committing anything. Don't commit `.claude/settings.local.json`. Codex and Cursor have no per-user repo config, so `local` skips them. If both you and a repository have the hooks, each reminder still arrives once. If you've set `CLAUDE_CONFIG_DIR` or `CODEX_HOME`, the CLI honors them.

#### Which agents to cover

Pick the agents your team actually uses. A `team` setup preselects all supported agents, since it can't detect what your teammates run. `self` and `local` preselect the ones it finds on this machine.

Everyone the setup covers needs the CLI installed and their own credentials (a sign-in or a personal API token).

### What the hooks do

`init` adds three hook entries per agent, each calling back into the CLI.

**`SessionStart`** runs `aviator hooks session-start`. It gives the agent a standing instruction: this repository uses Aviator Verify, capture the change's intent and acceptance criteria with `/verify-submit` before opening a pull request. In a repository without Aviator hooks of its own, it says the repository may not be on Aviator, and has the agent check before opening a pull request and skip the review if it isn't. This is the one doing the real work — session start is the only point that reaches the agent reliably ahead of a PR. If the Aviator plugin isn't installed, the instruction says how to install it in that agent, and until then to run `aviator skill verify-submit`, which fetches the skill for the agent to follow. If no Aviator credentials are found, it tells the agent to ask you to run `aviator login`.

**`PreToolUse`** runs `aviator hooks pre-tool-use`. It watches for PR-opening calls — `gh pr create`, `av pr`, `gt submit`, and the GitHub MCP server's `create_pull_request` tool — and injects a reminder when it sees one. Treat it as a backstop rather than a gate: Claude and Codex deliver this context alongside the tool result, so the agent usually reads it just after the PR command has run. Every other tool call passes through untouched.

**`PostToolUse`** runs `aviator hooks post-tool-use`. After a shell command that commits or pushes, it reminds the agent to look up the branch's review with `aviator sessions` and keep its criteria in line with the code, or to run `/verify-submit` before opening a PR if there's no review yet. After a command that pulls up a PR to review (`gh pr checkout`, `gh pr diff`, `gh pr review`, `av adopt --remote`, `gt get`), it points the agent at that PR's review and the [`verify-review`](../reviewing/reviewing-with-your-agent.md) skill.

Each reminder also tells an agent without the plugin to get the skill it names with [`aviator skill`](cli.md#aviator-skill).

The hooks only inject text. None of them submits anything or blocks a tool call. `/verify-submit` is what reads the change, drafts the intent and acceptance criteria with you, and calls [`aviator verify`](cli.md#aviator-verify).

### Codex needs one extra step

Codex won't fire a hook it hasn't been told to trust. After running `aviator init`, run `/hooks` inside Codex and trust the Aviator hook. Until you do, the configuration is in place but nothing fires. See [Codex](../agents/codex.md).

### Setup for each agent

[Claude Code](../agents/claude-code.md), [Codex](../agents/codex.md) and [Cursor](../agents/cursor.md) each have a page with the `init` command to run, what's different in that agent, and how to add the optional Aviator plugin.

### Non-interactive use

For provisioning scripts, machine images, and other places where nobody is there to answer the agent prompt, pass the answers as flags:

```bash
aviator init --scope team --agents claude,codex --yes
```

| Flag       | Description                                                                                         |
| ---------- | ----------------------------------------------------------------------------------------------------- |
| `--scope`  | `self` (the default), `team`, or `local`.                                                           |
| `--agents` | Comma-separated agent ids (`claude`, `codex`, `cursor`). Defaults to all supported agents for `team`, and the ones detected on this machine otherwise. |
| `--yes`    | Skip the questions. In a terminal, it still opens your browser if you need to sign in. Without one, it never does.                                                                                   |

### Removing the hooks

```bash
aviator hooks uninstall
```

This clears all three scopes by default, since `self` and `local` config are easy to forget. Narrow it with `--scope team`, `--scope self`, or `--scope local`.

Uninstall removes only Aviator's own hook entries. Other hooks, and every other key in the settings file, are left alone.

### See also

* [Aviator CLI](cli.md) — install, authentication, and the full command surface
* [Writing effective acceptance criteria](../../verify/how-to-guides/writing-effective-acceptance-criteria.md)
* [Your first review](../your-first-review.md)
