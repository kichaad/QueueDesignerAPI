# Publication

The owner has requested that agents handle Apps Script publication themselves after requested application changes, using connected integrations only. Google credentials stay in GitHub, not in the Codex workspace. Do not use a browser.

The existing `Apps Script` workflow automatically publishes on pushes to `master` that change `src/**`, `.clasp.json`, or the publication workflow itself. Changes from a task branch must go through a tested pull request; do not publish from the task branch.

After merging, use the GitHub integration to find the `push` workflow run for the exact merged commit SHA, monitor it to completion, verify that the deployment step succeeded, and report its URL and actual result. A merged PR alone is not proof of publication. Do not rerun successful publication unnecessarily.

Manual workflow dispatch remains available for `verify`, `compare`, and `publish`. Use it only when needed and supported by the available integration, and report any limitation rather than switching to a browser. Never print credentials or request secret values in chat.
