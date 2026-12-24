---
name: mergify-merge-queue
description: Use Mergify merge queue to queue/dequeue PRs, to monitor and inspect the queue, to diagnose a dequeued PR — whether it is queued, why it was dequeued, where its CI failure is, and what to do next — and to decide whether a change to a PR already in the queue is worth pushing now. ALWAYS use this skill when queuing or dequeuing a PR in the Mergify merge queue, checking its status, finding out why Mergify dequeued a PR, about to push, amend or rebase a PR that is in the Mergify merge queue, pausing/unpausing the Mergify merge queue, or debugging a merge the Mergify queue did not make. Triggers on mergify queue, @mergifyio queue, @mergifyio dequeue, Mergify merge queue, Mergify queue status, why did Mergify dequeue my PR, Mergify dequeue reason, push to a PR in the Mergify merge queue, review comment on a PR in the Mergify merge queue, Mergify queue pause, Mergify batch, Mergify bisecting, CHECKS_FAILED, PULL_REQUEST_UPDATED, CONFLICT_WITH_BASE_BRANCH, CONFLICT_WITH_PULL_AHEAD, Mergify merge conflict.
---

# Mergify Merge Queue

## Overview

The merge queue serializes PR merges, running CI on temporary merge commits to catch integration failures before they reach the target branch. Queue or dequeue a PR with `mergify queue add` / `mergify queue remove` (or a comment on the PR), and use the CLI to monitor queue state, inspect individual PRs, and manage the queue.

Read a PR's status through the CLI, whatever its state: `mergify queue show <PR> --json` first, which also reports on a PR that is **no longer** in the queue (dequeued, merged by the queue, or never queued, and why). See [Reading a PR's status](#reading-a-prs-status). The `Mergify Merge Queue` check run and the status comment on GitHub are the [fallback](#when-the-cli-cannot-answer) for when the CLI is missing or cannot log in.

## Queuing and Dequeuing a PR

From the CLI, with a PR number or a PR URL (a URL names the repository, so `--repository` is not needed):

```bash
mergify queue add <PR>          # Ask Mergify to queue the PR (also use to requeue a dequeued PR)
mergify queue remove <PR>       # Take the PR out of the queue, or cancel a waiting queue request
mergify queue add <PR> --json   # {"repository", "number", "result": "queue_requested"}
mergify queue remove <PR> --json # {"repository", "number", "result": "dequeued"}
```

`queue add` succeeding means the request is **recorded**, not that the PR is already in the queue: it enters once it meets the queue conditions of a queue rule (the rule is chosen as for `@mergifyio queue`; there is no option to pick one) and nothing else [holds it out](#a-queue-request-not-in-the-queue-yet). Confirm with `mergify queue show <PR>`.

A refusal exits **6** and names its error code on stderr — `cannot queue pull request #N (CODE): …`. Under `--json` it is also a document on stdout with `"result": "refused"`, `http_status`, `error_code`, `detail` and `documentation_url`:

| `error_code` | Meaning |
|---|---|
| `PULL_REQUEST_ALREADY_QUEUED` | `add`: the PR is already in a merge queue |
| `PULL_REQUEST_NOT_QUEUEABLE` | `add`: the PR is closed, merged or locked, or was opened by the merge queue |
| `PULL_REQUEST_NOT_FOUND` | `add`: the repository has no such PR |
| `MERGE_QUEUE_DISABLED` | `add`: the merge queue is not enabled on the repository |
| `COMMAND_RESTRICTED` | the configuration's `commands_restrictions` do not let you run `queue` / `dequeue` on this PR |
| `PULL_REQUEST_NOT_QUEUED` | `remove`: the PR is neither queued nor waiting to be |
| `PULL_REQUESTS_NOT_IN_SAME_BISECTING_BATCH` | `remove-culprits`: the PRs are not all in one same batch that is `bisecting`. None was removed, and `detail` says which do not fit and why |

The same actions are available as **comments on the pull request**:

| Comment | Effect |
|---------|--------|
| `@mergifyio queue` | Add the PR to the merge queue (also use to **requeue** a PR that was dequeued) |
| `@mergifyio dequeue` | Remove (dequeue) the PR from the merge queue |

`@mergifyio requeue` is accepted, but it is a deprecated alias that runs the same command as `@mergifyio queue` — there is no separate requeue behavior. Post `@mergifyio queue`.

When Mergify processes the comment, it adds a 👍 (thumbs up) reaction to the comment to acknowledge receipt. After queuing, use `mergify queue show <PR_NUMBER>` to watch the PR's status as it progresses through the queue.

### Naming the PRs that broke a batch

**Preview:** `remove-culprits` may still change, and Mergify offers it to the organizations it turns it on for.

When a pipeline or a person already knows which PRs broke a batch that is [`bisecting`](#queue-states), name them all in one call instead of waiting for the bisection to find them:

```bash
mergify queue remove-culprits <PR>...        # Numbers or URLs, all in the same bisecting batch
mergify queue remove-culprits <PR>... --json # A list, one document per PR, each as `queue remove --json` prints it
```

They leave the queue together, with the PRs stacked on them. The bisection stops, and the rest of the batch is tested again.

- **Name only PRs you were told are the culprits.** A failed run you read yourself is not enough: tell your user which PRs you suspect and let them decide. Without a known culprit, the bisection finds it.
- **It is all or nothing.** One PR that does not fit refuses the whole call. A batch whose checks still run, or that failed and is not split yet, is refused too.
- **Success means the removal is accepted**, and the queue applies it moments later. If one of the PRs left the batch in between, nothing is removed, and each PR's activity log gets an `action.queue.culprit_not_dequeued` event saying why. Confirm with `mergify queue show` on one of them: its dequeue code `PR_DEQUEUED_AS_CULPRIT` answers for all.

## Pushing to a queued PR

Any new commit on a queued PR's head takes it out of the queue: a push, an amend, a rebase, GitHub's **Update branch** button, a suggestion accepted on GitHub. Only the merge queue's own updates of the branch do not count. A change to make on a queued PR — a late review comment, a fix someone asked for, a rebase — is therefore a trade-off between what the push costs the PR and what holding the change back costs. Make that call **before** pushing: `PULL_REQUEST_UPDATED` in the [reason table](#dequeue-reasons-and-what-to-do-next) is what comes after.

Start with `mergify queue show <PR>`. A PR that is not queued can take the push, with one catch: a push also cancels a queue request (`queue add`, `@mergifyio queue`) still waiting for the queue conditions, so request it again after the push.

### What a push costs

- **Its checks.** The PR leaves the queue with `PULL_REQUEST_UPDATED` and the CI the queue ran on it is lost. Back in the queue, it is checked again from the start.
- **Other PRs' checks.** The PRs tested in the same batch, and those whose checks were built on top of it, restart theirs (`PR_AHEAD_DEQUEUED`).
- **Its eligibility.** The new head needs its own CI green and the queue conditions met again. Where approvals are dismissed on push (a branch protection setting, or Mergify's `dismiss_reviews` action), it needs a new approval first.
- **Its queue request**, when it was queued with `mergify queue add`, `@mergifyio queue` or the requeue checkbox: it stays out until queued again. A PR queued by a rule (a `queue` action in `pull_request_rules`, or `auto_merge_conditions`) comes back on its own once those conditions match on the new head.

The cost grows with how far the PR has gone: small while it waits with no checks running, largest while its checks run in a batch with other PRs or when the queue's CI is long. `queue show` gives its position and CI state.

### What holding the change back costs

- The queued head merges as it is, and the change goes into a follow-up PR with its own review, CI and pass through the queue.
- Until that follow-up merges, the base branch carries whatever the change fixes, and every PR merged meanwhile builds on it.
- Nothing is saved when the queued head is going to fail anyway (`queue show` lists its checks failing): it leaves with `CHECKS_FAILED` and needs the push regardless.

### Deciding

| The change | Do |
|---|---|
| Fixes something that must not reach the base branch: a bug, a broken build or test, a leaked secret, a blocking review comment | `mergify queue remove <PR>` **first**, since the queue can merge the PR while you write the fix. Then push the fix and requeue |
| Fixes a failure the queued head will hit in the queue's checks anyway | Push it |
| Has to merge together with the PR: an interface change and its callers, a migration and the code that needs it | Push it |
| Improves code that is correct as queued: a nit, a rename, a comment, a non-blocking suggestion, a refactor | Leave the PR in the queue and make the change in a follow-up PR |
| Brings the branch up to date with its base branch | Don't push it. The queue tests the PR against the latest base branch itself, so a rebase or a merge of the base branch only dequeues it. Update it only once it leaves with `CONFLICT_WITH_BASE_BRANCH`: see [Conflicts](#conflicts) |

When the case is not clear and someone else asked for the change, tell them what the push costs and let them choose between this PR and a follow-up rather than dequeuing it for them.

In a Mergify stack, a new commit on top becomes a new PR and leaves the queued ones alone. Amending a commit changes its PR and every PR above it, and each of those that is queued leaves the queue.

### After pushing

Make every push first, then requeue once with `mergify queue add <PR>`. The request waits for the queue conditions to match on the new head, so it can go right after the last push, but a push made after it cancels it. Confirm with `mergify queue show <PR>`. If a rule already put the PR back, `queue add` is refused with `PULL_REQUEST_ALREADY_QUEUED`: there is nothing more to do.

## Commands

```bash
mergify queue status                 # Show queue status (batches, waiting PRs)
mergify queue status --branch main   # Filter by branch
mergify queue status --json          # Machine-readable JSON output
mergify queue show <PR_NUMBER>       # Detailed state of a PR in the queue
mergify queue show <PR_NUMBER> -v    # Full checks table and conditions tree
mergify queue show <PR_NUMBER> --json # Machine-readable JSON output
mergify queue add <PR>               # Queue a PR (number or URL)
mergify queue remove <PR>            # Dequeue a PR, or cancel its waiting queue request
mergify queue remove-culprits <PR>... # (Preview) Dequeue the PRs that broke a bisecting batch
mergify queue pause --reason "..."   # Pause the queue (requires reason)
mergify queue unpause                # Resume the queue
```

That is the whole `queue` group: `status`, `show`, `add`, `remove`, `remove-culprits`, `pause`, `unpause`. The reason a PR was dequeued comes from `queue show` on a PR that has left the queue, not from a flag. For the full queue *trail* (every enter / checks / leave event, not just the last exit), use `mergify events --pr <PR> --since 90d` — see the `mergify-events` skill.

## Reading a PR's status

Read it through the CLI, whatever state the PR is in: waiting for its batch, checks running, paused, frozen, bisecting, merged or dequeued. Use `--json`: its fields are the Mergify API's, a contract, while the human render is written for people and leaves some out. Three commands answer, in this order:

1. `mergify queue show <PR> --json`: the PR itself, in the queue or not.
2. `mergify queue status --json`: its batch and the queue, for a PR in the queue.
3. `mergify events --pr <PR> --since 90d --json`: its history.

The GitHub side (the `Mergify Merge Queue` check run, the status comment) is the [fallback](#when-the-cli-cannot-answer): for when `mergify` is not installed, when it has no credential and your user cannot log in, and for the one state the CLI does not report yet, a queue request [not in the queue yet](#a-queue-request-not-in-the-queue-yet).

### 1. The PR: `mergify queue show <PR> --json`

A PR in the queue answers with its entry:

| Field | Meaning |
|---|---|
| `queue_rule_name`, `priority_rule_name`, `queued_at`, `position` | Its queue rule, priority rule, when it entered, where it stands (0 is next) |
| `estimated_time_of_merge` | When it should merge; `null` when there is no estimate |
| `checks_timeout_at` | When the queue gives up on its checks (`null` when no timeout applies). Watch it to see a `CHECKS_TIMEOUT` coming |
| `waiting_reason` | Why no batch holds it yet, `null` once one does: `code` (below) and the `pull_request_numbers` it waits on |
| `mergeability_check` | Its batch's checks, `null` while no batch holds it |
| `mergeability_check.ci_state` | `pending`, `success` or `failed` |
| `mergeability_check.checks[]` | Every check: `name`, `state`, `details_url` (the job log), `url` (the check itself) |
| `mergeability_check.conditions_evaluation` | The merge conditions as its batch read them: a tree of `label`, `match`, `subconditions` |
| `mergeability_check.queue_pull_request_number`, `head_sha`, `queue_branch_name` | Where its checks run: a draft PR, a queue branch's head, or the PR itself |

`waiting_reason.code`:

| `code` | It waits for |
|---|---|
| `waiting_for_batch` | A batch still filling: it starts once full or after the queue rule's `batch_max_wait_time` |
| `waiting_for_checks_slot` | A free check slot: the batches ahead, checking or still filling, take every parallel slot. A PR past the next batch gets this code too, whether a slot is free or not, unless a scope's capacity or a bisection holds it. Past the next batch means at least as many PRs wait ahead of it as the largest batch of the first one's queue rule. Neither that count nor this code takes in a PR a forming batch holds, one whose merge window is closed while an open PR goes first, or one its base, a conflict or a PR it is stacked on keeps out of every batch |
| `waiting_for_scope_capacity` | Room in its `scopes`, which check as many batches as they may |
| `waiting_for_schedule` | The schedule in its queue rule's merge conditions to open |
| `waiting_for_bisection` | The batches ahead that failed to be bisected or requeued (`pull_request_numbers`); every scope waits when `blocks_every_scope` is `true` |
| `conflict_with_pull_requests_ahead` | The PRs ahead it conflicts with to leave their batch. If one merges instead, it is dequeued to be updated |
| `conflict_with_base_branch` | Nothing it can wait out: it conflicts with the base branch itself. Update it, or it is dequeued |
| `waiting_for_stack_predecessor` | The PRs it is stacked on, which cannot share its batch, to start their checks |
| `waiting_for_held_stack_predecessor` | The PRs it is stacked on, held out of every batch themselves: their own `waiting_reason` says why |
| `waiting_for_base` | A base branch change: it, or a PR it is stacked on, targets another branch than the queue's |

Its failing checks and their job logs, while it is still queued:

```bash
mergify queue show 1234 --json \
| jq '[.mergeability_check.checks[]?
       | select(.state | IN("failure", "error", "timed_out", "action_required"))
       | {name, state, log: (.details_url // .url)}]'
```

A PR that is not in the queue answers too, with **exit 0**, `queued: false` and a `dequeued` discriminator:

| `queue show` (human) | `--json` | Meaning |
|---|---|---|
| `PR #N` block with position / CI state | `queued` absent, the fields above | The PR **is in the queue** |
| `PR #N was dequeued <when>` + a `Dequeue code` | `dequeued: true` | It **left the queue without merging**: see [A dequeued PR](#a-dequeued-pr) |
| `PR #N was merged by the merge queue <when>` | `dequeued: false`, `queue_leave.metadata.merged: true` | It left the queue **by merging**. Not a dequeue |
| `PR #N is not in the merge queue` | `dequeued: false`, `queue_leave: null` | **No queue session in the retained window**: never queued, aged out, a typo'd number, or a [queue request still waiting](#a-queue-request-not-in-the-queue-yet) |
| `PR #N is not in the merge queue` + a warning on stderr | `dequeued: null`, `queue_leave_error` | The activity log could not be read (a token scoped to the merge queue can be refused it). **Not** "never queued": fall back to the [GitHub side](#when-the-cli-cannot-answer) |

```bash
mergify queue show 1234 --json | jq -e '.queued == false' >/dev/null && echo "not in queue"
```

History goes back **90 days** (the activity log's retention), so an older dequeue reads as "no activity". The command does not check that the PR exists: confirm a number is real (`gh pr view <PR>`) before concluding it was never queued.

Do not use the presence of a `Mergify Merge Queue` check run as the test: a PR that merely *matches* the queue conditions gets one titled `Waiting for queue conditions` without ever being queued.

### 2. Its batch and the queue: `mergify queue status --json`

What the queue is doing with a queued PR (preparing its batch, running its checks, holding it for a freeze, bisecting a failure) is its batch's state, which `queue show` does not carry, and a pause is the whole queue's. Read both from `queue status`, with `--branch <base>` when the PR's base branch is not the repository's default branch:

```bash
mergify queue status --json \
| jq --argjson pr 1234 '{
    pause,
    batch: ([.batches[] | recurse(.sub_batches[]?)
             | select(any(.pull_requests[]; .number == $pr))] | last
            | if . == null then null
              else {status, checks_timeout_at, freezes, frozen_batch_ahead,
                    awaited_stack_predecessors, failure, sub_batches: (.sub_batches | length)}
              end),
    forming: ([.forming_batches[]? | select(.pull_request_numbers | index($pr))] | first)
  }'
```

- `pause`: the queue is paused when it is not `null`: `reason`, `paused_at`. A paused queue starts and merges nothing until someone unpauses it.
- `batch.status.code`: what its batch is doing, one of the [Queue States](#queue-states). `retries` / `max_retries` count the retries of its failing checks.
- `batch.freezes[]`: the scheduled freezes holding a `frozen` batch, `name` and `reason`.
- `batch.frozen_batch_ahead.pull_request_numbers`: a frozen batch ahead that holds this one back.
- `batch.awaited_stack_predecessors`: the stacked PRs whose merge its passed batch waits for.
- `batch.failure`: the batch's checks failed and the PR to blame is not known yet: `dequeue_code` and the `checks` to blame. While it is `bisecting`, its `sub_batches` are the halves under test, the innermost holding this PR.
- `forming`: the PR waits in a batch still filling: its `pull_request_numbers`, `max_batch_slots`, and `batch_max_start_at`, when it starts at the latest.

### 3. Its history: `mergify events --pr <PR> --since 90d --json`

The trail behind the state, newest first, in these event types: `action.queue.enter`, `action.queue.checks_start`, `action.queue.checks_end` (`aborted` with an `abort_code`: the checks stopped before they finished, which is not a dequeue; only an `action.queue.leave` says the PR left), `action.queue.conflict_deferred`, `action.queue.batch_bisection_start` / `action.queue.batch_bisection_end` (`bisection_depth` + 1 is the bisection round), `action.queue.culprit_not_dequeued` (a [named culprit](#naming-the-prs-that-broke-a-batch) that was not removed), `action.queue.leave`, and the `command.queue` / `command.dequeue` requests. It holds the newest 100 events: when `.truncated` is `true`, run it again with a larger `--limit` before reading the older ones as missing. See the `mergify-events` skill.

### A dequeued PR

On a PR that left the queue, `queue show` reads its last merge-queue exit and renders it:

```
PR #37823 was dequeued 24m ago

  Dequeue code:  CHECKS_FAILED
  Queue:         default
  Queued at:     46m ago
  Trigger:       merge queue internal
  Head SHA:      31b4a48

  The merge conditions cannot be satisfied due to failing checks

  - `@github-actions/all-greens`

  Failing checks:
    ✗ all-greens  failure
      https://github.com/Mergifyio/monorepo/actions/runs/…/job/…

  Fix the cause above, then comment `@mergifyio queue` on the pull request.
```

That is the engine's own explanation plus the failing checks **with their job-log URLs**: go straight to the failing job rather than hunting for it. The explanation is capped at 12 lines in compact mode; add `-v` for the whole thing (a `PR_DEQUEUED` reason embeds the full unmet-condition tree, which runs to dozens of lines). Its last line is the same for every code: take the way back from the [reason table](#dequeue-reasons-and-what-to-do-next) instead.

Under `--json`, `queue_leave` is the raw `action.queue.leave` event:

```bash
mergify queue show 1234 --json \
| jq '{dequeued, head: .queue_leave_head_sha, left_at: .queue_leave.received_at}
      + (.queue_leave.metadata // {}
         | {merged, dequeue_code, reason, queue_name, conflicting_files,
            conflicting_pull_request_numbers, conflict_resolution_advice,
            failing: [.unsuccessful_checks[]? | {name, state, log: (.details_url // .url)}]})'
```

- `dequeue_code`: why, per the [reason table](#dequeue-reasons-and-what-to-do-next); `reason`: the engine's explanation, in markdown.
- `unsuccessful_checks[].details_url`: **the failing CI job's log**.
- `conditions_evaluation`: the merge conditions as the batch last read them, for a PR dequeued because they stopped matching.
- `conflicting_files`, `conflicting_branch`, `conflicting_pull_request_numbers`, `conflict_resolution_advice`: a conflict, laid out without parsing `reason`. See [Conflicts](#conflicts).

`queue_leave_head_sha` (`Head SHA` in the human render) is the commit all of that describes. **Compare it with the PR's current head before reporting anything from it**: a dequeue is often *caused* by a push, so its failing checks routinely belong to a commit the PR no longer has.

```bash
mergify queue show 1234 --json | jq -r '.queue_leave_head_sha'   # 31b4a485b8ce…
gh pr view 1234 --json headRefOid -q .headRefOid                 # 340361aae580…  → superseded, stay quiet
```

### A queue request not in the queue yet

A queue request made with `mergify queue add`, `@mergifyio queue` or a rule's `queue` action enters the queue once the PR meets its queue rule's queue conditions, unless a hold below keeps it out. Until then `queue show` reports it as not in the queue: `queue_leave: null`, or the leave of an earlier session. A `command.queue` event newer than that leave (`mergify events --pr <PR> --since 90d --type command.queue --json`) shows a request was made since, but not whether it still waits nor on what. For that, read the `Mergify Merge Queue` check run, or the status comment, on the [GitHub side](#when-the-cli-cannot-answer). A request cancelled before the PR entered leaves no comment payload.

The check's title says what the request waits on. The status comment's payload reads `state: waiting`, and carries `queue_request_hold` while a hold keeps the request out, whatever its queue conditions say:

| Check title | `queue_request_hold` | What keeps the request out | What to do |
|---|---|---|---|
| `Waiting for queue conditions` | absent | Its queue conditions alone. The check's summary lists them, met or not; the status comment's payload lists none | Meet the unmet ones |
| `Waiting for the rest of the stack` | `kind: "rest_of_stack"`, `requested_pull_request`, `not_ready_members` | The stack enters the queue together, up to `requested_pull_request`, the highest member somebody queued: this PR itself when it waits on members below it. `not_ready_members` do not meet their queue conditions yet | Each of them has its own check saying what it lacks. When some sit above this PR, the status comment says how to merge it without them |
| `Waiting for #N to be queued` | `kind: "refused_stack_members"`, `refused_members` | Members below it that nothing will queue: its requester does not meet the `commands_restrictions` there, so the request does not reach them | Have someone the restrictions allow queue each of them (`mergify queue add <member>`), or change `commands_restrictions`. The status comment lists the restrictions left unmet |
| `Waiting to try again a commit GitHub refuses to merge` | `kind: "merge_refusals"`, `next_try_at` | GitHub refused to merge this commit several times for the same reason, so the queue tries it again at `next_try_at`, an ISO 8601 time, and not before | Queuing the same commit again does not bring the try forward. Fix what GitHub's reason says (the check's summary gives it), or push a new commit and queue the PR again: a new commit does not wait |
| `Waiting for the updated pull request to be evaluated` | `kind: "updated_head"`, nothing else | Mergify has just updated the PR's branch, and its queue conditions matched on the head the update replaced | Nothing: once Mergify reads the new head, the title becomes one of the others |

One hold shows at a time, the next once it clears. `Waiting for #N to be queued` names at most five members, `refused_members` all of them. A Mergify that predates `queue_request_hold`, on-premise installs among them, writes no such field: there the check's title alone names the hold, and queue conditions that all match do not mean the PR is about to enter.

## When the CLI cannot answer

Read the GitHub side when `mergify` is not installed, when it has no Mergify credential and your user cannot log in (see [below](#when-a-command-says-there-is-no-mergify-credential): ask them first), when `queue show` reports `dequeued: null`, and for a [queue request not in the queue yet](#a-queue-request-not-in-the-queue-yet).

### The status comment

`mergify[bot]` posts one status comment per queue session and edits it as the PR moves through the queue, so **read the last one**. It survives pushes. Read its hidden JSON, not its prose: the sentences are written for people and their wording changes, the JSON is a versioned schema.

A comment carries up to two blocks. The newer one is a single line, its `<`, `>` and `&` written as the JSON escapes `<`, `>` and `&`, which a JSON parser reads back:

```
<!-- mergify:report {"schema": "mergify.report/2", "kind": "merge_queue.status", "state": "dequeued", ...} -->
```

The older one, which an older Mergify (on-premise installs) writes alone, sits between two marker lines:

```
<!---
DO NOT EDIT
-*- Mergify Payload -*-
{"version": 1, "state": "dequeued", "queue_rule_name": "default", ...}
-*- Mergify Payload End -*-
-->
```

Read the first when it is there, the second otherwise. No other Mergify comment carries either block, so it also picks the status comment out of the others:

```bash
gh api --paginate --slurp "repos/$REPO/issues/$PR/comments" \
| jq '[.[][] | select(.user.login == "mergify[bot]") | .body
       | (capture("<!-- mergify:report (?<json>\\{.*\\}) -->") | .json | fromjson)
         // (capture("-\\*- Mergify Payload -\\*-\\n(?<json>.*)\\n-\\*- Mergify Payload End -\\*-")
             | .json | fromjson)]
      | last'
```

`null` means no comment on the PR carries either. `--paginate` matters: the endpoint returns 30 comments per page and the newest are on the *last* page, so without it `last` silently hands you a stale status comment (or none) on any PR with real discussion. `--slurp` collects the pages into an array of arrays, hence `.[][]` to flatten, and is incompatible with `-q`, so the filter goes through `jq` instead.

Ignore keys you do not know: new ones are added without changing `schema` or `version`. Both blocks share these fields:

| `state` | Meaning |
|---|---|
| `waiting` | A queue request was made, but the PR has not entered the queue yet. `queue_request_hold`, when there, names what holds it out: see [A queue request not in the queue yet](#a-queue-request-not-in-the-queue-yet). `required_conditions` is empty: the check run lists the queue conditions |
| `checking` | In the queue. `step` says what the queue is doing with it: `checks_running`, `preparing`, `waiting_for_batch`, `waiting_for_checks_slot`, `waiting_for_scope_capacity`, `waiting_for_bisection`, `waiting_for_held_stack_predecessor`, `waiting_for_previous_batches`, `waiting_for_schedule`, `conflict_deferred`, `ready_to_merge`, … Past the next batch, `step` reads `waiting_for_checks_slot` where a scope's capacity or a bisection holds the PR, which `mergify queue show --json` names |
| `paused` | In the queue, and the queue is paused: `pause.reason`, `pause.since` |
| `frozen` | In the queue, its batch held by a freeze: `freeze.name`, when a single freeze holds it |
| `bisecting` | Its batch failed and is being split to find the PR that broke it: round `bisection.round` of `bisection.max_rounds` |
| `merged` | Merged by the queue, at `left_at` |
| `dequeued` | Left the queue without merging, at `left_at`. Why is in `dequeue_reason` |

A `state` missing from this table is newer than this skill: use `mergify queue show <PR>` for it.

`dequeue_reason`, on a `dequeued` payload whose reason has a named code: `code` (the `dequeue_code` of the [reason table](#dequeue-reasons-and-what-to-do-next)), `label` (the code in words), `message` (the reason in one sentence), `checks` (the failing checks' names, at most 10) and `checks_count` (how many failed in all), `by` (who removed it, for a removal by hand, when known), `conditions` (the merge conditions when it left, for a PR dequeued because they stopped matching; each node has `description`, `match` and `subconditions`).

The other shared fields: `queue_rule_name`, `queued_at`, `estimated_time_of_merge` (while queued, to the minute), `speculative_check_pr` (the draft PR running its checks, when there is one), `required_conditions` (the merge conditions while its checks run, same nodes as above), `blocked_by` (the PRs it waits on: for `waiting_for_bisection`, the PRs of the failed batches; for `waiting_for_held_stack_predecessor`, the held PRs it is stacked on), `queue_request_hold` (on a `waiting` payload, what holds the request out), `checks` (`attempt`, `max_attempts`, `timeout_at`) and `batch` (`size`, `target`, `max`, `proceeds_at`) while it waits for a batch to fill.

Only the `mergify.report/2` block has these:

- `failing_checks[]`: `name`, `result`, and `url`, **the job log**, else the check; `failing_checks_count` counts them all.
- `notes[]`: what the comment says besides the state, each a `title` and `lines` in markdown: the reason, whether the failure is the PR's own, and the ways back under `To get back in the queue`.
- `waiting_for`: the unmet conditions, then whatever else it waits for, one markdown line each.
- `timeline[]`: its steps so far, each `title`, `status` (`done`, `failed`, `current`, `pending`, `stopped`, `merged`), `at` in `time_zone`, and `depth` for a step inside the one above.
- `pull_request`, `heading`, `summary`, `links.dashboard`.

The older block has no job-log URLs: get them from `queue show` or the API below.

Caveats:

- The comment can be turned off per repository (`merge_queue.status_comments: none`, or `outcomes` to post only when the PR leaves the queue). Absence of a comment does not prove the PR was never queued.
- A comment too long for GitHub drops the condition trees from the `mergify.report/2` block (`required_conditions` empty) and keeps them in the older block beside it, or drops its blocks altogether. A queue request cancelled before the PR entered the queue rewrites its comment without them. The filter above skips a comment with no block, so its `last` can be an older session's: `mergify queue show <PR>` has no such gap.

### The `Mergify Merge Queue` check run

The check-run **title** names the state, and its summary is the full queue report:

```bash
SHA=$(gh pr view $PR --repo $REPO --json headRefOid -q .headRefOid)
gh api "repos/$REPO/commits/$SHA/check-runs" \
  -q '.check_runs[] | select(.name=="Mergify Merge Queue") | {conclusion, title: .output.title, summary: .output.summary}'
```

| `output.title` | State |
|---|---|
| `Dequeued — <reason>` (conclusion `neutral`) | Dequeued, reason in the title |
| `Dequeued from merge queue` (conclusion `neutral`) | Dequeued, but the reason did not resolve to a named code |
| `Merged via merge queue` (conclusion `success`) | Merged by the queue |
| `Waiting for queue conditions` | Not in the queue: it does not meet its queue conditions yet, whether or not someone queued it. The summary lists them |
| `Waiting for the rest of the stack`, `Waiting for #N to be queued`, `Waiting to try again a commit GitHub refuses to merge`, `Waiting for the updated pull request to be evaluated` | Not in the queue: a queue request held out by what the title names. See [A queue request not in the queue yet](#a-queue-request-not-in-the-queue-yet) |
| `Checks …`, `In merge queue` | In the queue |

Caveat: the check run lives on the **head SHA it was written against**. If the dequeue was caused by a push (`PULL_REQUEST_UPDATED`, `DRAFT_PULL_REQUEST_CHANGED`), the current head has a *fresh* check run and the dequeue report sits on the previous SHA: read the status comment instead. `gh pr view --json statusCheckRollup` returns a null `title`: go through `gh api .../check-runs` as above.

### The API, without the CLI

The API the CLI reads answers the same, for a Mergify token without the `mergify` binary, or one that can read the activity log where the CLI's could not (`dequeued: null`): `GET /v1/repos/{owner}/{repo}/merge-queue/pull/{number}` (404 when the PR is not in the queue), `GET /v1/repos/{owner}/{repo}/merge-queue/status`, and `GET /v1/repos/{owner}/{repo}/logs`.

`MERGIFY_TOKEN` must hold a Mergify token: a GitHub token is being
dropped from the Mergify API. When it is unset and `mergify` is installed, the recipe takes the
credential `mergify auth login` stored, from `mergify auth token`. Never run
`mergify auth token` on its own: it prints your user's credential into the
transcript.

```bash
REPO=owner/repo
PR=1234
FROM=$(date -u -d '90 days ago' +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -v-90d +%Y-%m-%dT%H:%M:%SZ)

curl -sS -H @- \
  "https://api.mergify.com/v1/repos/$REPO/logs?pull_request=$PR&event_type=action.queue.leave&received_from=$FROM" <<EOF |
Authorization: Bearer ${MERGIFY_TOKEN:-$(mergify auth token)}
EOF
jq 'if .events == [] then "no leave event in window — never queued (or aged out)"
      else .events[0].metadata
           | {merged, dequeue_code, reason,
              failing: [.unsuccessful_checks[]? | {name, state, details_url}]}
      end'
```

The header goes through standard input and the token is expanded only inside it, so the key stays out of the process list and `set -x` traces. Two traps make `/logs` silently return nothing: the window defaults to the *last 24 hours*, so always pass `received_from`; and it may not span more than 93 days (`422`).

## Dequeue reasons and what to do next

`dequeue_code` values and the action they call for. For a code not listed here, read the reason Mergify gives (`reason` on the leave event, `dequeue_reason.message` in the status comment's JSON) and the ways back the status comment lists under `To get back in the queue` (its `notes` in the `mergify.report/2` block), rather than guessing.

| `dequeue_code` | What happened | What to do next |
|---|---|---|
| `PR_MERGED` | Merged by the queue | Nothing — this is success |
| `PR_MANUALLY_MERGED` | Merged outside the queue | Nothing |
| `CHECKS_FAILED` | Required checks failed on the merge commit | Read `unsuccessful_checks[].details_url`, fix the CI, push the fix, then requeue with `mergify queue add <PR>` (see [After pushing](#after-pushing)). If it was flaky, requeue as-is with `mergify queue add <PR>` (or `@mergifyio queue`) |
| `CHECKS_TIMEOUT` | `checks_timeout` elapsed before conditions were satisfied | Check the reason's details: checks that **never reported** mean the check names in your conditions don't match what CI publishes (fix the config, not the PR). Checks **still running** mean CI is too slow or stuck |
| `PULL_REQUEST_UPDATED` | A new commit reached the PR's head while it was queued: a push, a rebase, GitHub's Update branch | Requeue with `mergify queue add <PR>` once the branch is final; a PR queued by a rule comes back on its own. Before the next push to a queued PR, see [Pushing to a queued PR](#pushing-to-a-queued-pr) |
| `DRAFT_PULL_REQUEST_CHANGED` | The queue's draft/batch PR got commits Mergify did not create | Never push to the merge-queue draft branch. Requeue the original PR |
| `CONFLICT_WITH_BASE_BRANCH` | The PR conflicts with its base branch | Read the conflicting files in the reason, then see [Conflicts](#conflicts) before resolving by hand |
| `CONFLICT_WITH_PULL_AHEAD` | The PR conflicts with a PR ahead of it in the queue | If the reason names PRs ahead, wait for them: once one merges, handle it as a conflict with the base branch; if they leave the queue unmerged, requeue as-is. If it says none of them changes the conflicting files, handle it as a conflict with the base branch now. See [Conflicts](#conflicts) |
| `BRANCH_UPDATE_FAILED` | Mergify could not update the PR's head branch | Read the reason details, update the branch yourself, requeue |
| `BASE_BRANCH_MISSING` / `BASE_BRANCH_CHANGED` | The base branch is gone or changed | Retarget the PR to a live base branch, then requeue |
| `PR_MANUALLY_DEQUEUED` | A human removed it (command, dashboard, or API) | The reason names who and how. Requeue only once you know why they pulled it |
| `PR_DEQUEUED_AS_CULPRIT` | Someone [named it](#naming-the-prs-that-broke-a-batch) as having broken its batch | Fix the PR and push the fix before requeuing it: requeued as it is, it breaks its next batch too |
| `PR_DEQUEUED` | Queue conditions stopped matching | Look at the conditions in the report; fix the PR or requeue |
| `DROPPED_BY_BISECTION_ELIMINATION` | Bisection blamed other PRs and dropped this one untested | It is unproven, not known-broken. Requeue to test it on its own |
| `STACK_PREDECESSOR_DEQUEUED` | A predecessor in the same stack was dequeued | Fix the predecessor, requeue the stack |
| `QUEUE_RULE_MISSING` / `CONFIGURATION_CHANGED` | The config changed under the queued PR | Fix `.mergify.yml` (see the `mergify-config` skill), then requeue |
| `INCOMPATIBILITY_WITH_BRANCH_PROTECTIONS` | Queue settings clash with branch protections | Reconcile the repository's branch protections with the queue config — requeuing alone will not help |
| `UNPROCESSABLE_PULL_REQUEST` | Too many check runs, comments, or files for Mergify to process | Shrink the PR |

**Not every code means the PR left the queue.** These reasons interrupt the *checks* and the PR **stays queued** — do not treat them as a dequeue and do not requeue:

`PR_AHEAD_DEQUEUED`, `BATCH_AHEAD_FAILED`, `PR_WITH_HIGHER_PRIORITY_QUEUED`, `MERGE_QUEUE_RESET`, `SCHEDULED_FREEZE_STATUS_CHANGED`, `SPECULATIVE_CHECK_NUMBER_REDUCED`, `INTERMEDIATE_RESULTS_SKIPPED`, `CHECKS_RETRIED`, `BATCH_SCOPES_CHANGED`, `SCHEDULE_BLOCKED_AHEAD_YIELDED`, `PR_CHECKS_STOPPED_BECAUSE_MERGE_QUEUE_PAUSE`

They arrive as `abort_code` on an `action.queue.checks_end` event (with `aborted: true`) rather than as `dequeue_code` on a leave event, and the check-run title reads `Checks restarted — …` or `Checks aborted — …` rather than `Dequeued — …`. The authoritative test for "did it actually leave the queue" is an `action.queue.leave` event with `merged: false` — not the presence of a code from this list.

### Conflicts

A conflict reason lists the files the merge stopped on under `Conflicting files:`. A file followed by `(<strategy> declined: both sides changed <name>)` was handed to a conflict resolver, which found both sides changing the same thing; `(<strategy> could not read it)` means it could not parse the file. A file with nothing after it was handed to no resolver.

Then look for `conflict_resolvers` in the repository's Mergify configuration (see the `mergify-config` skill):

- **No `conflict_resolvers`, or no entry covering the listed files**: the conflict is the author's to settle. Update the PR with its base branch (merge or rebase), resolve the conflicts, push, and requeue — a PR queued by a rule comes back on its own once updated, one queued with a command needs `mergify queue add <PR>` again. If the reason adds that automatic conflict resolution can merge a conflict like this one, tell the user: `conflict_resolvers` settles such conflicts from then on, but adding it is the repository's choice, not a step to unblock one PR.
- **An entry covers them**: first fetch the PR's head. When the queue rule merges or squashes and the entries settle every conflict, Mergify pushes the merge into the PR itself, so there may be nothing left to resolve. Otherwise what the reason lists is a conflict the strategies declined or could not reach: resolve those files by hand as above. A queue rule with `merge_method: rebase` resolves nothing, whatever the entries say.

## Checking Queue Status

Use `mergify queue status` to see the current state of the merge queue:

- **Batches**: groups of PRs being tested together, shown with their CI status and ETA
- **Forming**: batches still collecting PRs (`○`), shown with their queue rule, scopes (or `all scopes` for a barrier), how many PRs they hold out of the rule's batch size, and when they start at the latest. A forming batch holds no place in the merge order yet: it has no id, runs no CI, and is not part of the batch tree. A PR in it shows `Waiting for mergeability check...` in `queue show`
- **Waiting PRs**: PRs queued but not yet in a batch, shown with priority, queue time, ETA and, last, why each waits, worded from its `waiting_reason`: `waiting for a checks slot`, `waiting for #12 to enter a batch (it is stacked on it)`. The line ends without it when the API states no reason, or a code newer than the CLI (`--json` has the code). PRs in a forming batch are listed under Forming instead; `--json` still lists them in `waiting_pull_requests` too
- **Pause state**: whether the queue is paused and why

Use `--json` when you need to parse the output programmatically.

## Inspecting a PR in the queue

Use `mergify queue show <PR_NUMBER>` to check why a PR is stuck or how it's progressing:

- **Position**: where the PR sits in the queue
- **Priority**: which priority rule matched
- **CI timeout**: when the queue will give up on the PR's checks (`-` when no timeout is configured) — watch this to catch a `CHECKS_TIMEOUT` before it fires
- **Waiting**: why no batch holds it yet, in the same words as its line in `queue status`; `-` in a batch, or when the API states no reason or a code newer than the CLI. A wait for a base branch and a conflict with the queue's branch also say what to do, since nothing in the queue lifts them
- **CI state**: whether checks are passing, pending, or failing
- **Conditions**: which conditions are met and which are blocking
- Use `-v` (verbose) for the full checks table and conditions tree

`-v` lists check **names and states only — no links to the CI jobs**. `--json` is a raw passthrough of the API payload and carries them: `mergeability_check.checks[].details_url`, and `waiting_reason` as codes (see [Reading a PR's status](#1-the-pr-mergify-queue-show-pr---json)), plus `queue_rule`, the resolved queue rule config. Once the PR has left the queue, the human render prints the failing checks' URLs too.

## Queue States

| State | Meaning |
|-------|---------|
| `running` | Batch is actively running CI |
| `preparing` | Batch is being set up |
| `bisecting` | Batch failed, bisecting to find the culprit. When someone already knows it, see [Naming the PRs that broke a batch](#naming-the-prs-that-broke-a-batch) |
| `failed` | Mergify could not prepare the batch for testing, or its checks failed: the batch leaves the queue and its PRs have to be fixed |
| `waiting_for_later_batch` | CI failed for this batch, and Mergify waits for the nearly done batch tested on top of it: that batch's success merges both, its failure has this one handled as any failed batch |
| `merged` | PRs in this batch have been merged |
| `waiting_for_merge` | CI passed: the batch merges once the batches ahead of it have merged |
| `waiting_for_previous_batches` | Held while Mergify identifies the cause of a failure, which may lie in the batches ahead. Either the batch has not started its checks yet, or they failed (`failure`): if a batch ahead then fails, this one is tested again without that batch; if they pass, the failure is its own |
| `waiting_for_batch` | Deprecated: no batch in `batches` carries it. A batch still filling is listed in `forming_batches`, and a PR waiting in one has `waiting_for_batch` as its `waiting_reason` |
| `waiting_for_requeue` | A batch ahead failed: this batch is requeued and tested again against the updated queue |
| `waiting_schedule` | The batch's merge conditions are met except a schedule condition: it continues once the schedule allows it |
| `waiting_for_checks_slot` | Ready to be tested, but every parallel checks slot is taken |
| `frozen` | CI passed, but a scheduled freeze holds the merge: `freezes` names it. A paused queue is not a state of its batches: read `pause` in `mergify queue status --json` |

## Pausing and Unpausing

Pause the queue to temporarily halt all merges (e.g., during incidents or deployments):

```bash
mergify queue pause --reason "production incident — halting merges"
mergify queue unpause
```

- Pausing does **not** cancel running CI — it prevents new merges from starting
- The reason is visible to all team members in the queue status
- Use `--yes-i-am-sure` to skip the confirmation prompt in scripts
- In a GitHub Actions job granted `id-token: write`, with no `MERGIFY_TOKEN`, the command uses the job's ID token: it needs a trust policy of the organization granting `merge_queue_pause=write` (`mergify oidc trust-policies`, the `mergify-ci` skill)

## Troubleshooting

**PR not entering the queue:**
- Make sure the PR was queued: run `mergify queue add <PR>` (or post `@mergifyio queue` and confirm Mergify reacted with 👍 on the comment)
- Do not assume the queue command never landed: `queue show` tells a PR that was queued and dequeued apart from one that never entered
- A request waits until the PR meets its queue rule's queue conditions, and while a hold keeps it out: the rest of its stack, members below it that nothing will queue, a commit GitHub refuses to merge, or Mergify's update of its branch. The CLI reports neither yet: read the check's title, or the status comment's payload, on the GitHub side, see [A queue request not in the queue yet](#a-queue-request-not-in-the-queue-yet)
- Once it is in the queue, `mergify queue show <PR_NUMBER> -v` shows its merge conditions, met and unmet

**PR stuck in queue:**
- Check CI state and why no batch holds it yet: `mergify queue show <PR_NUMBER> --json` (`mergeability_check`, `waiting_reason`)
- If checks are failing, their job logs are in `mergeability_check.checks[].details_url`
- What its batch is doing, and whether the queue is paused and why: `mergify queue status --json` (see [Its batch and the queue](#2-its-batch-and-the-queue-mergify-queue-status---json))

**PR disappeared from the queue:**
- `mergify queue show <PR_NUMBER>` — it says whether the PR was dequeued, merged by the queue, or never queued, and prints the dequeue code, the reason, and the failing checks' URLs
- Never assume "not in the merge queue" means "never queued": read the headline (or `dequeued` under `--json`) before telling anyone to requeue
- Then act per the [reason table](#dequeue-reasons-and-what-to-do-next)

**Queue moving slowly:**
- Check for failing batches that trigger bisection: `mergify queue status`
- Bisecting batches test PRs individually, which is slower than batch merging

## When a command says there is no Mergify credential

`no Mergify credential found` means neither `--token`, `MERGIFY_TOKEN` nor a stored login gave the CLI a credential. Stop and ask your user to log in:

- Don't run `mergify auth login` yourself. It prints a URL and a code, then waits until a person approves it in a browser: you cannot finish it, and the tool call hangs.
- In Claude Code, ask them to type `! mergify auth login` at the prompt. Elsewhere, ask them to run `mergify auth login` in their own terminal.
- Wait until they say it's done, then run the same command again.
- Don't look for the answer somewhere else (the GitHub API, the PR's comments) without asking them first.

## When a command or flag is missing

If `mergify` rejects a command or flag this skill names, the CLI is probably older than the skill: follow the `mergify-cli-upgrade` skill.
