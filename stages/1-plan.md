# Plan

Understand **what** to solve and **why**, before thinking about how.

**Input:** issue ID or link, a direct request with no issue (`ad-hoc`), or a problem found in Maintain

1. Fetch the issue (GitLab, Linear) the way the project setup defines. Read-only
2. Extract the title, description, acceptance criteria, comments and links
3. Size the task and choose the path
4. Compare the issue with the `intent.md` fields and look for what is missing in the code and the knowledge base
5. For a feature, write `intent.md`: problem, expected outcome, affected users and systems, constraints, out of scope, open questions and issue link

## Size

| Size | When | Path |
|---|---|---|
| **Small fix** | one clear change, easy to undo | skip `intent.md` and `spec.md`, go straight to Build with a short `plan.md`, with no approval before the code |
| **Feature** | new behavior, or a change to a database, a public API, security or several services | every stage, with one approval before the code |

When in doubt, treat it as a feature. If a small fix grows, it comes back to Plan.

## Bugs

Find the cause before planning the fix, whatever the size:

1. Reproduce the problem and write down expected and actual behavior
2. Test one hypothesis at a time
3. Confirm the cause with evidence, and find the change that introduced it when possible
4. Record the cause in `intent.md`, or in `plan.md` for a small fix

If the bug cannot be reproduced, say so and ask for more information. Never fix a guess.

## Complete or incomplete issue

- **Complete:** the agent only organizes the content into `intent.md`, with no questions
- **Incomplete:** the agent asks only for what it cannot find out. All questions go in one message, each with a suggested answer

If the issue already includes solution details, the agent keeps them as suggestions for Design, not as decisions.

## Result

**Output:** `intent.md`, which goes straight to Design, or a small fix sent to Build

**If the fetch fails:** stop and report it. Never guess the content
