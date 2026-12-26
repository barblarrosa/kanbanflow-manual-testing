# Test Plan: KanbanFlow task management

Author: Barbara Larrosa
Version: 1.1, December 2026

This is a practice project for my QA portfolio. It was not requested by KanbanFlow or any client.

## Objective

Check that a user can create, edit, move and delete tasks in KanbanFlow (kanbanflow.com, free plan), and report any defects so that anyone can reproduce them.

## Scope

In scope: the 8 requirements in [requirements.md](requirements.md). Moving a task to Done is covered as part of moving.

Out of scope: WIP limits, subtasks, other task details (members, labels, due dates, time estimates, comments, attachments), timers, premium features, integrations, API, login and billing, mobile, other browsers, performance, security, accessibility and automation.

## Approach

- Manual functional testing with 10 to 12 test cases: positive, negative and boundary.
- Each test case has a Requirement ID and an expected result written before execution.
- Optional 30-minute exploratory session on the same flows.
- Every bug is reproduced a second time before I report it.

## Environment and test data

- Brave 1.101.68 on Windows 11 Pro 26H2 (build 26300.10253).
- My own free account and a test board with the columns To-do, This week, In progress and Done.
- Invented data only. Personal data is hidden in screenshots.

## Entry criteria

- Test account and board are ready.
- KanbanFlow's Terms of Service are reviewed.
- Test cases are written.

## Exit criteria

- Every test case is marked Pass, Fail or Blocked.
- Every failed test case is linked to a bug report.
- Numbers in the test summary match the results.

## Bug reports

Each bug has steps, expected and actual result, environment, evidence, severity and priority.

- High: a core action cannot be completed, or data is lost.
- Medium: a core action gives a wrong result or needs a workaround.
- Low: cosmetic issue or unclear message.

## Deliverables

Requirements, test plan, test cases with results, bug reports, test summary and README.

## Risks

- No official requirements. Assumptions are marked, and unclear behavior is recorded as an open question.
- The app may change during testing. The test date is recorded with the results.
