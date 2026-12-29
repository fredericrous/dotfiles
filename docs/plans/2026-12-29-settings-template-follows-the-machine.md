---
canonical: relais:docs/plans/2026-12-29-settings-template-follows-the-machine.md
canonical-plan-id: p-01MB08BWNE27P78RX3B6BFEEEF
phases: [1]
status: done
branch: prog/relais-modularise/direct-ibis-dotfiles-settings-template-picks-relais-or-green
ticket: relais:relais-modularise/direct-ibis-dotfiles-settings-template-picks-relais-or-green
---
# Settings template follows the machine (pointer)

The plan lives in relais, which owns the rename. This repository carries
phase 1: `dot_claude/settings.json.tmpl` names relais while
`~/.local/state/relais` is a real directory, and greenlift otherwise.

## Code review

- chezmoi: none — no reviewed file type

## Verification

- This machine, and a home with a real state directory: byte-identical to the
  template on `origin/main`.
- A symlinked and an absent state directory: valid JSON, ten lines differ, and
  the only `relais` left is the `mcp__(relais|greenlift)__run` matcher.
- `greenlift` 0.128.0 `install --claude --hooks --user` (preview) on the
  symlink render, keys sorted: `keep` on all seven events, `nothing to do`.
- `make check`: passed.

## Implementation review

approve-with-changes (opus, 30k, 32 s): no defect in the template; both
findings were to record the results, fixed here and in the canonical plan.
