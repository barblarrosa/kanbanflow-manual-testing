# Test Summary: KanbanFlow task management

Author: Barbara Larrosa

Practice project for my QA portfolio. It was not requested by KanbanFlow or any client.

## Result

All 12 test cases passed and no defects were found in the tested scope.

## What was tested

Creating, editing, moving and deleting tasks in KanbanFlow (free plan), based on the 8 [requirements](requirements.md) and the [test plan](test-plan.md).

- Date: 2026-12-26
- Environment: Brave 1.101.68 on Windows 11 Pro 26H2

## Numbers

| Test cases | Executed | Passed | Failed | Blocked |
|------------|----------|--------|--------|---------|
| 12 | 12 | 12 | 0 | 0 |

- By type: 6 positive, 3 negative, 3 boundary.
- Requirements covered: 8 of 8.
- Exploratory checks: 3 ([notes](exploratory-notes.md)).
- Defects: 0 ([bug reports](bug-reports.md)).

## Exit criteria

| Criterion | Met |
|-----------|-----|
| Every test case is marked Pass, Fail or Blocked | Yes |
| Every failed test case is linked to a bug report | Not applicable, none failed |
| Numbers in this summary match the results | Yes |

## Findings

- A name made only of spaces is rejected, both when creating and when editing.
- A 300-character name was saved and shown in full. I did not look for the maximum length.
- The empty name message is different when creating and when editing. Both are clear, so it is an observation and not a bug.
- Deleting always asks for confirmation. Tasks in Done show a longer "Please read" message about auto-archiving; other columns show a short one.

## Not tested

WIP limits, subtasks and other task details, premium features, other browsers, mobile, performance, security and accessibility. The full list is in the test plan.

## Conclusion

The task management flow worked as described in the requirements. This result covers one browser, one day and a small scope, so it does not mean the app has no bugs.

## What I would test next

- The same test cases in a second browser.
- Task name lengths above 300 characters.
- Subtasks and WIP limits.
