---
canonical: decisions:docs/plans/2026-12-15-ask-proposals-not-a-quiz.md
phases: [3]
status: active
branch: docs/claude-proposal-round
---
# Ask the person proposals, not a quiz (pointer)

This repository's slice of the canonical plan in decisions: Phase 3, the
global CLAUDE.md index line names the proposal round (ADR-0112). The source
also takes in the programme-driver line that was in the live file but never
in the source, so `chezmoi apply` no longer reverts it.

## Code review
- dotfiles: none — no language area (one line of a CLAUDE.md template)

### Recorded: Phase 3 (tree 3409955e)

| Input | Expected | Observed |
|---|---|---|
| `chezmoi execute-template < dot_claude/CLAUDE.md.tmpl \| diff - ~/.claude/CLAUDE.md` (measured against the live file, which already holds the driver line) | only the proposal-round line differs | the proposal-round line, plus one trailing newline that execute-template prints |

After the merge, `chezmoi apply ~/.claude/CLAUDE.md` is expected to leave the live file with both lines and no "offer 2–4 options" line. That check is recorded in the session report, because this file is frozen at the merge.

## Implementation review

- Round 1 (tree 3409955e), approve-with-changes: both findings are about the record and are fixed here. The driver line is declared scope (pointer, above). 23k tokens, 17 s.
