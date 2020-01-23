Releases are managed using [ZenHub](https://github.com/google/site-kit-wp/wiki/%5BWIP%5D-Project-Management#Tooling) release (refer to [releases documentation](https://github.com/google/site-kit-wp/wiki/Releases)).
### Preparing a release

| <br> Step | <br> Task | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br> Role |
| :--- | :--- | :--- |
| 1. | Bump plugin version across plugin files: <ul><li>`google-site-kit.php` header as well as the `GOOGLESITEKIT_VERSION` constant</li><li>Readme.txt` header</li></ul> | `Engineer` |
| 2. | Replace all instances of `n.e.x.t` and `n_e_x_t` in the codebase with the new version number in the applicable format. | `Engineer` |
| 3. | Run `composer update && npm install` to update composer and npm lock files. | `Engineer` |
| 4. | Commit and open a PR against the `develop` branch. | `Engineer` |
| 5. | Merge `develop` into `master` branch. | `Engineer` |

### Packaging a release

| <br> Step | <br> Task | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br> Role  |
| :--- | :--- | :--- |
| 1. | Run the following commands: <ul><li>`git checkout master && git pull origin master`</li><li>`npm run build`</li><li>`npm run release-zip`</li></ul> | `Engineer` |
| 2. | The command above will create a release package as a zip file inside the plugin folder. | `Engineer` |
| 3. | Ensure that the zip file is not broken by extracting it and double checking for all the plugin files. | `Engineer` |
| 4. | Smoke test the release on any live site, and run through plugin setup and a few common tasks in the UI to ensure functionality. | `Engineer` |


### Pushing a release

| <br> Step | <br> Task | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br> Role |
| :--- | :--- | :--- |
| 1. | Generate changelog via automation script | `Lead Engineer` |
| 2. | Tag release on Google GitHub repository and include the changelog in the description. | `Lead Engineer` |
| 3. | Push release ZIP file to Site Kit updater REST endpoint. | `Lead Engineer` |
| 4. | Move all open issues remaining in the release milestone to the next release milestone. | `Lead Engineer` |
| 5. | Close the release milestone. | `Lead Engineer` |

## Changelog

Release changelogs are created by an automation script that accumulates changelog messages from issues associated with a given milestone.

### Changelog messages

* Changelog messages are added in the PR-related issue, within its reserved section, which is pre-populated from the issue template.
* Changelog messages start with a verb in its imperative form (e.g. “Fix bug xyz”), preferably one of the following words:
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

Maintainers must ensure that changelog messages are clear and follow the formatting guidelines.
