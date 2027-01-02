# Design

Turn `intent.md` into requirements and a solution, with the policies already applied.

**Input:** `intent.md` and `skills/policy` (security, architecture, compliance, brand, UX)

1. The agent reads `intent.md` with the skills loaded, and reads the code involved
2. It maps the impact of the change
3. It writes `spec.md`: impact map, requirements, solution and acceptance criteria. It follows the policies and flags any conflict
4. Save `spec.md` next to `intent.md`, in the task folder (`.sdlc/<issue>/`)

## Impact map

- **Home:** where the change belongs, and why
- **Reach:** modules, services and screens affected
- **Data:** where it is written, where it is read, and whether the database changes
- **Contracts:** APIs, events or integrations that other people depend on
- **Risk:** the parts most likely to break, which Test checks first

## One solution or several

The agent picks one solution and writes down why. When the choice is hard to undo, such as a database change, a public API or a new dependency, it compares two or three, recommends one and leaves the choice to the Engineer in the approval before the code.

**Output:** `spec.md`, which goes straight to Build
