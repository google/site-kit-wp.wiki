## Project boards

In addition to [Milestones](https://github.com/google/site-kit-wp/milestones), which are used to manage releases, project boards are used to manage issue statuses.

### Definition project board

The [Definition](https://github.com/google/site-kit-wp/projects/2) project board covers the pipeline which issues go through in preparation for execution. The board contains the following columns:

* Prioritization
* Acceptance Criteria
* Implementation Brief
* Implementation Brief Review
* Estimate
* Revisit Later

### Execution project board

The [Execution](https://github.com/google/site-kit-wp/projects/1) project board covers the execution pipeline which issues go through for implementation. The board contains the following columns:

* Backlog
* To Do
* In Progress
* Code Review
* QA
* Approval
* Done
* Blocked

## Labels

The labels below are utilized to categorize issues:

* Type: `{type}` = the issue type (ex. `Type: Bug`, `Type: Feature`, `Type: Support`)
* P`{priority}` = the priority of the task (ex. `P1`, `P2`, `P3`)
* Size: `{size`} = the issue size (ex. `S`, `M`, `L`)
* Sprint: `{sprint_number`} = the sprint associated to the issue (ex. `Sprint: 1`, `Sprint: 2`, `Sprint: 3`)

## Life of an Issue

|IMPORTANT: We use GitHub issues to track all task statuses, therefore PRs should **only** be associated with an issue, **not** assigned a label, project, and/or milestone.|
| :--- |

### Triage

The [GitHub issues](https://github.com/google/site-kit-wp/issues) view serves as the “Awaiting Triage” backlog.

1. An issue is created.
1. The issue “Type” label is assigned. `Support Specialist`

To view all issues which have not yet been assigned to a board, use [this filter](https://github.com/google/site-kit-wp/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+-project%3Agoogle%2Fsite-kit-wp%2F2+-project%3Agoogle%2Fsite-kit-wp%2F1+).

### Issue cycle by type

#### Type: `Bug`, `Enhancement`, `Feature`

##### Definition

| <br> Step | <br> Task | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br> Role  |
| :--- | :--- | :--- |
| 1. | An issue requiring work is added to the [Definition](https://github.com/google/site-kit-wp/projects/2) project board (automatically added to Prioritization column). | `Product Manager` `Program Manager`
| 2. | The issue is assigned a “Priority” and moved to the “Acceptance Criteria” column. | `Product Manager` `Program Manager`
| 3. | “Acceptance Criteria” are added to the issue description, and the issue is moved to the “Implementation Brief” column. | `Product Manager` `Lead Engineer`
| 4. | “Implementation Brief” is added to the issue description. | `Engineer`
| 5. | The issue is estimated using T-Shirt sizing and moved to the “Implementation Brief Review” column | `Engineer`
| 6. | The “Implementation Design” is reviewed and the issue is moved to the “Estimate” column upon approval. The issue is moved back to the “Implementation Design” column if changes in the “Implementation Design” description are requested, in which case **the estimate label may be removed**. | `Lead Engineer`
| 7. | The issue is estimated using T-Shirt sizing and moved to the [Execution](https://github.com/google/site-kit-wp/projects/1) project board (automatically added to the Backlog). | `Project Manager` `Engineer`

##### Execution
| <br> Step | <br> Task | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br> Role  |
| :--- | :--- | :--- |
| 1. | An issue requiring work is added to the [Execution](https://github.com/google/site-kit-wp/projects/1) project board (automatically added to the Backlog) after going through the [Definition](https://github.com/google/site-kit-wp/projects/2) project board pipeline. | `Product Manager` `Program Manager`
| 2. | The issue is assigned a “[Milestone](https://github.com/google/site-kit-wp/milestones)” and “Sprint” label. | `Product Manager` `Program Manager`
| 3. | The issue is moved to the “To Do” column if it is assigned to the current sprint. | `Project Manager`
| 4. | The issue is assigned (or may be self-assigned) to an engineer. | `Project Manager` `Engineer`
| 5. | The issue is moved to the “In Progress” column when development starts. A PR is created, following the [Branching Strategy](https://github.com/google/site-kit-wp/wiki/Engineering#branching-strategy). The PR must contain details for each section predefined in the PR template, with a reference to the associated issue. **IMPORTANT:** do not add [GitHub keywords](https://help.github.com/en/articles/closing-issues-using-keywords) which would automatically close an issue once the PR is merged. | `Engineer`
| 6. | The “[Changelog Message](https://github.com/google/site-kit-wp/wiki/Releases#changelog)” is added to the issue description and the issue is moved to the “Code Review” column once development is completed. | `Engineer`
| 7. | The code review is done in the referred PR and the issue is moved to the “QA” column once the review is completed and the PR is approved, merged and deployed to the QA environment. The reviewer must ensure that the “Acceptance Criteria” match the implementation before moving the issue to QA. | `Lead Engineer`
| 8. | The issue is moved to the “Approval” column once QA is passed or moved back to the “To Do” column if changes are required, in which case the cycle from the “To Do” column onwards is repeated. | `QA Specialist`
| 9. | The issue goes through a final review and moved to the “Done” once approved or moved back to the “To Do” column if changes are required, in which case the cycle from the “To Do” column onwards is repeated. | `Product Manager`
| 10. | The issue is closed. | `Product Manager`

#### Type: `Task`

##### Definition

| <br> Step | <br> Task | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br> Role  |
| :--- | :--- | :--- |
| 1. | An issue requiring work is added to the [Definition](https://github.com/google/site-kit-wp/projects/2) project board (automatically added to Prioritization column). | `Product Manager` `Program Manager`
| 2. | The issue is assigned a “Priority” and moved to the “Acceptance Criteria” column. | `Product Manager` `Program Manager`
| 3. | “Acceptance Criteria” are added to the issue description, and the issue is moved to the “Implementation Brief / Estimate" column. | `Product Manager` `Lead Engineer`
| 4. | The issue is estimated using T-Shirt sizing and moved to the [Execution](https://github.com/google/site-kit-wp/projects/1) project board (automatically added to the Backlog). **IMPORTANT**: tasks do not need Implementation Brief | `Task specific`

##### Execution
| <br> Step | <br> Task | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br> Role  |
| :--- | :--- | :--- |
| 1. | An issue requiring work is added to the [Execution](https://github.com/google/site-kit-wp/projects/1) project board (automatically added to the Backlog) after going through the [Definition](https://github.com/google/site-kit-wp/projects/2) project board pipeline. | `Product Manager` `Program Manager`
| 2. | The issue is assigned a “Sprint” label. | `Product Manager` `Program Manager`
| 3. | The issue is moved to the “To Do” column if it is assigned to the current sprint. | `Project Manager`
| 4. | The issue is assigned (or may be self-assigned) | `Project Manager` `Assignee`
| 5. | The issue is moved to the “In progress” column when work starts. | `Assignee`
| 8. | The issue is moved to the “Approval” column the work is done. | `Assignee`
| 9. | The issue goes through a final review and moved to the “Done” once approved or moved back to the “To Do” column if changes are required, in which case the cycle from the “To Do” column onwards is repeated. | `Product Manager`
| 10. | The issue is closed. | `Product Manager`