Release changelogs are created by an automation script that accumulates changelog messages from issues associated with a given milestone.


## Changelog messages



*   Changelog messages are added in the PR-related issue, within its reserved section, which is pre-populated from the issue template. `Engineer`
*   Changelog messages start with a verb in its imperative form (e.g. “Fix bug xyz”), preferably one of the following words: `Engineer`
    *   Add (for features)
    *   Introduce (for features)
    *   Enhance (for enhancements)
    *   Improve (for enhancements)
    *   Change (for misc changes)
    *   Update (for misc changes)
    *   Modify (for misc changes)
    *   Remove (for removal)
    *   Fix (for bug fixes)
    *   N/A (skip changelog message)


## Changelog format



*   The changelog messages are categorized as follows:
    *   Added
    *   Enhanced
    *   Changed
    *   Fixed
*   Changelog messages are automatically assigned to one of the defined categories based on the first word the message starts with. Default: “Changed”.
*   Changelogs with the message “N/A” are skipped.

Maintainers must ensure that changelog messages are clear and follow the formatting guidelines. `Lead Engineer`
