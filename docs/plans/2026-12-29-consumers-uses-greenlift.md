---
status: in-progress
branch: prog/relais-modularise/sharp-hazel-consumers-repoint-uses-lines-to-greenharness-gre
repos: [relais, greenbelay, greengate, greenrack, greencrag, greenspotter, greensummit, greentopo, grh, skills, beacon-sender, dotfiles, fleet-lsp]
ticket: relais:relais-modularise/sharp-hazel-consumers-repoint-uses-lines-to-greenharness-gre
adrs: [decisions:ADR-0076]
plan-id: p-01MB0EMG9W3QF6N1WBTGJK87KN
---

# Consumers repoint uses lines to greenharness greenlift

## Review panel

👉 **Decide:** none — approve if the same refs under the new owner, proven on main after a greenbelay canary, are enough.
**Changed by review:** post-merge checks (PR CI runs neither line); 19-line census; greenbelay canary and rollback.
📍 13 repos · 2 phases · next: Phase 1: greenbelay canary PR. Panel: backend, platform (sonnet-5-6); codex (high).
**Verdicts:** 2 approve-with-changes; 2 carried; words 658 → 765 (×1.16); codex: 1 carried.

## Goal

The relais repository moved to `greenharness/greenlift` (urban-timber). Twelve
fleet repositories still call its shared CI through the old name, and resolve
only through GitHub's redirect, which breaks if anything is ever created at
`fredericrous/relais`. Repoint every `uses:` line to `greenharness/greenlift`,
same ref, so nothing changes but the path.

## Picture

```
 consumer ci.yaml / rerun-unstarted.yaml
   before: fredericrous/relais/...@<ref>  --redirect-->  greenlift
   after:  greenharness/greenlift/...@<ref> ---------->  greenlift
```

Today each consumer reaches greenlift through GitHub's redirect; after, it
names the repository directly, at the same ref.

## Census (default branch on GitHub, 2026-12-29)

Every non-archived, non-fork repository of `greenharness` and `fredericrous`
(44), each YAML file under `.github/`, `.forgejo/`, `.gitea/`, read through the
GitHub API:

| Repository | `rerun-unstarted.yaml` (`@main`) | `ci.yaml` `main-tests@1d7f0fc4` |
|---|---|---|
| greenharness/greenbelay | yes | yes |
| greenharness/greenrack | yes | yes |
| greenharness/greencrag | yes | yes |
| greenharness/greenspotter | yes | yes |
| greenharness/greentopo | yes | yes |
| greenharness/grh | yes | yes |
| fredericrous/fleet-lsp | yes | yes |
| greenharness/greengate | yes | no |
| greenharness/greensummit | yes | no |
| greenharness/skills | yes | no |
| greenharness/beacon-sender | yes | no |
| fredericrous/dotfiles | yes | no |

greenlift itself calls its action by local path; homelab's hits are identity
strings and docs, not `uses:` lines, and belong to genial-violin.

## Behaviour

- `uses: fredericrous/relais/.github/workflows/rerun-unstarted.yaml@main`
  becomes `uses: greenharness/greenlift/.github/workflows/rerun-unstarted.yaml@main`.
- `uses: fredericrous/relais/.github/actions/main-tests@1d7f0fc4814d81a116738917d61e7e4d0089875d # relais main, 2026-12-26`
  becomes the same SHA under `greenharness/greenlift`, comment `# greenlift main, 2026-12-26`.
  The SHA is kept: the only later change to the action (fc97f25d73) is a comment.
- Both targets exist at those refs in `greenharness/greenlift` (checked:
  `.github/workflows/rerun-unstarted.yaml` on main, `.github/actions/main-tests/action.yaml`
  at 1d7f0fc4).

## Phases

- [ ] Phase 1 — repoint and merge each consumer: Per repository: a worktree from `origin/<default>` on this branch name; in
  `.github/workflows/rerun-unstarted.yaml` and `.github/workflows/ci.yaml` the
  `sed` replacement; this plan copied to
  `docs/plans/2026-12-29-consumers-uses-greenlift.md` when the repository has a
  `docs/plans/`; a grep asserting no `fredericrous/relais` left in a `uses:` line
  and one `greenharness/greenlift` line per old one; the repository's own
  pre-push gates; push; PR.
  Each PR touching `.github/workflows/ci.yaml` and
  `.github/workflows/rerun-unstarted.yaml` is merged on green CI
  (`merge-when-green`). PR CI runs neither changed line (`main-tests` is
  push-to-main only; `rerun-unstarted` runs from the default branch), so both
  are checked after the merge, as Verification says. greenbelay merges first as
  the canary (it has both lines); the others merge once its main checks pass.
  A failure is reverted before any further merge.
- [ ] Phase 2 — close the ticket: relais: `docs/plans/2026-12-29-consumers-uses-greenlift.md` and the ticket's
  Resolution in
  `docs/programmes/relais-modularise/sharp-hazel-consumers-repoint-uses-lines-to-greenharness-gre.md`,
  `status = "closed"`.

## Verification

- Re-run the census: 0 `uses:` lines naming `fredericrous/relais` across the 44
  repositories, and 19 naming `greenharness/greenlift` in the 12 consumers (12 at `@main`, 7 at `@1d7f0fc4`).
- Each consumer PR's CI green, merged.
- All 12, after the merge: the first `Rerun unstarted jobs` run created once CI completes is not `startup_failure`, and `gh api repos/<repo>/actions/runs/<id> --jq '.referenced_workflows[].path'` names `greenharness/greenlift`.
- The 7 with `main-tests`: on the merge commit's push run, the `main-tests` job downloads `greenharness/greenlift@1d7f0fc4` and succeeds. Where the job is skipped (maintenance mode), `gh api 'repos/greenharness/greenlift/contents/.github/actions/main-tests/action.yaml?ref=1d7f0fc4814d81a116738917d61e7e4d0089875d'` returns the file, and the Resolution says the line has not run.

## Non-goals

- No other rename in the consumers (`relais` binary names, comments, docs stay).
- No bump of the pinned SHA beyond what the ticket needs.

## Rollback

Per repository, `git revert` the merge through a PR: the old path resolves
through the redirect again. No data is written that a revert would lose.

## Code review

- relais: none — markdown only
- greenbelay: platform (backend left out: a path-only `uses:` change, no service code)
- greengate: platform (backend left out: a path-only `uses:` change, no service code)
- greenrack: platform (backend left out: a path-only `uses:` change, no service code)
- greencrag: platform (backend left out: a path-only `uses:` change, no service code)
- greenspotter: platform (backend left out: a path-only `uses:` change, no service code)
- greensummit: platform (backend left out: a path-only `uses:` change, no service code)
- greentopo: platform (backend left out: a path-only `uses:` change, no service code)
- grh: platform (backend left out: a path-only `uses:` change, no service code)
- skills: platform (backend left out: a path-only `uses:` change, no service code)
- beacon-sender: platform (backend left out: a path-only `uses:` change, no service code)
- dotfiles: platform (backend left out: a path-only `uses:` change, no service code)
- fleet-lsp: platform (backend left out: a path-only `uses:` change, no service code)

## Full reviews (reference)

Round 1, both approve-with-changes, all applied: backend (32k, 56 s): PR CI
runs neither changed line [high], census should expect 19 new lines, merge
Phases 1 and 2. platform (30k, 36 s): the same [high], canary merge first,
rollback.

Round 2, both approve-with-changes, every round-1 finding resolved (backend
17k, platform 24k).

Carried into implementation:

1. backend: gate the other 11 merges on greenbelay's two post-merge checks
   (the rerun run's `referenced_workflows` and `main-tests`), not on CI alone.
2. platform: greencrag's and greentopo's `rerun-unstarted.yaml` trigger on
   `Release`, not CI: no run follows the merge; the Resolution says the line
   has not run, and that the target file exists on greenlift's main.
3. codex: check the `greensummit/main-tests` commit status on the merge sha
   (its `target_url` is this push run), not only the job's success.

codex (high effort): approve-with-changes, one medium finding, carried.

<!-- panel: repos=relais,greenbelay,greengate,greenrack,greencrag,greenspotter,greensummit,greentopo,grh,skills,beacon-sender,dotfiles,fleet-lsp adds= reviewers=backend,platform body-sha=58473c6fad6f -->
