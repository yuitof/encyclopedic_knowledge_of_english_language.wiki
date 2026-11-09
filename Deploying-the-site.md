This site deploys through **GitHub Actions and GitHub Pages**. You do not need to generate HTML on your computer or maintain a hosting branch.

## Publish this repository

Repository administrators should check the following once:

1. Keep **`main`** as the default branch, with production content on **`vault`** by default. Without that branch, the pinned sample is used.
2. Under **Settings > Actions > General**, enable Actions and permit the actions used by the workflow.
3. Under **Settings > Pages**, select **GitHub Actions** as the publishing source.
4. Under **Settings > Environments > github-pages**, allow deployments from **both `main` and `vault`**. Required reviewers, if configured, will pause deployment for approval.
5. Check rulesets and branch protection applying to `vault`. The bot must be allowed to push timestamp-repair commits directly to that branch.

The workflow already requests the needed permissions:

| Permission        | Purpose                                   |
| ----------------- | ----------------------------------------- |
| `contents: write` | Commit missing timestamps back to `vault` |
| `pages: write`    | Create the Pages deployment               |
| `id-token: write` | Verify the deployment's identity          |

These are declared in workflow YAML. A read-only repository default is compatible with the explicit job permissions; a broad write default is not required. Organization policies and branch rules can still restrict access. [GitHub's Pages workflow guide](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) explains the deployment permissions.

After an intended change is pushed to either branch, watch **Actions**. Successful runs repair missing dates, test, build, and deploy. The deployed URL appears in **Settings > Pages** and the deployment job. This project's site is:

https://yuitof.github.io/encyclopedic_knowledge_of_english_language/

No manual copying of `site/public/` or merging `vault` into `main` is needed.

## Deploy your own copy

Use this section only when publishing under a different GitHub account or repository.

### 1. Include the starter branch

Fork or copy **`main` and `sample-vault`**. Include `vault` too if you want the original collection. A repository without the production branch deploys its pinned sample; creating production content can come later. See [Content sources](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Content-sources) for other branch names and separate repositories.

### 2. Point the data submodule at your repository

On your copy's `main` branch, change the `.gitmodules` URL to your own repository:

```sh
git submodule set-url .vault-data https://github.com/YOUR-ACCOUNT/YOUR-REPOSITORY.git
```

Keep the submodule's branch set to `sample-vault`. Commit and push the `.gitmodules` change. Otherwise, recursive clones continue downloading the original project's data.

To start with example notes rather than the original collection, use a new repository containing `main` and `sample-vault`, then create its `vault` branch from `sample-vault` and add the caller workflow. The [sample/live setup guide](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Sample-and-live-vaults#start-a-new-repository-with-sample-content) gives the commands. Do not replace an existing live branch without deliberately preserving its work.

### 3. Update the vault workflow reference

Change this line in **both** locations:

- On `vault`: `.github/workflows/publish.yml`
- On `main`: `site/workflows/vault-publish.yml`, the maintained source copy

```yaml
uses: YOUR-ACCOUNT/YOUR-REPOSITORY/.github/workflows/pages.yml@main
```

Commit the changes to their respective branches. The existing line points to `yuitof/encyclopedic_knowledge_of_english_language`; update it so your fork uses your own website workflow. GitHub's [reusable workflow documentation](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) describes this reference format.

### 4. Enable Pages and run

The default clone previews sample content. Production reads the configured branch (default `vault`) or falls back to the pinned sample when that branch is absent. Both the sample verification job and selected-content build must pass. Apply the settings in the first section to your repository. Forks may require you to enable Actions explicitly. Push an intended change or run the shared workflow using **Actions > Build and deploy English Encyclopedia > Run workflow** on `main`.

The production base URL is obtained automatically from GitHub Pages, including a repository subpath. Update the title, branding, and project pages when making the site your own; the [project overview](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Project-overview) points to the relevant files.

## Updating a deployed site

Content changes go to `vault`; website changes go to `main`. Both trigger publication. GitHub Actions uses the latest `vault` branch even when the local submodule pin is older. Automatic timestamp-repair pushes use `GITHUB_TOKEN` and do not start a second push-triggered run; the current run continues with the repaired data.

See [Troubleshooting](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Troubleshooting) for failed permissions, blocked environments, and missing deployments. Use [Local tools and timestamps](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Local-tools-and-timestamps) if you want a preview before pushing.

## Other content sources

Use [Content sources](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Content-sources) to choose another production branch, connect a separate repository, or validate a source without deploying. No source variables are needed to keep this project’s current vault branch.
