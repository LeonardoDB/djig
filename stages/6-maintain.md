# Maintain

Learn from what was delivered and feed the next Plan.

**Input:** work deployed by QA, or a production error

1. Check in production, read-only, whether the expected outcome happened
2. Sort `.sdlc/lessons.md`
3. A problem found becomes a new `intent.md` and goes back to Plan
4. Remove the task's worktrees and local branches, only after confirming the merge
5. Mark the task as done in `status.md`

## Lessons

During every stage, agents write lessons down as soon as they show up, one line each. Here, each line gets one of four answers:

- **Becomes a rule:** in `CLAUDE.md`, a skill or a hook. A mistake that happened twice always becomes one
- **Becomes knowledge:** saved in the project's knowledge base
- **Waits:** it happened once and may happen again, so it stays in the file
- **Is dropped:** it was only useful for that task

Only waiting lines stay, so the file never grows into an archive.

**Output:** task closed or a new `intent.md`

**For later:** automatic monitoring, with an alert that triggers the agent on its own
