# Mergify CLI

[![CI](https://github.com/Mergifyio/mergify-cli/actions/workflows/ci.yaml/badge.svg)](https://github.com/Mergifyio/mergify-cli/actions/workflows/ci.yaml)
[![Latest release](https://img.shields.io/github/v/release/Mergifyio/mergify-cli?logo=github&label=release)](https://github.com/Mergifyio/mergify-cli/releases/latest)
[![Documentation](https://img.shields.io/badge/docs-mergify.com-7c3aed)](https://docs.mergify.com/cli/)

Drive [Mergify](https://mergify.com) from your terminal and CI pipelines:
stacked pull requests, the merge queue, Test Engine, scheduled freezes, and
configuration — all from a single self-contained binary that reuses your
existing GitHub (`gh`) login.

```shell
mergify stack push          # turn your local commits into stacked PRs
mergify queue status        # inspect the merge queue
mergify ci junit-process report.xml   # upload test results to Test Engine
```

- **One static binary.** No runtime, no dependencies — drop it on a developer
  laptop or a CI runner and go.
- **One command to sign in.** `mergify auth login` approves the CLI in your
  browser and keeps the credential in your OS keychain; `MERGIFY_TOKEN` or
  `--token` for scripting. In a GitHub Actions job granted `id-token: write`,
  a command needs neither: it exchanges the job's ID token.
- **Built for pipelines.** Logs to stderr, structured `--json` output on read
  commands, and stable [exit codes](#exit-codes) for scripts and runbooks.
- **Cross-platform.** Linux (x86_64 + aarch64, glibc 2.28 or newer), macOS
  (aarch64; x86_64 as best effort, not tested before a release), and Windows.

## Installation

### Homebrew (recommended for macOS)

```shell
brew install mergifyio/tap/mergify-cli
```

The fully-qualified name taps and installs in one step. Upgrade with
`brew upgrade mergify-cli` — not `mergify self-update`, which overwrites the
Homebrew-managed binary. See the [tap](https://github.com/Mergifyio/homebrew-tap)
for tap-trust and short-name details.

### Install script (recommended for Linux; also macOS)

```shell
curl -fsSL https://github.com/Mergifyio/mergify-cli/releases/latest/download/install.sh | sh
```

Installs to `~/.local/bin/mergify`. Override with `MERGIFY_INSTALL_DIR=/usr/local/bin`
or pin a version with `MERGIFY_VERSION=<version>`. Upgrade with `mergify self-update`.

The script and `mergify self-update` install only a binary the release signed,
and the script needs `openssl` to check that signature. Without it, the script
stops and says so, unless `MERGIFY_INSTALL_UNVERIFIED=1` tells it to check the
binary against `SHA256SUMS` alone, which anyone who can replace the binary can
replace too.

The script is a file of each release, listed in its signed `SHA256SUMS`. To
check it before it runs, download it rather than piping it to `sh`:

```shell
curl -fsSLO https://github.com/Mergifyio/mergify-cli/releases/latest/download/install.sh
gh release verify-asset --repo Mergifyio/mergify-cli install.sh
sh install.sh
```

`gh release verify-asset` checks it is the file the release was published
with, against GitHub's attestation of the release, not who published that
release. Only the signature proves Mergify's release built it: check the
script against the signed `SHA256SUMS` as for an archive, under *Manual
download* below, with `grep ' install.sh$' SHA256SUMS | sha256sum -c`.

### Manual download (Windows, or to bypass the script)

Grab the matching archive, `SHA256SUMS` and `SHA256SUMS.sig` from the
[latest release](https://github.com/Mergifyio/mergify-cli/releases/latest):

- **Windows** — download `mergify-<version>-x86_64-pc-windows-msvc.zip`,
  extract it, and put `mergify.exe` anywhere on your `PATH`.
- **Linux / macOS** — download `mergify-<version>-<target>.tar.gz` (e.g.
  `mergify-2026.10.1-aarch64-apple-darwin.tar.gz`), extract with `tar -xzf`,
  and put the resulting `mergify` binary anywhere on your `PATH`.

Each release signs its `SHA256SUMS` with this key. Save it as `mergify-release.pem`:

```text
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE+ow/7/yx0tdgr0qEirn33PX5DNJW
JVpeaDmZuFPEdtgYpnkmBqJ1Ylg69LzK088Sk85jQSwBa/h4DUvLkKahPA==
-----END PUBLIC KEY-----
```

Then check the signature, and the archive against `SHA256SUMS`, where you
downloaded the three files. `openssl` ships with macOS, most Linux
distributions and Git for Windows' Git Bash; on macOS, use `shasum -a 256 -c`
for `sha256sum -c`:

```shell
openssl dgst -sha256 -verify mergify-release.pem -signature SHA256SUMS.sig SHA256SUMS
grep ' mergify-<version>-<target>.tar.gz$' SHA256SUMS | sha256sum -c
```

The first prints `Verified OK`, the second the archive's name and `OK`. Install
nothing when either fails. A release published before the CLI's releases were
signed has no `SHA256SUMS.sig`: only its checksum can be checked.

## Authentication

Sign in once:

```shell
mergify auth login
```

It opens the approval page in your browser, and prints the URL and the code
as well: pass `--no-browser`, or run it where there is no browser to open,
and the printed pair is all you need. Once you approve, the
credential lands in your OS keychain — or, on a machine with none (a
container, an unattended agent, a headless box with no D-Bus session), in a
restricted file under your configuration directory. `mergify auth status` says
which account you are signed in as, and `mergify auth logout` asks the Mergify
API to revoke the credential rather than only deleting the local copy.

The approval page labels the new token `Mergify CLI on <hostname>`. Pass
`--device-name "work laptop"` to name the machine yourself, or `--device-name=`
to keep the hostname from leaving the machine at all.

The commands that talk to the **Mergify API** resolve a credential in this
order:

| # | Credential | |
| --- | --- | --- |
| 1 | `--token` / `-t` | |
| 2 | `MERGIFY_TOKEN` | |
| 3 | the credential stored by `mergify auth login` | keyed by API URL |
| 4 | the token the CI job's ID token is exchanged for | GitHub Actions with `id-token: write` |

In a GitHub Actions job granted `id-token: write`, step 4 exchanges the job's
ID token for a short-lived Mergify OIDC CI token, once a trust policy of the
organization allows the job (`mergify oidc`, below). It holds what the policies
allowing the job grant, on the job's repository only: `mergify queue pause`
needs a policy granting `merge_queue_pause=write`, and a command whose request
the token does not grant gets Mergify's `403`. A token given in steps 1 to 3
still wins.

`mergify auth token` prints the credential of steps 2 and 3, alone on standard
output, for a script that calls the Mergify API itself. With neither, it prints
nothing there and exits 8. It exchanges no ID token.

```shell
token=$(mergify auth token) || exit
curl -H @- "${MERGIFY_API_URL:-https://api.mergify.com}/v1/repos/owner/repo/merge-queue/status" <<EOF
Authorization: Bearer $token
EOF
```

A GitHub token (`GITHUB_TOKEN`, `gh auth token`) is no longer a fallback: the
Mergify API is dropping GitHub tokens, and a command with none of the credentials
above fails and says how to get one. Run `mergify auth login`, or set
`MERGIFY_TOKEN` in CI.

`mergify ci` skips step 3: its endpoints take a CI credential, and refuse the
per-user one `mergify auth login` mints by design. On GitHub Actions it goes on
to step 4; on any other CI, `MERGIFY_TOKEN` holds a Mergify CI key.
With an application key in `MERGIFY_TOKEN`, `mergify auth status` names the
key, its permissions and when it expires: a refused request never says which
permission it lacked.

`mergify stack` also calls the **GitHub API** directly, and resolves that
token separately (`--token`, `MERGIFY_TOKEN`, `GITHUB_TOKEN`, `gh auth
token`). It is unaffected by the change above: `stack` needs a GitHub
credential and Mergify never issues one. A Mergify-issued token (`mut_…`) is
skipped there rather than sent to GitHub, which would only answer `401 Bad
credentials` — in `MERGIFY_TOKEN`, in `GITHUB_TOKEN`, and in what `gh auth
token` returns, since it echoes `GITHUB_TOKEN` when that is set. Only an
explicit `--token` is sent as given.

The repository and API URL resolve as before:

| What | `--flag` | then env | then |
| --- | --- | --- | --- |
| **Repository** | `--repository` / `-r` | `GITHUB_REPOSITORY` | `git remote` (`origin`) |
| **API URL** | `--api-url` / `-u` | `MERGIFY_API_URL` | `https://api.mergify.com` |

Credentials are stored per API URL, so one machine can hold a credential for
the hosted service and one for an on-premise install.

A Mergify application key holds the [permissions it was
granted](https://docs.mergify.com/api/application-keys/), resource by
resource. A CI key holds CI Reporting, what a CI job does: trace upload,
`ci scopes-send`, quarantine evaluation and the quarantine list. Trace upload
and `ci scopes-send` need CI Reporting, and answer a key without it or a user
credential with `403 Forbidden`. The `mergify tests` commands that read test
health, change the quarantine or set test retry answer a CI key with
`403 Forbidden`: they take a key with the permission their `--help` names, or
a user credential, the one `mergify auth login` stores.
`GITHUB_TOKEN` is not a Mergify credential and does not reach the Mergify API.

See the [authentication guide](https://docs.mergify.com/cli/usage) for details.

## Quick start

```shell
# Stacked pull requests — one PR per commit, kept in sync
mergify stack setup                # once per repo: install the git hooks the stack needs
mergify stack push                 # push commits and create/update their PRs
mergify stack list                 # show the stack and its PR status
mergify stack sync                 # rebase the stack onto its trunk

# Merge queue
mergify queue status               # current queue state for the repo
mergify queue status --json        # same, as machine-readable JSON
mergify queue add 123              # queue a pull request (number or URL)

# Test Engine — from inside your pipeline
mergify ci junit-process report.xml --test-language python

# Configuration
mergify config validate            # check .mergify.yml against the schema
```

Run `mergify --help` for the full command list and `mergify <command> --help`
for any command's flags.

## Commands

Every command group maps to a section of the
[CLI reference](https://docs.mergify.com/cli/).

- **`mergify auth`** — Sign in to Mergify and manage the stored
  credential (`login`, `logout`, `status`).
- **`mergify stack`** — Create and maintain stacked pull requests.
  [Docs](https://docs.mergify.com/stacks/)
- **`mergify queue`** — Inspect and control the merge queue.
  [Docs](https://docs.mergify.com/merge-queue/)
- **`mergify events`** — Browse the events Mergify recorded for the
  repository or one pull request, as a timeline or JSON.
- **`mergify ci`** — Send JUnit results and pull request scopes from any CI
  provider. [Docs](https://docs.mergify.com/test-engine/)
- **`mergify tests`** — Look up test health, manage the flaky-test
  quarantine, and turn test retry on or off.
  [Docs](https://docs.mergify.com/test-engine/)
- **`mergify oidc`** — Write the trust policies that let GitHub Actions jobs
  reach Mergify with their ID token instead of a stored key, and read why a
  job's exchange was refused. Takes the organization with `--org`, else the
  owner of the repository.
  [Docs](https://docs.mergify.com/integrations/gha/oidc/)
- **`mergify freeze`** — Schedule merge freezes for release windows and
  maintenance. [Docs](https://docs.mergify.com/merge-protections/freeze/)
- **`mergify config`** — Validate your configuration and simulate actions
  before you merge. [Docs](https://docs.mergify.com/configuration/file-format/#validating-with-the-cli)
- **`mergify products`** — List the Mergify products enabled on a
  repository, and enable or disable them.
- **`mergify api-version`** — Read the API version your organization's
  application keys get when their calls name none, move it to a newer
  version, and move it back to the version it left within 72 hours. Takes
  the organization with
  `--org`, else the owner of the repository.
  [Docs](https://docs.mergify.com/api/versions/)
- **`mergify self-update`** — Update the CLI to the latest release.
- **`mergify completions <shell>`** — Print a shell completion script
  ([see below](#shell-completions)).

Run `mergify <command> --help` for a group's subcommands and flags.

## Shell completions

Generate a completion script for your shell — `bash`, `zsh`, `fish`,
`elvish`, or `powershell`:

```shell
# zsh — write to a directory on your $fpath
mergify completions zsh > ~/.zfunc/_mergify

# bash — load in your current session (add to ~/.bashrc to persist)
source <(mergify completions bash)

# fish
mergify completions fish > ~/.config/fish/completions/mergify.fish
```

## Global options

These are accepted on every command:

| Flag | Description |
| --- | --- |
| `-v`, `--verbose` | Increase log verbosity: `-v` info, `-vv` debug, `-vvv` trace. Logs go to stderr so stdout stays pipeable. |
| `--debug` | Shorthand for at least debug-level logging (like `-vv`). |
| `--color <auto\|always\|never>` | When to colorize terminal output. |

## Environment variables

| Variable | Effect |
| --- | --- |
| `MERGIFY_TOKEN` | API token. Takes precedence over a stored `mergify auth login` credential. Unset in a GitHub Actions job granted `id-token: write`, a command exchanges the job's ID token instead. |
| `GITHUB_TOKEN` | Not a Mergify API credential. Still the GitHub token `mergify stack` uses. |
| `GITHUB_REPOSITORY` | Default `owner/repo` when `--repository` is omitted. |
| `MERGIFY_API_URL` | API base URL (default `https://api.mergify.com`). |
| `RUST_LOG` | Fine-grained log filtering; overrides `--verbose`. |
| `NO_COLOR` | Disable colored output. Must be set to a non-empty value; exported-but-empty counts as unset. |
| `FORCE_COLOR`, `CLICOLOR_FORCE` | Force colored output when it would otherwise be off. Same non-empty rule, and `NO_COLOR` wins over both. All three apply to `--color auto` only. |
| `MERGIFY_INSTALL_DIR`, `MERGIFY_VERSION` | Install-script target directory / pinned version. |
| `MERGIFY_INSTALL_UNVERIFIED` | Set to `1` to let the install script install without `openssl`: it then checks the binary against whatever `SHA256SUMS` the release serves, and only a missing `SHA256SUMS.sig` still stops it. |

## Exit codes

Commands return stable exit codes so scripts and runbooks can branch on them:

| Code | Meaning |
| --- | --- |
| `0` | Success. |
| `1` | Unclassified runtime failure (I/O error, bug, or captured panic). |
| `2` | Argument parsing / usage error. |
| `3` | Stack, branch, or commit not found. |
| `4` | Rebase or merge conflict. |
| `5` | GitHub API request failed. |
| `6` | Mergify API request failed. |
| `7` | CLI invariant violated (e.g. run outside a valid context). |
| `8` | Configuration or credentials missing, unparseable, or failing validation (including "not logged in"). |

## AI Agent Skills

Mergify CLI provides AI skills for managing stacked PRs and Git workflows,
compatible with [Claude Code](https://docs.anthropic.com/en/docs/claude-code),
[Cursor](https://cursor.sh), and [many other AI agents](https://skills.sh).

Install via npx (all agents):

```shell
npx skills add Mergifyio/mergify-cli
```

Install as a Claude Code plugin:

```shell
/plugin install mergify@claude-plugins-official
```

## Documentation

Full reference and guides live at
**[docs.mergify.com/cli](https://docs.mergify.com/cli/)**.

## Contributing

Bug reports and feature requests are welcome: open an
[issue](https://github.com/Mergifyio/mergify-cli/issues). The CLI is developed
by Mergify; this repository publishes it: the releases, the installer, the
agent skills and this README, all updated with each release. Suggestions to
`install.sh`, `skills/` or the documentation are welcome as issues too. See
[AGENTS.md](AGENTS.md) for what lives where.

## License

Proprietary — see [LICENSE](LICENSE). Use is governed by the
[Mergify Terms of Service](https://mergify.com/tos).
