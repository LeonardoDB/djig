# djig

**An agentic SDLC: a software development lifecycle run by one engineer with AI agents.**

Agents do the work, the Engineer approves the direction and the result, and QA ships it.

![Agentic SDLC diagram: Plan, Design, Build, Test, Deploy and Maintain, with the loops that send work back](assets/sdlc.png)

| Stage | Question | Produces | Who decides |
|---|---|---|---|
| [1 · Plan](stages/1-plan.md) | What and why? | `intent.md` | Agent |
| [2 · Design](stages/2-design.md) | How should it work? | `spec.md` | Agent |
| [3 · Build](stages/3-build.md) | What changes in the code? | `plan.md` and code | Engineer approves problem, solution and plan together |
| [4 · Test](stages/4-test.md) | Is it right? | `review.md`, `tests/` and `summary.md` | Engineer approves the PR/MR |
| [5 · Deploy](stages/5-deploy.md) | Is it shipped? | PR/MR | QA merges and deploys |
| [6 · Maintain](stages/6-maintain.md) | Did it work? | lessons learned | Agent |

The path depends on the task:

- **Feature:** goes through every stage. The Engineer decides twice: before the code and before the PR/MR
- **Small fix:** goes from Plan straight to Build. The Engineer decides once, before the PR/MR
- **Bug:** is reproduced and its cause confirmed before any fix is planned

Outside these points, the agent keeps going and records what it decided. See [When the agent stops](when-to-stop.md).

Three loops send work back:

- **Test fails:** back to Build, up to 3 rounds
- **PR/MR comment or QA finding to fix:** back to Build, then through Test again
- **New problem found in Maintain:** back to Plan

## Status

This repository describes the flow. It has no automation yet.

## How to read it

- **Diagram:** click the image to enlarge it. To edit it, open this folder as an Obsidian vault, then open `sdlc.canvas`
- **Using it in a project:** see [Project setup](project-setup.md)

## Credits

Inspired by Anthropic's [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook).

## License

[MIT](LICENSE)
