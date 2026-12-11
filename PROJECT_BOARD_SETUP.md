# MiniTasks GitHub Project board setup

This file describes the GitHub Projects V2 board for this repository. The issue tracker already contains eight starter issues for this demo app.

## Project
**Name:** MiniTasks — Development Board

Create a repository-linked GitHub Project from the repository's **Projects** tab.

## Status field
Use the built-in **Status** single-select field with these options, in this order:

1. Backlog
2. Todo
3. In Progress
4. In Review
5. Done

Suggested initial placement:
- **Todo:** #1 Scaffold the MiniTasks web app
- **Backlog:** #2–#8 (feature work, bug example, and documentation)

## Custom fields

| Field | Type | Options / format |
|---|---|---|
| Priority | Single select | Critical, High, Medium, Low |
| Type | Single select | Feature, Bug, Task, Documentation |
| Estimate | Single select | XS, S, M, L, XL |
| Area | Single select | Frontend, Backend, Database, DevOps, General |
| Target Date | Date | Date |

## Suggested views
- **Main Board:** Board layout, grouped by Status.
- **Backlog:** Table layout, filter Status = Backlog.
- **My Tasks:** Table layout, filter Assignees = Me.
- **Bugs:** Table layout, filter Type = Bug.

## Add the demo issues
Add all open issues from this repository to the project. The starter issues are:
- #1 Scaffold the MiniTasks web app
- #2 Add tasks with title and description
- #3 Mark tasks as completed and delete them
- #4 Persist tasks with browser localStorage
- #5 Filter tasks by All, Active, and Completed
- #6 Add task counters and clear-completed action
- #7 Prevent duplicate submission when adding a task
- #8 Document how to run and test MiniTasks

Suggested field values:
- #1: Todo · High · Task · S · General
- #2: Backlog · High · Feature · M · Frontend
- #3: Backlog · Medium · Feature · M · Frontend
- #4: Backlog · High · Feature · M · Frontend
- #5: Backlog · Medium · Feature · S · Frontend
- #6: Backlog · Low · Feature · S · Frontend
- #7: Backlog · Medium · Bug · S · Frontend
- #8: Backlog · Low · Documentation · S · General

Set Target Date when the team agrees on a delivery date; leave it empty until then.

## Learning exercise
Move #1 from Todo to In Progress, create a branch, implement the starter page, and open a pull request. Move the issue to In Review when the PR is ready, then to Done after it is merged. Try assigning issues, adding labels, filtering views, and changing Priority / Estimate to learn the Projects workflow.
