_**Important:** tasks status are entirely tacked on the GitHub issues, Therefore all PRs should be associated to an issue and not be assigned with labels, project or milestones._

### Triage

The [GitHub issues](https://github.com/google/site-kit-wp/issues) view serve as the “Awaiting Triage” backlog.

1.  An issue is created.
1.  The issue Type label will be assigned. `Support Specialist`

### Definition
1.  An issue requiring engineering is added to the **[Definition project board](https://github.com/google/site-kit-wp/projects/2)** (automatically added to Prioritization column). `Product Manager` `Program Manager`
1.  The issue is assigned a priority and moved to the “Acceptance Criteria” column. `Product Manager` `Program Manager`
1.  Acceptance Criteria are added to the issue description and moved to the “Implementation Brief” column. `Product Manager` `Lead Engineer`
1.  Implementation Brief is added to the issue description and moved to the “Implementation Brief Review” column. `Engineer`
1.  The Implementation Design is reviewed and the issue is moved to the “Estimate” column upon approval. The issue is moved back to the Implementation Design column if changes in the Implementation Design description are required. `Lead Engineer`
1.  The issue is estimated using T-Shirt sizing and moved to the **[Engineering project board](https://github.com/google/site-kit-wp/projects/1)** (automatically added to Backlog). `Project Manager` `Engineer`


### Engineering
1.  An issue requiring engineering is added to the **[Engineering project board](https://github.com/google/site-kit-wp/projects/1)** (automatically added to Backlog) after going through the **[Definition project board](https://github.com/google/site-kit-wp/projects/2)** pipeline. `Product Manager` `Program Manager`
1.  The issue is assigned a [milestone](https://github.com/google/site-kit-wp/milestones), sprint. `Product Manager` `Program Manager`
1.  The issue is moved to the “To Do” column if it is assigned to the current sprint. `Project Manager`
1.  The issue is assigned (may be self-assigned) to an engineer. `Project Manager` `Engineer`
1.  The issue is moved to the “Development” column when development starts. A PR is created following the [Branching Strategy](https://github.com/google/site-kit-wp/wiki/Branching-Strategy). `Engineer`
1.  The [changelog message](https://github.com/google/site-kit-wp/wiki/Releases#changelog) is added to the issue description and the issue is moved to the “Code Review” column once development is completed. All comments from the reviewer should be added to the PR. `Engineer`
1.  The issue is moved to the “QA” column once the review is completed and the PR is approved, merged and deployed to the QA environment. The review must ensure that the Acceptance Criteria are matching the implementation before moving the issue to QA. `Lead Engineer`
1.  The issue is moved to the “Done” column once QA is passed wor moved back to the “To Do” column if changes are required in which case the cycle starts from the “Development” column. `QA Specialist`
1.  The issue is closed. `QA Specialist`