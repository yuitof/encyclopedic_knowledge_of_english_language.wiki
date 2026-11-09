The default local checkout is a starter collection. Your actual notes live in a separate checkout, while GitHub Pages continues deploying the `vault` branch.

| Operation                            | Content used                                                                           |
| ------------------------------------ | -------------------------------------------------------------------------------------- |
| Recursive clone                      | Recorded sample-vault commit in `.vault-data`                                          |
| Build or format with no `VAULT_ROOT` | Current `.vault-data` files                                                            |
| Build or format with `VAULT_ROOT`    | Files in that separate checkout                                                        |
| GitHub Pages                         | Configured production branch (default vault), or pinned sample if the branch is absent |

## Daily work

From the website repository's root, create your live checkout once:

```sh
git clone --branch vault --single-branch https://github.com/yuitof/encyclopedic_knowledge_of_english_language.git ../english-vault
```

Open `../english-vault/vault/` in Obsidian. Commit notes inside `../english-vault` and push to `origin vault`. Pull again after Actions adds timestamp repairs. No submodule pin update on main is necessary for content changes.

From the website's `site/` folder:

```sh
VAULT_ROOT=/absolute/path/to/english-vault npm run build
VAULT_ROOT=/absolute/path/to/english-vault npm run lint:timestamps
VAULT_ROOT=/absolute/path/to/english-vault npm run fix:timestamps
VAULT_ROOT=/absolute/path/to/english-vault npm test
```

The directory must contain `vault/notes/`. Without the variable, these tools use `.vault-data`; builds print the selected source. The formatter also handles the website's own `site/content/` pages and only fills missing dates. The default starter suite checks the examples; other collections use browser checks that discover their articles. Add `SITE_TEST_PROFILE=reference` for this original collection’s full browser matrix. CI verifies the sample and selected production content before deployment.

## Existing checkout migration

Before updating an older checkout, preserve any notes and local Obsidian settings currently inside `.vault-data` by making a separate clone and copying intended uncommitted files into it. Finish/save editor work first. Verify the new live checkout before switching the old submodule to its recorded sample commit with `git submodule update --init --recursive`.

Choose a location such as `../english-vault` for the separate checkout. Open its `vault/` in Obsidian for daily work; the starter's own Obsidian folder is only for examples.

## Start a new repository with sample content

Create an empty GitHub repository first. The following copies main and the starter branch without copying the live branch into your new repository's branch list. Replace both `YOUR-ACCOUNT` and `YOUR-REPOSITORY`:

```sh
git clone --branch main --single-branch https://github.com/yuitof/encyclopedic_knowledge_of_english_language.git my-site
cd my-site
git remote rename origin upstream
git remote add origin https://github.com/YOUR-ACCOUNT/YOUR-REPOSITORY.git
git fetch upstream sample-vault:refs/remotes/upstream/sample-vault
git push origin main
git push origin refs/remotes/upstream/sample-vault:refs/heads/sample-vault
git submodule set-url .vault-data https://github.com/YOUR-ACCOUNT/YOUR-REPOSITORY.git
git add .gitmodules
git commit -m "Use my sample repository"
git push origin main
git switch -c vault upstream/sample-vault
mkdir -p .github/workflows
git show main:site/workflows/vault-publish.yml > .github/workflows/publish.yml
```

Before committing the caller, edit its `uses:` reference to `YOUR-ACCOUNT/YOUR-REPOSITORY/.github/workflows/pages.yml@main`. Commit and push this new `vault` branch, then switch back to main. Update the source copy `site/workflows/vault-publish.yml` on main to match, commit and push it. Initialize the sample submodule with `git submodule update --init --recursive`.

Use the [deployment guide](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Deploying-the-site) to configure Pages, Actions permissions and the environment. You can stop before creating vault and deploy the pinned sample once Pages is configured. Other collections use collection-independent browser checks, so they do not need the original English articles.

The repository still contains older collection history on main; this procedure is not a privacy scrub. Use a separate fresh-history template repository if excluding all historical content is required.

## Maintain the starter

Update examples on `sample-vault`, then deliberately update and commit the `.vault-data` pin on main. `git submodule update --remote .vault-data` follows sample-vault, not live vault. The sample has three Markdown notes, a referenced image, a missing-note example, and a template outside the published notes folder. Shared timestamp plugin files and settings are retained.

The sample branch has no deployment caller. Production selection follows the configured repository/branch, independently of the local sample pin. When that branch is absent, deployment uses the pinned sample without repairing or pushing it. See [Content sources](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Content-sources).
