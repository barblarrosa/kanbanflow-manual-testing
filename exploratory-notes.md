# Exploratory Testing Notes

Author: Barbara Larrosa

Practice project for my QA portfolio. A short, unscripted session after running the [test cases](test-cases.md).

- Date: 2026-12-26
- Environment: see [test-plan.md](test-plan.md)
- Goal: try task name rules when editing, and saving with a double click.

| ID | What I tried | What happened | Evidence |
|----|--------------|---------------|----------|
| E1 | Edit a task, delete the whole name, click SAVE, reload | "The task must have a name" is shown. The old name is kept. | [E1a](evidence/E1a.png), [E1b](evidence/E1b.png) |
| E2 | Edit a task, replace the name with 5 spaces, click SAVE, reload | Same message. The old name is kept. | [E2a](evidence/E2a.png), [E2b](evidence/E2b.png) |
| E3 | Double-click Save & close on a new task, reload | Only one task is created. | [E3](evidence/E3.png) |

## Observation

The message for an empty name is different in the two places: "You have to enter a name for the task" when creating, and "The task must have a name" when editing. Both are clear, so I did not report it as a bug.
