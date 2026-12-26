# Test Cases: KanbanFlow task management

Author: Barbara Larrosa

Practice project for my QA portfolio. Requirements are in [requirements.md](requirements.md). "Assumption" means the expected result is not confirmed yet.

Test date: 2026-12-26. Environment: see [test-plan.md](test-plan.md). Result: 12 passed, 0 failed.

Screenshots are in the [evidence](evidence/) folder, named by test case ID.

| ID | Title | Requirement | Type | Result |
|----|-------|-------------|------|--------|
| TC-01 | Create a task with a valid name | REQ-01 | Positive | Pass |
| TC-02 | Create a task with an empty name | REQ-02 | Negative | Pass |
| TC-03 | Create a task with a name made only of spaces | REQ-02 | Boundary | Pass |
| TC-04 | Create a task with a 1-character name | REQ-01 | Boundary | Pass |
| TC-05 | Create a task with a 300-character name | REQ-01 | Boundary | Pass |
| TC-06 | Create a task with a color and a description | REQ-03 | Positive | Pass |
| TC-07 | Edit a task name and save | REQ-04 | Positive | Pass |
| TC-08 | Edit a task name and cancel | REQ-04 | Negative | Pass |
| TC-09 | Move a task with the Move button | REQ-05 | Positive | Pass |
| TC-10 | Drag a task to Done | REQ-06 | Positive | Pass |
| TC-11 | Cancel a task deletion | REQ-07 | Negative | Pass |
| TC-12 | Delete a task | REQ-08 | Positive | Pass |

## TC-01: Create a task with a valid name

Requirement: REQ-01. Type: Positive.

Precondition: The board is open.

Steps:

1. Open the new task form for the To-do column.
2. Enter the name `TC01 Buy printer paper`.
3. Click Save & close.

Expected result: The task appears in To-do with that exact name.

## TC-02: Create a task with an empty name

Requirement: REQ-02. Type: Negative.

Precondition: The board is open.

Steps:

1. Open the new task form for the To-do column.
2. Leave Task name empty.
3. Click Save & close.

Expected result: The message "You have to enter a name for the task" is shown and no task is created.

## TC-03: Create a task with a name made only of spaces

Requirement: REQ-02. Type: Boundary.

Precondition: The board is open.

Steps:

1. Open the new task form for the To-do column.
2. Enter 5 spaces as the name.
3. Click Save & close.
4. If a task was created, open it.

Expected result: The app either rejects the name or creates a task that can still be seen and opened. The page does not break. Record which of the two happens (open question).

## TC-04: Create a task with a 1-character name

Requirement: REQ-01. Type: Boundary.

Precondition: The board is open.

Steps:

1. Open the new task form for the To-do column.
2. Enter the name `A`.
3. Click Save & close.

Expected result: The task appears in To-do with the name `A`.

## TC-05: Create a task with a 300-character name

Requirement: REQ-01. Type: Boundary.

Precondition: The board is open.

Steps:

1. Open the new task form for the To-do column.
2. Paste this name (`0123456789` repeated 30 times):

   `012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789`
3. Click Save & close.
4. Open the task and check where the name ends.

Expected result: All 300 characters are saved, or the app clearly says there is a limit. No text is lost without a message and the layout is not broken.

## TC-06: Create a task with a color and a description

Requirement: REQ-03. Type: Positive.

Precondition: The board is open.

Steps:

1. Open the new task form for the To-do column.
2. Enter the name `TC06 Plan team lunch`.
3. Select a color other than Yellow and write down which one.
4. Enter the description `Book a table for 6 people.`
5. Click Save & close.
6. Reload the page (F5) and open the task.

Expected result: The task keeps the selected color and the exact description. (Assumption, confirmed in execution)

## TC-07: Edit a task name and save

Requirement: REQ-04. Type: Positive.

Precondition: A task named `TC07 Old name` is in To-do.

Steps:

1. Open the task.
2. Change the name to `TC07 New name`.
3. Click SAVE.
4. Reload the page (F5).

Expected result: The task is named `TC07 New name` before and after the reload. (Reload: assumption, confirmed in execution)

## TC-08: Edit a task name and cancel

Requirement: REQ-04. Type: Negative.

Precondition: A task named `TC08 Original name` is in To-do.

Steps:

1. Open the task.
2. Change the name to `TC08 Changed name`.
3. Click CANCEL.
4. Reload the page (F5).

Expected result: The task is still named `TC08 Original name`. (Assumption, confirmed in execution)

## TC-09: Move a task with the Move button

Requirement: REQ-05. Type: Positive.

Precondition: A task named `TC09 Send report` is in To-do.

Steps:

1. Open the task.
2. Click Move.
3. Select the column In progress and confirm.
4. Close the task.

Expected result: The task is in In progress and no longer in To-do. There is only one copy.

## TC-10: Drag a task to Done

Requirement: REQ-06. Type: Positive.

Precondition: A task named `TC10 Review budget` is in In progress.

Steps:

1. Drag the task to Done.
2. Reload the page (F5).

Expected result: The task is in Done before and after the reload, and no longer in In progress.

## TC-11: Cancel a task deletion

Requirement: REQ-07. Type: Negative.

Precondition: A task named `TC11 Keep this task` is in To-do.

Steps:

1. Open the task.
2. Click Delete.
3. In the confirmation message, click Cancel.

Expected result: A confirmation message was shown before anything was deleted. The task is still in To-do. (Confirmation outside Done: assumption, confirmed in execution)

## TC-12: Delete a task

Requirement: REQ-08. Type: Positive.

Precondition: A task named `TC12 Delete this task` is in This week.

Steps:

1. Open the task.
2. Click Delete.
3. In the confirmation message, click OK.
4. Reload the page (F5).

Expected result: The task is removed and does not come back after the reload.

## Execution notes

- TC-03: a name made only of spaces is rejected with the message "You have to enter a name for the task".
- TC-05: all 300 characters were saved and shown. No length limit was found at 300.
- TC-11 and TC-12: outside Done the message is "Are you sure you want to delete the task?". In Done the app shows a longer message about auto-archiving.
