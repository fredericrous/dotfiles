# Full reviews: Forgejo checks read every page

- **backend, round 1** (sonnet, 28k tokens, 45 s): approve-with-changes. 1 [high] the install needs `--source`; 2 [high] the oldest context must be posted first to sit on page 3; 3 [medium] run the head-SHA and merge commands; 4 [low] `--max-time`; 5 [low] draw the other outcomes; 6 [low] a real reason for no code-review profile. All accepted and applied.
- **backend, round 2** (32k, 11 s): approve, all six resolved.
- **codex** (high effort): approve-with-changes. 1 [high] curl's exit status was ignored, so a failed transfer could print `GREEN`; 2 [medium] a repeated context could hide a red row; 3 [medium] 30 is the default size, `limit=50` alone gives 50. All accepted: 1 in the body, 2 in the recipe and Verification, 3 in the text after a measurement.
- **backend on the final body** (33k, 12 s): approve, nothing new.
