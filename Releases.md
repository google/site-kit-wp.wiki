Releases are managed used [GitHub Milestones](https://github.com/google/site-kit-wp/milestones).

### Preparing a release

1. Bump plugin version across plugin files: `Engineer`
    * `google-site-kit.php` header as well as the `GOOGLESITEKIT_VERSION` constant
    * `package.json`  version string
    * `Composer.json` version string
    * `Readme.txt` header
1. Run `composer update && npm install` to update composer and npm lock files.
1. Commit and open a PR against the `develop` branch. `Engineer`
1. Merge `develop` into `master` branch. `Engineer`

### Packaging a release

1. Run the following commands: `Engineer`
    1. `git checkout master && git pull origin master`
    1. `npm run build`
    1. `npm run release-zip`.
1. The command above will create a release package as a zip file inside the plugin folder. `Engineer`
1. Ensure that the zip file is not broken by extracting it and double checking for all the plugin files. `Engineer`
1. Smoke test the release on any live site, and run through plugin setup and a few common tasks in the UI to ensure functionality. `Engineer`

### Pushing a release

* Generate changelog via automation script. `Lead Engineer`
* Tag release on Google GitHub repository and include the changelog in the description. `Lead Engineer`
* Push release ZIP file to Site Kit updater REST endpoint. `Lead Engineer`
* Move all open issues remaining in the release milestone to the next release milestone. `Lead Engineer`
* Close the release milestone. `Lead Engineer`

## Changelog

Release changelogs are created by an automation script that accumulates changelog messages from issues associated with a given milestone.

### Changelog messages

* Changelog messages are added in the PR-related issue, within its reserved section, which is pre-populated from the issue template. `Engineer`
* Changelog messages start with a verb in its imperative form (e.g. “Fix bug xyz”), preferably one of the following words: `Engineer`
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

### Changelog format

* The changelog messages are categorized as follows:
    * Added
    * Enhanced
    * Changed
    * Fixed
* Changelog messages are automatically assigned to one of the defined categories based on the first word the message starts with. Default: “Changed”.
* Changelogs with the message “N/A” are skipped.

Maintainers must ensure that changelog messages are clear and follow the formatting guidelines. `Lead Engineer`
