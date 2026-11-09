This page is for readers who want to understand how the project works. The [content guide](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Contributing-content) and [deployment guide](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Deploying-the-site) contain the shorter task-specific instructions.

## What the project provides

An English-language Obsidian collection becomes a static website with a Wikipedia-inspired reading interface. The site includes:

- Local full-text search, article contents, and backlinks.
- A recent-article sidebar, a complete article list, sorting, and date filtering.
- A homepage with randomized real-note snippets and a collection count.
- Persistent text-size, reading-width, and light/dark appearance choices.
- An interactive note graph with drag, pan, zoom, neighbor highlighting, and a window-filling view.
- Image embeds, mathematical typesetting, and social-preview metadata.

The website is served as generated files; visitors do not need Obsidian or a database server. Search and interactive controls run in the browser.

## Branches and the submodule

| Location                | Responsibility                                                                                       |
| ----------------------- | ---------------------------------------------------------------------------------------------------- |
| `main`                  | Website implementation, configuration, build scripts, tests, and the shared Pages workflow           |
| `vault`                 | The actual collection, attachments, shared editor setup, and publication caller                      |
| `sample-vault`          | Independently created starter history with three notes, an image, templates, and shared editor setup |
| `.vault-data` on `main` | Submodule pinned to a reviewed `sample-vault` commit                                                 |

In this project, all three branches live in the same GitHub repository. Deployers can select another production branch or a separate content repository; see [Content sources](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Content-sources). They are separate lines of work: contributors do not merge the vault branch into main.

The submodule records a **specific commit**, so a recursive clone reproduces a known collection revision. Its `branch = sample-vault` setting supports explicit sample updates; it does not make ordinary clones follow the branch continuously. After reviewing changes, maintainers can update the recorded pin using `git submodule update --remote .vault-data` and commit `.vault-data` on main. Finish or save local data edits first.

Local builds default to the sample checkout as it stands. Set `VAULT_ROOT` to a separate live checkout to build or format actual notes. Advances in that checkout never touch the sample pin. CI tests the pinned sample in a read-only job and independently checks out the configured production content into `website/.vault-data` for repair, tests and the production build. This project retains its full reference suite; other collections use generic checks. A confirmed missing production branch selects the pinned sample. Deployment requires both jobs to pass.

## From note to website

1. A push to `main` starts the shared workflow; a push to `vault` starts its caller workflow, which invokes the shared one.
2. CI selects production content (or the pinned sample if its branch is absent), checks out website code and full data history, and validates the collection. Same-repository repairs push back to the selected production branch. External content repositories repair in their own workflow and then dispatch the website; sample fallback receives no source writes.
3. Discovery selects all nonhidden Markdown notes and the supported image attachments they reference. Filenames become article routes; duplicate filenames receive deterministic suffixes.
4. Publication checks metadata, paths, links, and image signatures. Missing Markdown references become timestamped blank pages in temporary content; missing image references remain unchanged.
5. Quartz builds pages, resources, and the content index. Additional processing supplies sorting data and static counts, and checks the generated output.
6. Passing tests and build audits allow an artifact to be uploaded and deployed through GitHub Pages.

Original note bodies are preserved in the data checkout. Temporary publication content and generated HTML are separate. The timestamp repair is the deliberate source-writing part of CI; it adds missing fields rather than updating existing values on every push.

## Where the implementation lives

All paths below are relative to `main`'s checkout.

| Path                                          | Purpose                                                            |
| --------------------------------------------- | ------------------------------------------------------------------ |
| `site/quartz/`                                | Upstream Quartz 5 core                                             |
| `site/quartz.config.yaml`                     | Theme and plugin configuration                                     |
| `site/quartz.ts`                              | Custom components, layout registration, and head metadata          |
| `site/custom/`                                | Reading interface and browser behavior                             |
| `site/content/`                               | Homepage, graph, privacy, and license project pages                |
| `site/site-settings.json`                     | Homepage snippet limit                                             |
| `site/scripts/`                               | Discovery, validation, timestamp repair, builds, and output audits |
| `site/tests/`                                 | Publication, history/repair, build, and browser tests              |
| `site/trusted-*.json`                         | Reviewed inventories of resources used in generated output         |
| `.github/workflows/pages.yml`                 | Shared build and deployment workflow                               |
| `site/workflows/vault-publish.yml`            | Maintained same-repository content caller                          |
| `site/workflows/external-content-publish.yml` | External content repair/notification template                      |

### Reading and navigation

`EncyclopediaFrame.tsx` organizes the page. `HeaderSearch.tsx`, `ArticleContents.tsx`, and `WikiExplorer.tsx` adapt search and navigation. Explorer shows recent notes and links to the complete listing and graph. `ArticleSorting.tsx` and its browser script provide the article-list controls; `article-backlinks.ts` supplies backlinks. `Appearance.tsx` manages reading preferences. The main styles are `encyclopedia.scss` and `wiki-reading.scss`.

`HomeHighlights.tsx` supplies the static collection count and the client-side snippet container; its browser script selects real notes. `SiteFooter.tsx` supplies the site footer.

### Graph

`GraphPage.tsx` renders only on `/graph` and wraps `@quartz-community/graph`. D3 calculates the force layout, while PixiJS renders it. The graph reads the built content index, including generated missing-note pages.

The wrapper adapts the plugin runtime for local assets, hover colors, sizing, labels, and camera fitting. `graph-momentum.ts` handles smooth zoom and pinch sensitivity; `graph-circles.ts` provides analytic circle rendering; `graph-window.inline.ts` handles expansion within the browser window. These integrations intentionally check the expected upstream runtime fragments, so plugin upgrades may require reviewing the adapter and resource inventories.

### Build and publication

`discover-vault.mjs` finds notes and referenced images. `corpus-references.mjs` resolves links, and `missing-notes.mjs` creates temporary blank targets. `publish.mjs` validates and stages content; `build.mjs` runs Quartz, copies approved resources, and audits output. `sort-ranks.mjs` supplies sorting data.

`note-timestamps.mjs` holds date handling. `lint-timestamps.mjs` implements the local check/fix commands. `repair-vault-timestamps.mjs` handles CI repair commits and retries concurrent updates without force-pushing. `vault-checkout.mjs` initializes an absent default data checkout without replacing an existing one. `content-source.mjs` selects the CI source and pinned fallback; `dispatch-website.mjs` sends the external repository notification.

## Publication boundaries

Obsidian settings, plugin files, unreferenced attachments, and local workspace layouts are not website content. The shared timestamp plugin is an editor convenience, separate from Quartz's website plugins. Local layouts, caches, dependencies, and build output are ignored by Git where appropriate.

Validation is technical, not an editorial or privacy review. Notes under `vault/notes/` are intended to be public. Repository visibility and Git history are separate from what the website emits; removing content from a build does not erase earlier commits.

For the full rules, see [publication policy](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/blob/main/site/docs/publication.md). Original note/editorial text uses CC BY-SA 4.0; Quartz and third-party software retain their own licenses, including the bundled timestamp plugin's MIT license.
