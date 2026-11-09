Start with the failed step in the repository's **Actions** tab. A validation or test failure prevents a new deployment; the previous site remains available.

## The vault directory is empty

From the website checkout's root:

```sh
git submodule update --init --recursive
```

Local builds can initialize an absent or empty default submodule too. If `.vault-data` contains files but is incomplete, repair or move that checkout deliberately; the build will not replace it.

For an older Git-worktree setup, move it aside with `git worktree move .vault-data ../vault-data-worktree`, then initialize the submodule. Keep the old checkout until intended local changes have been transferred.

## Git says detached HEAD

This is normal in `.vault-data`: it reproduces the sample commit recorded on main. For daily live-note work, use a separate checkout with `git clone --branch vault --single-branch <repository-url> ../english-vault`, then open its `vault/` folder in Obsidian. Select it for local website tools using `VAULT_ROOT`. Do not switch the starter submodule to vault as part of ordinary content work.

## A push is rejected after timestamp repair

Actions may have added a repair commit to `vault`. Start by fetching the new history:

```sh
git fetch origin vault
git status
```

If you have no separate local commits, `git pull --ff-only origin vault` can advance your branch. If both sides have commits, finish or save uncommitted edits, then deliberately rebase your local commits onto `origin/vault` or merge it. Resolve conflicts and push normally. Do not force-push over the bot's or another contributor's work.

## A note fails validation

Common causes include unsupported frontmatter properties, invalid date strings, raw HTML, ambiguous note links, and unsupported attachments. `publish: false`, `draft: true`, frontmatter `aliases`, and `unlisted: true` are not ways to hide collection notes; they are rejected. Move private drafts outside the shared publication collection instead.

Use `[[Note|display text]]` for a displayed alias. Add the real image file for a broken embed. Missing Markdown targets can become temporary blank pages, but ambiguous links still require correction. The [content guide](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Contributing-content) lists the supported formats.

## Modified dates do not change after editing

The formatter and Actions only repair missing fields. They preserve an existing `modified` value.

To maintain dates while writing, enable **Update modified date** under Obsidian's Community plugins. Each installation must decide whether to exit Restricted mode. The shared typing-only setting waits 10 seconds after typing stops, and the plugin also limits updates to approximately once per 30 seconds. External edits and some mouse-only property changes are not typing events.

## Local formatting refuses to use filesystem dates

A tracked file without usable history is an error, not a reason to use checkout time. A staged new file has no commit dates yet: format it before staging, or commit it and run the formatter afterward. For a shallow clone, fetch full history with `git fetch --unshallow` in the data checkout. Existing invalid fields require a deliberate correction.

## No workflow starts after a vault push

Confirm that `.github/workflows/publish.yml` exists **on `vault`**, Actions is enabled, and the push reached that branch. In a fork, its reusable-workflow reference must point to your repository. A pull request alone does not deploy. See [Deploy the site](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Deploying-the-site).

## Actions cannot push repairs or deploy

Check the caller's and build job's `contents: write`, plus rules protecting `vault`. Deployment also needs `pages: write`, `id-token: write`, **Pages > GitHub Actions**, and a `github-pages` environment allowing both branches. Required reviewers can pause a run for approval.

Repository-default write permissions do not bypass branch protection. A permission failure or repeated concurrent edits stops repair and deployment rather than overwriting changes.

## The preview or deployed site looks outdated

Local preview serves the last build: rebuild and refresh. The default local build intentionally shows sample content. Set `VAULT_ROOT` to your live checkout to preview actual notes, and pull that separate vault branch deliberately after saving local work. The builder never updates either checkout automatically.

On GitHub, inspect the latest run and its deployment URL. Runs are serialized, so a newer run may be queued. CI uses the latest remote vault branch, independently of the recorded submodule pin.

## A fork downloads the original collection

Update `.gitmodules` to your repository's URL and synchronize the submodule configuration. Also update both copies of the vault workflow reference. The [fork deployment steps](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Deploying-the-site#deploy-your-own-copy) identify the exact files.

## External content does not deploy

Check the content repository's workflow first: it must finish repair and successfully notify the website. Confirm its `WEBSITE_REPOSITORY`, branch setting and `WEBSITE_DISPATCH_TOKEN` with Actions write access to the website. The website's `CONTENT_REPOSITORY` and `CONTENT_BRANCH` must point back to the intended content. Private repositories need the read credentials described in [Content sources](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Content-sources).

A missing production branch selects the pinned sample only after repository access succeeds. A repository 404, credential failure, rate limit or network error stops the build; it does not mean sample fallback is safe. If custom notes unexpectedly fail original-article tests, remove `CONTENT_TEST_PROFILE=reference` from that site's Actions variables so it uses generic collection checks.
