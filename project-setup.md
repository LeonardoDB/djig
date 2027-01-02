# Project setup

There is one flow. Each project defines its own tools and keeps its own tasks.

## Where things live

- **This repository:** the flow and its stages, the same for every project
- **`<project>/.sdlc/`:** that project's setup and tasks

```
<project>/.sdlc/
├── config.md              project setup
├── lessons.md             lessons from every task, sorted in Maintain
└── 9999/                  one folder per task
    ├── intent.md          skipped for a small fix
    ├── spec.md            skipped for a small fix
    ├── plan.md
    ├── status.md          size, current stage, next step, approvals and PR/MR link
    ├── review.md          what the reviewers found, what was done and what was dropped
    ├── summary.md         one page for the approval before the PR/MR
    └── tests/
        ├── run.sh         runs the whole suite
        ├── *.spec.ts      Playwright
        └── evidence/      outputs and screenshots
```

## Folder name

Just the issue code, such as `9999` on GitLab or `ABC-999` on Linear. The project's `config.md` already names the issue tracker.
With no issue: `adhoc-YYYY-MM-DD-summary`.

## What `config.md` answers

| Question | Examples |
|---|---|
| Where are the issues, and how to read them? | GitLab, Linear, GitHub Issues |
| Where is the work delivered? | MR on GitLab, PR on GitHub |
| Which agents do the review? | the project's review skill |
| Who merges and deploys? | QA, or whoever owns releases |
| How is the PR/MR monitored? | a monitoring skill or script |
| How does the app run and get tested? | commands, test user, browser, logs |
| Where does lasting knowledge go? | the project's knowledge base |

## Rules

- The folder stays out of git: list it in `.git/info/exclude`, so the project's own `.gitignore` does not change
- It always sits at the project root, even when the code is in a worktree
- No passwords or tokens inside it
- Anything with lasting value, such as decisions and lessons learned, goes to the project's knowledge base
