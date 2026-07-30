# Exact GitHub Build Instructions

## Step 1 — Create the repository

Create a new **public** GitHub repository with this exact name:

`agile-final-project`

Do not initialize it with a README, `.gitignore`, or license if you plan to upload this package directly.

## Step 2 — Upload this package

Upload all files and folders from inside `agile-final-project-v2` to the repository root.

After committing, confirm that this path exists:

`.github/ISSUE_TEMPLATE/user-story.md`

Its public URL should resemble:

`https://github.com/YOUR-USERNAME/agile-final-project/blob/main/.github/ISSUE_TEMPLATE/user-story.md`

## Step 3 — Create the public Kanban project

Create a GitHub Project with this exact title:

`Final Project`

Use Board view and make the project public.

Create or rename the workflow columns exactly as follows:

1. `Icebox`
2. `Product Backlog`
3. `Sprint Backlog`
4. `In Progress`
5. `Review/QA`
6. `Done`

## Step 4 — Create labels

Create these exact labels:

- `enhancement`
- `technical debt`

## Step 5 — Create the 10 issues

Use the files in the `issues` folder. Create the issues in requirement order and preserve the titles exactly.

Add every issue to the `Final Project` board.

## Step 6 — Place and order the backlog

Move requirements 7 and 8 to `Icebox`.

Move requirements 1–6 and 9–10 to `Product Backlog`.

Order `Product Backlog` as:

1. Create product
2. Retrieve product
3. Update product
4. Delete product
5. Like product
6. Dislike product
7. Host in cloud
8. Automated deployment

## Step 7 — Apply labels

- Requirements 1–8: `enhancement`
- Requirements 9–10: `technical debt`

## Step 8 — Create the Sprint milestone

Create a repository milestone titled:

`Sprint`

Set its due date two weeks after its start.

## Step 9 — Add estimates

Create a project number field titled `Estimate` if the board does not already provide an estimate field.

Use:

- Requirement 1: 3
- Requirement 2: 2
- Requirement 3: 5
- Requirement 4: 3
- Requirement 5: 2
- Requirement 6: 2
- Requirement 7: 5
- Requirement 8: 8
- Requirement 9: 8
- Requirement 10: 8

## Step 10 — Conduct sprint planning

For requirements 1–4:

- Assign yourself.
- Assign the `Sprint` milestone.
- Confirm the estimate is visible.
- Move the story to `Sprint Backlog`.

## Step 11 — Simulate the sprint

Follow this sequence exactly:

1. Move requirement 1 to `In Progress`.
2. Move requirement 1 to `Review/QA`.
3. Move requirement 2 to `In Progress`.
4. Move requirement 1 to `Done`.
5. Move requirement 2 to `Review/QA`.
6. Move requirement 3 to `In Progress`.
7. Move requirement 2 to `Done`.
8. Leave requirement 3 in `In Progress`.
9. Leave requirement 4 in `Sprint Backlog`.

Required final state:

- `Done`: requirements 1 and 2
- `In Progress`: requirement 3
- `Sprint Backlog`: requirement 4

## Step 12 — Burndown

The sprint begins with 13 story points:

- Requirement 1: 3
- Requirement 2: 2
- Requirement 3: 5
- Requirement 4: 3

After requirement 1 is Done, 10 points remain.
After requirement 2 is Done, 8 points remain.
At the simulated end of sprint, 8 points remain.

Use the course-supported GitHub/ZenHub burndown chart connected to the `Sprint` milestone, then capture `09-burndown-chart.png`.
