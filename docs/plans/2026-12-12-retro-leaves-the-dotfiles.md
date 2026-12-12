---
status: done
branch: prog/scheduled-retro/t04-move-the-retro
repos: [chezmoi]
adrs: [ADR-0107]
ticket: decisions:scheduled-retro/t04-move-the-retro
plan-id: p-01M9M2H3NWGJS23GXNY8H21534
---
# The weekly retro leaves the dotfiles

## Review panel

👉 **Decide:** none — approve if the dotfiles should drop the old retro once the workflow part carries it.
📍 chezmoi · 1 phase · 1 PR · 2 steps for you · next: Phase 1. Panel: backend (sonnet); codex: skipped in a programme run.
**Changed by review:** the dry-run claim, the real-machine check, the install-then-apply order, the picture.
**Verdicts:** approve-with-changes in rounds 1 and 2; 4 carried; remove 0, merge 0.

📄 Full reviews: [retro-leaves-the-dotfiles.reviews.md](2026-12-12-retro-leaves-the-dotfiles.reviews.md)

## Picture

```
before: dotfiles hold script, plist, load script
        -> launchd job, Mondays 08:57
after : grh install workflow
        -> retro-weekly from skills v0.37.0
        -> launchd job
dotfiles keep nothing of it; one apply
(run_once_before bootout, then
.chezmoiremove) unloads and deletes
the old job
```

The picture shows the schedule's owner changing from this repository to the workflow part.

## Goal

The retro and its schedule install from the workflow part (grh, skills
release), so the dotfiles carry no copy of the script, its plist or its load
script, and the old job does not fire beside the new one.

## Non-goals

- Running `grh install workflow` from chezmoi: the person installs the part, before
  or right after this apply; between the two there is no retro, so not across a Monday 08:57.
- Any change to the retro's content.

## Code review

- chezmoi: none — chezmoi source files and a shell one-liner, no reviewed file type

## Behaviour

- The script, its plist template and its load script are removed from the source.
- `.chezmoiremove` lists the two old targets, so `chezmoi apply` deletes them.
- A `run_once_before` script on macOS boots out `com.fredericrous.retro-weekly`
  first, so launchd drops the old job before its plist goes. One machine, one user:
  the script runs once and needs no re-run path.

## Phases

- [x] Phase 1 — remove the old install: `.chezmoiremove`, `.chezmoiignore`, `run_once_before_unload-old-retro-weekly.sh.tmpl`, `dot_claude/tools/retro-weekly/executable_retro-weekly.sh`, `run_onchange_after_load-retro-weekly.sh.tmpl`

### 🧑 Your steps

- `grh install workflow --yes` — because it needs your machine's grh and writes your launchd job
- `chezmoi apply` — because it unloads and deletes the old job on your machine

## Implementation review

- implementation-review (opus): approve; one low finding: Phase 1's file list omits the deleted plist template (the Behaviour section covers it). Carried: run the real-machine `launchctl print` check right after the apply, since a `bootout` without a GUI session fails silently and the `run_once` script is not retried.

## Verification

- `chezmoi apply --dry-run` against a scratch destination holding the old script and plist
  shows both old targets deleted and no retro file added (observed). A dry run does not run the
  unload script; the real-machine bullet below checks its effect.
- On the real machine, left to the person (below): after `chezmoi apply`,
  `launchctl print gui/$(id -u)/com.fredericrous.retro-weekly` fails; after
  `grh install workflow`, `com.greenharness.retro-weekly` is loaded, and only that one.

- Not run: `chezmoi apply` on the real machine and `launchctl print` (the person's steps above);
  the `bootout` is not exercised by a dry run.

<!-- panel: repos=chezmoi reviewers=backend body-sha=529a2d2cdd35 -->
