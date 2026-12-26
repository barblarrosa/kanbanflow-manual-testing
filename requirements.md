# Requirements: KanbanFlow task management

KanbanFlow has no public requirements document. I wrote these for this practice project, based on the app's on-screen text, its official pages, and what I saw while exploring it. The "Basis" column shows where each one comes from. "Assumption" means I have not confirmed it yet.

| ID | Requirement | Basis |
|----|-------------|-------|
| REQ-01 | A user can create a task with a name, and it appears in the selected column. | On-screen form, exploration |
| REQ-02 | A task cannot be created without a name. The app shows "You have to enter a name for the task". | On-screen message |
| REQ-03 | A user can set a color (default: Yellow) and a description when creating a task, and both are saved. | On-screen form. Assumption: both values are saved |
| REQ-04 | A user can edit a task's name. SAVE keeps the new name, also after a page reload. CANCEL keeps the old name. | On-screen buttons, exploration (SAVE). Assumption: CANCEL and reload |
| REQ-05 | A user can move a task to another column with the Move button. | On-screen dialog, exploration |
| REQ-06 | A user can drag a task to another column, and it stays there after a page reload. | Exploration |
| REQ-07 | The app asks for confirmation before deleting a task. Cancel keeps the task. | On-screen dialog, exploration (task in Done). Assumption: same in other columns |
| REQ-08 | Confirming with OK deletes the task, and it does not come back after a page reload. | Exploration |

## Open questions

- What is the maximum length of a task name?
- Is a name made only of spaces accepted?

I found no documented answer to these. What the app does will be recorded as an observation, and only reported as a bug if it clearly harms the user (for example, lost text or a broken layout).
