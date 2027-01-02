# When the agent stops

The agent works on its own between the fixed approvals. This page lists the fixed approvals and the only reasons to stop outside them.

## Fixed approvals

| Moment | Feature | Small fix | Who |
|---|---|---|---|
| Before the code: problem, solution and plan | yes | no | Engineer |
| Before the PR/MR: summary, code and evidence | yes | yes | Engineer |
| Merge and deploy | yes | yes | QA |

## Reasons to ask the Engineer

- **Hard to undo:** a database change, a public API or a new dependency
- **Sensitive:** security, permissions, personal data or payments
- **Scope:** the work no longer matches what was asked
- **Disagreement:** a PR/MR comment or QA finding that is a question or that the agent does not agree with
- **Policy conflict:** the solution cannot follow one of the policies
- **Missing information:** something the agent cannot find in the issue, the code or the knowledge base
- **Stuck:** 3 rounds of fixes did not solve it

## How to ask

- If the question can wait for the next fixed approval, put it there instead of stopping
- Otherwise, send one message with all the questions, never one at a time
- Each question comes with a suggested answer and the reason
- Keep working on whatever does not depend on the answer

## Everything else

The agent decides, and writes the choice and the reason in `plan.md` or `summary.md`. The Engineer can disagree at the next approval.

## Adjusting it

After about 10 tasks, check how often the Engineer changed something before the code. If it was almost never, keep that approval only for the cases listed above.
