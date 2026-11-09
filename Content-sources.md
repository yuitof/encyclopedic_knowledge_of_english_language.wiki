Production content can live on another branch or in another repository. Local builds still use `.vault-data` unless you set `VAULT_ROOT`.

## Keep the defaults

No content settings are required for this project: website code comes from main and production notes come from this repository's vault branch. The production source has not changed.

If the configured repository is accessible but its production branch does not exist, Actions deploys the sample commit pinned by `.vault-data`, using the repository and branch settings in `.gitmodules`. It does not update or push that sample. Inaccessible repositories, authentication failures and network/server errors stop the run rather than silently publishing the sample.

## Choose a branch or repository

In the **website repository**, open **Settings > Secrets and variables > Actions > Variables**:

| Variable             | Default                                        |
| -------------------- | ---------------------------------------------- |
| `CONTENT_REPOSITORY` | This website repository, as `owner/repository` |
| `CONTENT_BRANCH`     | `vault`                                        |

Whatever its name, the selected checkout must contain `vault/notes/` and optionally `vault/assets/`.

For a different branch in the same repository, put the caller from `site/workflows/vault-publish.yml` at `.github/workflows/publish.yml` on that branch. Update its reusable workflow reference for your website repository and allow that branch in the Pages environment. Timestamp repairs push back to the selected branch.

For a separate content repository:

1. Set the website's two source variables. Public content needs no extra read secret; private content needs a `CONTENT_TOKEN` secret with read access to that content repository.
2. Copy `site/workflows/external-content-publish.yml` into the content repository as `.github/workflows/publish.yml`.
3. In the content repository, set `WEBSITE_REPOSITORY` to the website's `owner/repository`. Set `CONTENT_BRANCH` there too if the content branch is not its default branch.
4. Add `WEBSITE_DISPATCH_TOKEN` there with **Actions write** permission on the website repository. Private website code also needs `WEBSITE_CODE_TOKEN` with **Contents read** access.
5. Push a content change. Its workflow repairs missing dates with its own repository token, pushes those repairs, then dispatches the website build. Pages deployment stays in the website repository.

The website uses its own source settings when notified; the notifier does not send source overrides. A website build can fill missing external dates in its temporary checkout, but remote repair belongs to the content repository's workflow.

Optional `WEBSITE_BRANCH` and `WEBSITE_WORKFLOW` select the notifier’s tooling/dispatch ref and workflow filename. The defaults are `main` and `pages.yml`. Keep the ref aligned with the website’s default branch, from which the website build reads its code. Both repositories' settings must agree. Follow the [detailed setup guide](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/blob/main/site/docs/content-sources.md) for credentials and permissions.

## Check without deploying

The website workflow's **Run workflow** form accepts one-run source overrides. Uncheck **Deploy** to run validation and tests without replacing Pages. Same-repository production timestamp repairs can still push in this mode.

All deployments require the sample checks and selected-content checks to pass. Other collections use browser tests that discover their own articles; this original collection retains its full reference suite through `CONTENT_TEST_PROFILE=reference`. Local reference testing uses `SITE_TEST_PROFILE=reference`. New collections do not need that setting. If a local checkout was copied from the starter and still contains `sample-vault.json`, use `SITE_TEST_PROFILE=generic` for its expanded collection, or remove that starter marker from the live branch. Keep the marker on the pinned starter branch for its example checks.
