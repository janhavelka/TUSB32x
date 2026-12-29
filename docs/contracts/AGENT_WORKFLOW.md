# Coordinating engineering work

The project allows parallel review and implementation. Check the current
runtime's available models and concurrency limit. Select a supported model
for the task or inherit the lead's model. Use strong independent review for
silicon ambiguities, uncertain writes, timing, ownership and cancellation.

1. Agree on public contracts, behavior, test expectations and file ownership
   before editing. Assign separate write scopes in the same checkout. Keep
   sibling projects read-only.
2. Give each reviewer the objective, applicable [contracts](README.md),
   sources, limits, allowed files and concrete checks. Use separate build
   paths. Report changed paths, evidence, failed checks and open questions.
3. For subtle changes, have someone who did not write the code inspect the
   integrated diff and challenge the negative cases and passing controls.
   Resolve disagreement against exact sources and executable behavior.
4. The lead reviews returned work and runs the integration checks. Record
   the task, owner, model or inherited mode, decisions, checks and remaining
   limitations in [progress](../implementation-progress.md).
5. Only the lead stages, commits, integrates upstream changes and pushes.
   Follow the [Git workflow](../../AGENTS.md#git-workflow). Do not create
   per-agent worktrees or branches, overwrite unrelated changes or rewrite
   shared history.
