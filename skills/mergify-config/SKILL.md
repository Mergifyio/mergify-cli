---
name: mergify-config
description: Use Mergify config commands to validate configuration files, simulate Mergify actions, and write Mergify configuration. ALWAYS use this skill when validating, writing, editing, or simulating Mergify config. Triggers on config validate, config simulate, mergify configuration, mergify.yml, .mergify.yml, Mergify merge queue config, pull_request_rules, Workflow Automation, queue_rules, Mergify conditions, conflict_resolvers, automatic merge conflict resolution.
---

# Mergify Configuration Management

## Overview

The `mergify config` command group provides tools for validating Mergify configuration files against the official schema and simulating what Mergify would do on a specific pull request using a local configuration file.

## Commands

```bash
mergify config validate                              # Validate the configuration file
mergify config simulate PULL_REQUEST_URL             # Simulate actions on a PR
```

## Configuration File Detection

Mergify CLI auto-detects the configuration file from standard locations, in
this order — the first one that exists wins:
- `.mergify.yml`, then `.mergify.yaml`
- `.mergify/config.yml`, then `.mergify/config.yaml`
- `.github/mergify.yml`, then `.github/mergify.yaml`

Both extensions are read at every location, and `.yml` wins when a location
carries both. A repository holding more than one configuration file gets a
warning on stderr naming the file in use and the ones ignored — the engine
applies the same order, so the CLI reads whatever production reads.

Override with `--config-file` / `-f`:
```bash
mergify config -f path/to/config.yml validate
```

## Validating Configuration (`validate`)

Validates the Mergify configuration file against the official JSON schema fetched from `https://docs.mergify.com/mergify-configuration-schema.json`.

```bash
# Validate auto-detected config file
mergify config validate

# Validate a specific file
mergify config -f .mergify.yml validate
```

**Output:**
- If valid: prints a success message and exits with code 0
- If invalid: prints the number of errors and each error's path and message, then exits with code 1

**Use in CI:**
```yaml
- name: Validate Mergify config
  run: mergify config validate
```

## Simulating Actions (`simulate`)

Simulates what Mergify would do on a specific pull request using the local configuration file. This lets you test configuration changes before committing them.

```bash
mergify config simulate https://github.com/owner/repo/pull/123
```

**Required arguments:**
- `PULL_REQUEST_URL` -- Full GitHub URL of the pull request to simulate against

**Options:**
- `--token` / `-t` (env: `MERGIFY_TOKEN`) -- Mergify credential. Falls back to the credential `mergify auth login` stored (your user runs it, see [below](#when-a-command-says-there-is-no-mergify-credential)). The CLI no longer falls back to `GITHUB_TOKEN` or `gh auth token`.
- `--api-url` / `-u` (env: `MERGIFY_API_URL`) -- Mergify API URL (default: `https://api.mergify.com`)

**Output:** Shows a title and detailed Markdown summary of what actions Mergify would take on the PR with the local configuration.

## Writing and Editing Configuration

When helping a user write, edit, or understand a Mergify configuration file,
**always fetch the relevant documentation pages first**. Do not rely on
memorized knowledge -- the configuration format, available actions, and
conditions syntax evolve over time.

### Documentation index

Fetch `https://docs.mergify.com/llms.txt` to get the full documentation index
with all available pages and their descriptions.

### Key reference pages

Fetch the pages relevant to the user's request before writing any configuration:

| Topic | URL |
|-------|-----|
| File format and structure | `https://docs.mergify.com/configuration/file-format` |
| Conditions syntax and attributes | `https://docs.mergify.com/configuration/conditions` |
| Data types (duration, templates) | `https://docs.mergify.com/configuration/data-types` |
| Configuration sharing and reuse | `https://docs.mergify.com/configuration/sharing` |
| Merge queue rules | `https://docs.mergify.com/merge-queue/rules` |
| Merge queue setup | `https://docs.mergify.com/merge-queue/setup` |
| Queue priority rules | `https://docs.mergify.com/merge-queue/priority` |
| Merge protections | `https://docs.mergify.com/merge-protections/setup` |
| Custom protection rules | `https://docs.mergify.com/merge-protections/custom-rules` |
| Merge protection examples | `https://docs.mergify.com/merge-protections/examples` |
| Commands and restrictions | `https://docs.mergify.com/commands` |
| JSON Schema | `https://docs.mergify.com/mergify-configuration-schema.json` |

### Workflow Automation (`pull_request_rules`) is Sunset

Workflow Automation is Sunset and will be removed on 2027-12-31. It covers the
`pull_request_rules` section, the actions its rules run, `defaults.actions`,
and the `@mergifyio backport` and `copy` commands. Nothing in Mergify replaces
it. Until its removal it keeps working, frozen, for the repositories that
already use it.

- **Never set a repository up on it.** Do not add `pull_request_rules` or
  `defaults.actions` to a configuration that has neither, even when the user
  asks for a job a rule could do. For labelling, commenting, assigning,
  requesting reviews, backporting or closing pull requests, write a GitHub
  Actions workflow or use a GitHub setting:
  `https://docs.mergify.com/workflow/move-to-github-actions` maps each action
  to its counterpart. To have Mergify merge pull requests, set up the merge
  queue instead.
- **Editing rules a configuration already has** is fine: fetch
  `https://docs.mergify.com/workflow/rule-syntax` and the page of each action
  the rules use, at `https://docs.mergify.com/workflow/actions/<action_name>`.
  Tell the user that Workflow Automation is removed on 2027-12-31, and offer
  to move the rules to GitHub Actions with the page above.
- **Some actions retire on their own date**: the `queue`, `merge`, `squash`
  and `github_actions` actions, and the `delete_head_branch` option. Follow
  the notice their docs give them, not the date above.

### Workflow

1. **Read the user's existing config** (if any) to understand current state
2. **Fetch the relevant doc pages** for the features the user needs
3. **Write or update the configuration** based on the documentation
4. **Validate**: run `mergify config validate` to check for errors
5. **Simulate** (optional): run `mergify config simulate <PR_URL>` against a
   real PR to verify the rules behave as expected

## Resolving merge conflicts (`conflict_resolvers`)

**Preview:** it may still change, and is available on request.

The top-level `conflict_resolvers` key has Mergify resolve conflicts with the
base branch on the files its entries name, instead of leaving them to the pull
request's author. Start from the `auto` entry, which
leaves Mergify to pick a strategy file by file for every file it has one for
(a package manager's manifest and lockfile, source files by language,
Markdown, JSON, changelogs):

```yaml
conflict_resolvers:
  - auto: true
```

- `auto` never picks a strategy that keeps one side's change only. A conflict
  its strategy declines (two pull requests changing the same key or the same
  dependency two ways) is still a conflict, and a file it has no strategy for
  merges as git would.
- `directories` (literal paths starting with `/`, default `/`) limits an
  entry to part of the repository.
- The other entry kinds name files explicitly: `paths` with a `strategy`,
  `package-manager` with its `directories`, or `language`. When several
  entries match a file the last one wins, except that any other entry beats
  `auto` wherever it sits, so an explicit entry is how to keep a file from
  `auto`'s strategy.
- `ours`, `theirs`, `prefer-ours` and `prefer-theirs` discard one side's
  change. Name one only when the user asks for that trade.
- What it does depends on the queue rule's `merge_method`: `merge-batch` and
  `fast-forward` land the resolved batch; with `merge` and `squash`, once the
  entries settle every conflict, Mergify pushes the merge into the pull
  request while it is not queued; `rebase` resolves nothing.

The `conflict_resolvers` description in the JSON schema
(`https://docs.mergify.com/mergify-configuration-schema.json`) lists every
strategy, language and package manager. Run `mergify config validate` after
editing.

## Common Patterns

### Test config changes before pushing
```bash
# Edit your .mergify.yml locally, then:
mergify config validate
mergify config simulate https://github.com/myorg/myrepo/pull/42
# If both look good, commit and push
```

### CI validation gate
```yaml
jobs:
  validate-mergify:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - name: Install mergify-cli
        run: pip install mergify-cli
      - name: Validate Mergify config
        run: mergify config validate
```

## When a command says there is no Mergify credential

`no Mergify credential found` (from `simulate`, which asks the Mergify API) means neither `--token`, `MERGIFY_TOKEN` nor a stored login gave the CLI a credential. Stop and ask your user to log in:

- Don't run `mergify auth login` yourself. It prints a URL and a code, then waits until a person approves it in a browser: you cannot finish it, and the tool call hangs.
- In Claude Code, ask them to type `! mergify auth login` at the prompt. Elsewhere, ask them to run `mergify auth login` in their own terminal.
- Wait until they say it's done, then run the same command again.
- Don't guess what Mergify would do instead, or read another source, without asking them first.

## When a command or flag is missing

If `mergify` rejects a command or flag this skill names, the CLI is probably older than the skill: follow the `mergify-cli-upgrade` skill.
