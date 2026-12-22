---
status: done
branch: prog/follow-ups/t24-forgejo-status-list-drops-rows
repos: [dotfiles]
adrs: []
ticket: skills:follow-ups/t24-forgejo-status-list-drops-rows
plan-id: p-01MAFQF2XF7EKMF6G26F9Q0FXC
---
# Forgejo checks read every page

## Review panel

👉 **Decide:** none — `/status`, read whole, replaces `/statuses`; decided-by: agent (ADR-0080).
📄 Full reviews: [reviews](2026-12-22-forgejo-checks-read-every-page.reviews.md)
📍 dotfiles · 1 phase · next: Phase 1. Panel: backend (sonnet), codex.
**Changed by review:** curl must exit 0 before a verdict; the install names its source; failures are tested on page 3.
**Verdicts:** 1 approve; codex approve-with-changes, all fixed, backend re-approved; words 565 → 761 (×1.35), the growth being fixes to unverifiable checks.

## Picture

```
/statuses  one row per transition, ORDER BY created_unix (seconds, ties)
   page 1 | page 2 | ...   a tied row can move: one twice, one never
/status    one row per context, ORDER BY max(index) (unique)
   page 1 | ... | empty    all read -> GREEN / PENDING / RED
   a context twice -> PENDING (RED if one is red)
   a page failed, or page 6 not empty -> UNREADABLE
```

The picture shows why paging `/statuses` can lose a row and paging `/status`
cannot, unless a check reports between two reads.

## Goal

An agent that polls a Forgejo PR with the `forgejo-recipes` skill gets the
real verdict. On homelab PR #2426 it read a finished `kube-linter` as
`pending` for good, because the list it paged had lost the final row.

## Non-goals

- `greengate ship`, which already reads `/status` page by page (f85).
- The rest of the skill, the client certificate (homelab t182), and any
  other tool's Forgejo reader.

## Code review

- dotfiles: none — one markdown template; its embedded shell and Python block is run as published by the Verification below

## Behaviour

"Poll the checks" reads `/commits/<sha>/status?limit=50&page=[1-6]`, keeps
one row per context and prints the red and pending contexts, then one verdict
line:

- `GREEN n contexts`: every context is `success` or `skipped`.
- `RED`: at least one is another terminal state.
- `PENDING`: one is pending, there are no contexts yet, or a context came
  twice. A context that reports between two page reads moves to the top and
  shifts the pages, so a row repeats and another may be missing.
- `UNREADABLE` on stderr, exit 1: curl failed on any page (its output is
  collected first, and nothing is parsed unless it exits 0), or the sixth page
  is not empty (more than 250 contexts).

The text says that without `page` and `limit` the endpoint returns only the
first 30 contexts and never more than 50 a page, that the roll-up `state` and `total_count` cover one page only, and
why `/statuses` is not used. The `$CURL` string becomes a function `fj`: zsh
does not split a string into words, so the published recipe does not run in
the Bash tool. `fj` sets `--max-time 30`, so a stalled page fails instead of
hanging the poll. The merge recipe calls `fj` too. The job-log section's pointer
to `/statuses` names `/status`.

## Phases

- [x] Phase 1 — rewrite the recipe: `dot_claude/skills/forgejo-recipes/SKILL.md.tmpl`

After the merge, the agent renders this one skill file from the merged commit
into `~/.claude`: `chezmoi --source <worktree at the merge commit> diff`, then
`apply`, on that path only, because the live checkout is on another session's
branch. The installed file must then contain `fj()`. An apply from the live
checkout before it holds the merge would put the old text back.

## Decision log

- 2026-12-22 — use `/status`, decided-by: agent (ADR-0080). In Forgejo 15.0.11
  `CommitStatusOptions.ToOrders` defaults to `created_unix DESC` with no tie
  breaker, while `GetLatestCommitStatus` groups by context and orders by
  `max(index)`, unique per commit.
- 2026-12-22 — a fixed range of six pages, not a loop to the first empty page:
  curl expands the range itself, and the empty last page proves the end.
- 2026-12-22 — the merge command gets `--max-time 300` and a paragraph on `HTTP 000`
  and 405, because on the throwaway forge a merge cut off by the client at 30 s was
  aborted, and the pull request then answered 405.

## Verification

- The recipe's own block, taken from the rendered skill, run under zsh against
  a throwaway Forgejo 15.0.11 with 120 contexts on one commit → `GREEN 120`;
  on a second commit, one context posted first as pending, then 119 successes
  (so it sits on page 3) → `PENDING` naming it; on a third, the same with
  failure → `RED` naming it; a commit with no status → `PENDING 0`; the same
  endpoint without `page` and `limit` → 30 rows, and with `limit=50` alone → 50. Only the API base, SHA and token differ
  from the published block.
- The block with a bad token, or on a commit with 251 contexts → `UNREADABLE`,
  exit 1. The block with `fj` replaced by a stub that prints six valid pages
  and exits 28 → `UNREADABLE`, exit 1; a stub whose pages repeat a context →
  `PENDING`, and `RED` when either copy is a failure.
- The head-SHA and merge commands, run with `fj` against a PR on the throwaway
  Forgejo → the head SHA is printed; the merge answers `HTTP 200` and the PR
  reads merged.
- `make check` passes (it renders the template).
- Not possible today: a run against the real forge. Its client certificate
  expired on 2026-12-22 (homelab t182). The ticket holds the live reading of
  the endpoint: 46 of 46 contexts.

Observed (`attestations/c7c1c0c460f2`), Forgejo 15.0.11 on loopback:

- `GREEN 120 contexts`; `pending oldest` then `PENDING 120`; `failure oldest`
  then `RED 120`; no status → `PENDING 0`; 251 contexts, a bad token and the
  exit-28 stub → `UNREADABLE`, exit 1; a repeated context → `PENDING`, and `RED`
  when either copy failed. Statuses were seeded in the database from one row
  posted through the API, since a post took 0.7 s.
- No `page` and no `limit` → 30 rows; `limit=50` alone → 50; `limit=100` → 50.
  The roll-up read `success` on the commit whose page 3 held the failure.
- Head SHA printed. Merge: 405 on the pull request left stuck by a cut-off
  merge, then `HTTP 200`, merged, on a fresh one.
- `make check` passes.
- Besides base, SHA and token, `fj` ran without its client-certificate flags, as
  the throwaway forge has no mTLS.
- The lost row was not reproduced: 138 tied rows on SQLite came back distinct.
  The cause rests on the Forgejo source and on PR #2426.

## Implementation review

- implementation-review (opus, 30k tokens, 42 s): approve-with-changes; four findings, all in this plan's record, fixed here. No code changed.

## Outcome

The recipe reads every page of `/status` and prints one verdict. It also runs in
zsh now, which the `$CURL` string did not.

<!-- panel: repos=dotfiles reviewers=backend,codex body-sha=57b05724d92c -->
