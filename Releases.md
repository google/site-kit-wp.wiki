Releases are managed used [GitHub Milestones](https://github.com/google/site-kit-wp/milestones).

## Steps to release
* Package the release `Engineer`
* Generate changelog via automation script `Lead Engineer`
* Tag release on Google GitHub repository and include the changelog in the description `Lead Engineer`
* Push release ZIP file to Site Kit updater REST endpoint `Lead Engineer`

## Changelog
Release changelogs are created by an automation script that accumulates changelog messages from issues associated with a given milestone.

### Writing Changelog Messages
* Changelog messages are added in the PR-related issue within its reserved section pre-populated from the issue template. `Engineer`
* Changelog message starts with a verb in its infinitive form (e.g. “Fix bug xyz”), preferably with one of the following words: `Engineer`
    * Add (for features)
    * Introduce (for features)
    * Enhance (for enhancements)
    * Improve (for enhancements)
    * Change (for misc changes)
    * Update (for misc changes)
    * Modify (for misc changes)
    * Remove (for removal)
    * Fix (for bug fixes)
    * N/A (skip changelog message)


### Changelog Format
* The changelog messages are categories as follows:
*   Added
*   Enhanced
*   Changed
*   Fixed
*   Changelog messages are automatically assigned to one of the defined categories based on the first word the message starts with. Default: “Changed”.
*   Changelogs with message “N/A” are skipped.

Maintainers must ensure that changelog messages are clear and follow the formatting guidelines. `Lead Engineer`
