## Tooling
We use Zenhub to manage Site Kit project which public to anybody. To view all phases of project management, it is a simple as [installing ZenHub extension](https://help.zenhub.com/support/solutions/articles/43000507578-installing-the-zenhub-extension-for-cloud) or access the version workspaces using [ZenHub app](https://help.zenhub.com/support/solutions/articles/43000010343-accessing-zenhub-on-web-and-mobile).

## Kanban boards

[ZenHub workspaces](https://www.zenhub.com/workspaces) are used to manage issues life cycle.

### Execution board

The [Execution](https://github.com/google/site-kit-wp/projects/2) boards covers the pipeline which issues go through in preparation and execution. The board contains the following columns:

* Revisit Later
* Prioritization
* Acceptance Criteria
* Implementation Brief
* Implementation Brief Review
* Estimate
* Execution
* Code Review
* QA
* Approval
* Done
* Blocked

### Escalation board

The [Escalation](https://github.com/google/site-kit-wp#workspaces/escalation-5e18663c8dced9291e0edff3/board?repos=191387173) boards covers the pipeline which issues go through when potential bugs needs to be reproduced. The board contains the following columns:

* Escalation L1
* Escalation L2

## Managing (sub)status
Arguably, each columns of the board has three (sub)status "To do", "In Progress" and "Done". We use the assignment to flag the "To do", "In Progress" and moving an issue to the next column to flag the "Done" status. Here is a typical example of the flow:
1. **To do**: issues which are "To do" in any of the project column are "unassigned"
2. **In progress**: issues which are "In progress" in any of the project column are "assigned"
3. **Done**: issues which are "Done" in any of the project column move to the next column and "unassigned" (assignment is removed)
4. The cycle in the next column starts over

## Managing sprints
Sprints are managed using GitHub milestones.

## Managing releases
Releases are managed using [ZenHub](https://github.com/google/site-kit-wp/wiki/%5BWIP%5D-Project-Management#Tooling) release (refer to [releases documentation](https://github.com/google/site-kit-wp/wiki/Releases)).

## Estimates
Estimates are done using [ZenHub](https://github.com/google/site-kit-wp/wiki/%5BWIP%5D-Project-Management#Tooling) agile points. As reference, we kicked start point hours allocation as below until we could move to velocity based sprint capacity

## Labels

The labels below are utilized to categorize issues:

* Type: `{type}` = the issue type (ex. `Type: Bug`, `Type: Feature`, `Type: Support`,`Type: Escalation`)
* P`{priority}` = the priority of the task (ex. `P1`, `P2`, `P3`)

## Life of an issue

|IMPORTANT: We use GitHub issues to track all task, therefore PRs should **only** be associated with an issue, **not** assigned a label, project, and/or milestone.|
| :--- |

### Triage

The [GitHub issues](https://github.com/google/site-kit-wp/issues) view serves as the “Awaiting Triage” backlog.

1. An issue is created.
1. The issue “Type” label is assigned.

### Issue cycle by type

#### Type: `Bug`, `Enhancement`, `Feature`

##### Execution

| <br> Step | <br> Task | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br> Role  |
| :--- | :--- | :--- |
| 1. | An issue requiring work is added to the [Execution](https://github.com/google/site-kit-wp#workspaces/execution-5e185a810bd7fc358af69885/board?repos=191387173) project board (automatically added to Prioritization column). | `Product Manager` `Program Manager`
| 2. | The issue is assigned a “Priority” and moved to the “Acceptance Criteria” column. | `Product Manager` `Program Manager`
| 3. | “Acceptance Criteria” are added to the issue description, and the issue is moved to the “Implementation Brief” column. | `Product Manager` `Lead Engineer`
| 4. | The issue assigned (or may be self-assigned) while the “Implementation Brief” is added to the issue description. The issue is moved to the “Implementation Brief Review” column and unassigned. NB: an estimate (step 6) may be added as part of this step. | `Engineer`
| 5. | The issue assigned (or may be self-assigned) while the “Implementation Brief” is reviewed and the issue is moved to the “Estimate” column upon approval. The issue is moved back to the “Implementation Brief” column if changes in the “Implementation Brief” description are requested. In either case, the issue is unassigned. | `Lead Engineer`
| 6. | The issue assigned (or may be self-assigned) while being estimated using points. The issue is then moved to the "Ready for Execution" column and unassigned. | `Project Manager` `Engineer`
| 7. | Once selected for the next sprint, the issue is assigned a “[Release](https://github.com/google/site-kit-wp/wiki/%5BWIP%5D-Project-Management#managing-releases)”, a “[Milestone](https://github.com/google/site-kit-wp/wiki/%5BWIP%5D-Project-Management-#managing-sprints) (Sprint)”  and moved to the “Execution”. | `Project Manager`
| 8. | The issue is assigned (or may be self-assigned) to an engineer. A PR is created, following the [Branching Strategy](https://github.com/google/site-kit-wp/wiki/Engineering#branching-strategy). The PR must contain details for each section predefined in the PR template, with a reference to the associated issue. **IMPORTANT:** do not add [GitHub keywords](https://help.github.com/en/articles/closing-issues-using-keywords) which would automatically close an issue once the PR is merged. | `Engineer`
| 9. | The “[Changelog Message](https://github.com/google/site-kit-wp/wiki/Releases#changelog)” is added to the issue description, the issue is moved to the “Code Review” column and unassigned once development is completed. | `Engineer`
| 10. | The issue is assigned (or may be self-assigned) while being code reviewed in the referred PR. The issue unassigned and moved to the “QA” column once the review is completed and the PR is approved, merged and deployed to the QA environment. The reviewer must ensure that the “Acceptance Criteria” match the implementation before moving the issue to QA. | `Lead Engineer`
| 11. | The issue assigned (or may be self-assigned) while being QA'ed and moved to the “Approval” column once QA is passed or moved back to the “To Do” column if changes are required, in which case the cycle from the “To Do” column onwards is repeated. In either case, the issue is unassigned. | `QA Specialist`
| 12. | The issue goes through a final review and moved to the “Done” once approved or moved back to the “To Do” column if changes are required, in which case the cycle from the “To Do” column onwards is repeated. | `Product Manager`
| 13. | The issue is closed. | `Product Manager`

#### Type: `Task`

##### Execution

| <br> Step | <br> Task | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br> Role  |
| :--- | :--- | :--- |
| 1. | An issue requiring work is added to the [Execution](https://github.com/google/site-kit-wp#workspaces/execution-5e185a810bd7fc358af69885/board?repos=191387173) project board (automatically added to Prioritization column). | `Product Manager` `Program Manager`
| 2. | The issue is assigned a “Priority” and moved to the “Acceptance Criteria” column. | `Product Manager` `Program Manager`
| 3. | “Acceptance Criteria” are added to the issue description, and the issue is moved to the “Estimate" column. | `Product Manager` `Lead Engineer`
| 6. | The issue assigned (or may be self-assigned) while being estimated using points. The issue is then moved to the "Ready for Execution" column and unassigned. | `Task specific`
| 5. | Once selected for the next sprint, the issue is assigned a “[Release](https://github.com/google/site-kit-wp/wiki/%5BWIP%5D-Project-Management#managing-releases)”, a “[Milestone](https://github.com/google/site-kit-wp/wiki/%5BWIP%5D-Project-Management-#managing-sprints) (Sprint)”  and moved to the “Execution”. | `Project Manager`
| 6. | The issue is assigned (or may be self-assigned) while being worked on. The issue is unassigned and moved to the “Approval” column the work is done. | `Assignee`
| 8. | The issue goes through a final review and moved to the “Done” once approved or moved back to the “To Do” column if changes are required, in which case the cycle from the “To Do” column onwards is repeated. | `Product Manager`
| 9. | The issue is closed. | `Product Manager`

#### Type: `Escalation`

##### Escalation

| <br> Step | <br> Task | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br> Role  |
| :--- | :--- | :--- |
| 1. | An issue requiring first level escalation is added to the [Escalation](https://github.com/google/site-kit-wp#workspaces/escalation-5e18663c8dced9291e0edff3/board?repos=191387173) project board (automatically added to "Escalation L1" column). | `Product Manager` `Program Manager`
| 2. | The issue is assigned (or may be self-assigned) and tested to be reproduced. If not reproduce, the issue is unassigned and moved to the "Escalation L2" column.  | `QA Specialist`
| 3. | The issue is assigned (or may be self-assigned) and tested to be reproduced. The issue is either moved to the [Execution](https://github.com/google/site-kit-wp#workspaces/execution-5e185a810bd7fc358af69885/board?repos=191387173) board, the label is replaced with the appropriate type  or closed and removed from the [Escalation](https://github.com/google/site-kit-wp#workspaces/escalation-5e18663c8dced9291e0edff3/board?repos=191387173) board and the type label is removed. In either case, the issue is unassigned. | `Engineer`