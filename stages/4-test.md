# Test

Agents prove the work is right before a human looks at it.

**Input:** code from Build, `spec.md` and `plan.md`

1. **Quick checks:** types, linter and the project's own tests
2. **Agent review:** the same reviewers used on teammates' PRs/MRs, with a clean context. The agent that wrote the code does not review it
3. **Feature testing:** the agent uses the real feature and compares it with each acceptance criterion in `spec.md`, or with the expected outcome in `plan.md` for a small fix
4. **Fixes:** if anything fails, go back to Build and then repeat the whole Test stage
5. **Approval summary:** the agent writes `summary.md`
6. **Human review:** the Engineer starts from the summary, then checks the code, the evidence and, if any, the suggested replies to PR/MR comments

**Output:** the Engineer's approval to open or update the PR/MR

**Limit:** at most 3 rounds of fixes before each approval. After that, the agent stops and calls the Engineer

## Agent review

- Start with the riskiest parts from the impact map in `spec.md`
- Every finding names the file, the line and what goes wrong
- A second agent tries to disprove the serious findings. A finding is dropped only with evidence against it
- `review.md` keeps the dropped findings and the reason, so they do not come back in the next round

## Evidence

- A result counts only if the command ran after the last change
- Show the command and its output, never just "it should work"
- "0 tests ran" is not a pass
- For a bug, the new test must fail without the fix and pass with it
- For a screen, attach screenshots in mobile and desktop widths

## Approval summary

One short page, in this order:

1. **What changed**, in up to 5 lines, and the size of the task
2. **What the agent decided alone**
3. **Where it left the plan**, and why
4. **What is still open:** anything not tested and findings not fixed
5. **Where to look first**

## Test suite

Built the first time and reused on every fix, with a single command.

- **UI:** Playwright
- **API, data and processes:** scripts
- Each test points to an acceptance criterion in `spec.md`, or to the expected outcome in `plan.md`
- The command exits with an error if any test fails
- The agent never changes a test just to make it pass. If the test is wrong, it tells the Engineer
- Tests with lasting value go to the project's own suite. The rest stays in the task folder

## Agent tools

Defined in each project's setup: how to start the app, test user, browser, API access, logs and local database. Never production.
