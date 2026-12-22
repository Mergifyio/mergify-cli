---
name: mergify-api-version
description: Use `mergify api-version` to read the API version Mergify serves an organization's application keys when their calls name none, move the organization to a newer released version, and move it back within 72 hours. ALWAYS use this skill when asked which Mergify API version an organization is on, to upgrade or roll back an organization's API version, when a script calling the Mergify API broke after the organization's version moved, or when a Mergify API response carries a `Mergify-Version-Sunset` header. Triggers on mergify api-version, Mergify API version, organization API version, Mergify-Version header, Mergify-Version-Sunset, upgrade the API version, roll back the API version, API_VERSION_NOT_NEWER, API_VERSION_ROLLBACK_UNAVAILABLE.
---

# Mergify API Version

## Overview

The Mergify API is versioned by date. A call names the version it was written for in its `Mergify-Version` header. A call that names none gets its organization's API version when it comes from one of the organization's application keys, and the oldest version Mergify serves with any other credential. `mergify api-version` reads the organization's version, moves it to a newer released one, and moves it back within 72 hours of a move.

```bash
mergify api-version show                     # the version, when it was set, the newest, and whether it can move back
mergify api-version upgrade 2026-12-14       # move to a newer released version
mergify api-version rollback                 # move back to the version it left, within 72 hours
mergify api-version show --org acme --json   # another organization, as Mergify answered
```

The organization is `--org`, else the owner of the repository the command runs in.

Moving the version changes only the calls of application keys that name no version. A call naming a version keeps it. The Mergify CLI, the test framework plugins and the Terraform provider name the version their release was built against, so moving changes none of them.

Every member of the organization can read the version. Moving it takes an organization admin, or an application key with the **API Version** permission at Read & write.

## Moving the organization

Moving changes what every application key of the organization gets, so never upgrade or roll back on your own initiative: ask your user first, naming the organization and the version.

1. `mergify api-version show`: note the organization's version and the newest.
2. Read what each version between them changes, on its page linked from https://docs.mergify.com/api/versions/.
3. Find the callers the move takes along: the dashboard's **Settings > API Version** lists who called the organization's API in the last 90 days, under the version each call got, and the application keys whose calls name no version. An organization admin or CI admin can read the same list from `GET /v1/orgs/{owner}/api-version/callers`. Name the current version in the `Mergify-Version` header of each caller not ready for the newer one.
4. `mergify api-version upgrade <version>`.
5. When a caller breaks, `mergify api-version rollback` within 72 hours of the move. After that, or when `show` said the organization had no version yet (it then has none to move back to), name the older version in the `Mergify-Version` header of the calls that need it.

When `upgrade` or `rollback` fails without an error code (a timeout, a server error), run `mergify api-version show` before running it again: Mergify may have moved the version already, and refuses to move it twice.

## A `Mergify-Version-Sunset` header

Mergify sends it on an answer served at a version it will stop serving. A call that names its version in `Mergify-Version` keeps that version whatever the organization's: fix it by updating the client or the version it names. The Mergify CLI names its own, so for the CLI that is `mergify self-update`. Only the calls of application keys that name no version get the organization's version, and for those the fix is moving the organization, as above.

## JSON contract

`--json` prints what Mergify answered, the same document for `show`, `upgrade` and `rollback`, with any field newer than the CLI kept:

```json
{
  "version": "2026-12-14",
  "set_at": "2026-12-21T10:00:00Z",
  "previous_version": "2026-11-20",
  "rollback_expires_at": "2026-12-24T10:00:00Z",
  "newest_version": "2026-12-14"
}
```

- `version` and `set_at` are `null` until the first call of one of the organization's application keys that names no version sets them.
- `previous_version` and `rollback_expires_at` are `null` when the organization cannot move back. Otherwise `rollback` moves it to `previous_version` until `rollback_expires_at`.
- `newest_version` is the newest version Mergify released: `upgrade` takes it, or any released version between it and the organization's.

## Refusals

A refusal prints `mergify: Mergify refused to … (<ERROR_CODE>): <what Mergify said>` on stderr, then `see <url>` when Mergify names a page its sentence does not. With `--json`, stdout holds the refusal as a document: `http_status`, `error_code`, `detail`, `documentation_url`, and any other field Mergify sent, such as `versions` with `API_VERSION_NOT_NEWER`. Without it, stdout stays empty. Branch on the code:

| Code | Exit | What to do |
|---|---|---|
| `API_VERSION_NOT_NEWER` | 8 | The version is not a released version newer than the organization's. The message, and `versions` with `--json`, list the ones it can move to. |
| `API_VERSION_ROLLBACK_UNAVAILABLE` | 6 | The organization has not moved in the last 72 hours. Name the older version in the `Mergify-Version` header of the calls that need it. |
| `ORGANIZATION_ADMIN_ROLE_REQUIRED` | 6 | Ask an organization admin to move it, or use an application key with API Version at Read & write. |
| `APPLICATION_KEY_REFUSED` | 6 | The application key lacks the API Version permission at the level the command needs, or belongs to another organization than `--org`. Use a key of that organization holding the permission. |
| `NOT_GENERALLY_AVAILABLE` | 6 | The Mergify Enterprise installation is on a release without the organization's API version: upgrade it. |

A 404 with no code reads `Mergify cannot reach <org>` and exits 6: `--org` names no organization Mergify is installed on, or your login is not a member of it.

## When a command says there is no Mergify credential

`no Mergify credential found` means neither `--token`, `MERGIFY_TOKEN` nor a stored login gave the CLI a credential. Stop and ask your user to log in:

- Don't run `mergify auth login` yourself. It prints a URL and a code, then waits until a person approves it in a browser: you cannot finish it, and the tool call hangs.
- In Claude Code, ask them to type `! mergify auth login` at the prompt. Elsewhere, ask them to run `mergify auth login` in their own terminal.
- Wait until they say it's done, then run the same command again.
- Don't look for the answer somewhere else (the dashboard, the raw API) without asking them first.

## When a command or flag is missing

If `mergify` rejects a command or flag this skill names, the CLI is probably older than the skill: follow the `mergify-cli-upgrade` skill.
