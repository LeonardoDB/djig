# Build

No feature code before the Engineer approves the direction.

**Input:** `intent.md`, `spec.md` and `CLAUDE.md`, a small fix coming from Plan, or a fix coming from Test, a PR/MR comment or a QA finding

1. The agent explores the code and writes `plan.md`: files, order, risks and tests. For a small fix, a few lines are enough, including the expected outcome
2. **Feature:** the Engineer approves the problem, the solution and the plan together. **Small fix:** the agent goes on by itself
3. Agent 0 implements, or splits the work with Agents 1 and 2, in parallel, each in its own worktree. Tasks that touch the same files stay with a single agent
4. Hooks block protected files and credentials, and run the linter
5. If the implementation changes direction, update `plan.md` right away and write down the reason

## Direction

`plan.md` opens with half a page that the Engineer can approve without opening the other files:

1. **Problem:** what and why, from `intent.md`
2. **Solution:** how it works and what it affects, from `spec.md`
3. **Plan:** the files and the order
4. **Decided by the agent:** each choice, with the reason
5. **For the Engineer to decide:** choices that are hard to undo and open questions, each with a recommendation

A small fix needs only the problem, the expected outcome and the files.

## During the work

**Bugs:** write a test that fails because of the bug before fixing it

**Lessons:** anything worth remembering goes to `.sdlc/lessons.md` as soon as it shows up, in one line

**Fixes:** go straight to step 3. If a fix changes the direction of the plan, the Engineer approves the direction again

**Output:** code and an up-to-date `plan.md`
