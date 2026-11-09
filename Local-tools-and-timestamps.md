These tools are optional for content contributors. Use them when you want to preview the site, repair historical timestamps, or work on the website code.

## Download and preview

Use **Node 24** and **npm 10.9.2 or newer**. Start with a full checkout:

```sh
git clone --recurse-submodules https://github.com/yuitof/encyclopedic_knowledge_of_english_language.git
cd encyclopedic_knowledge_of_english_language/site
npm ci
npx quartz plugin install --from-config
npm run build
npm run preview
```

With `VAULT_ROOT` unset, this builds the pinned **sample-vault** collection in `.vault-data`. To preview your actual collection, prefix the build with `VAULT_ROOT=/absolute/path/to/english-vault`. Open **http://127.0.0.1:8080/**. This is a static preview: rebuild after editing source notes or website files, then refresh the browser.

For an existing clone without initialized data, run `git submodule update --init --recursive` from the repository root. A build can also initialize an absent or empty default submodule. It does not fetch or replace an existing data checkout, so local edits remain in place.

## How timestamps are maintained

| Tool                                           | What it does                                                            |
| ---------------------------------------------- | ----------------------------------------------------------------------- |
| Obsidian's bundled Update modified date plugin | Maintains `modified` while typing and optionally adds missing `created` |
| Local timestamp formatter                      | Fills missing fields; does not refresh existing dates                   |
| GitHub Actions repair                          | Fills missing fields from full Git history and pushes a repair commit   |

The local formatter and Actions preserve existing valid values. For missing fields, `created` uses the first relevant note commit and `modified` the latest. Git follows renames where it can and excludes the known timestamp-repair commits. These dates describe recorded history: they cannot recover writing dates from before a note's first Git import.

Only the **local formatter** can fall back to filesystem dates when no history exists and the file is untracked. Actions requires Git history. Local builds can also use filesystem fallback in generated content when history is unavailable, without rewriting the note.

## Check or fill missing fields

From `site/`:

```sh
npm run lint:timestamps
npm run fix:timestamps
```

The first command is read-only. With `VAULT_ROOT` unset, the second adds missing fields to the sample notes in `.vault-data/vault/notes/` and to `site/content/`. With `VAULT_ROOT` set, it targets that separate data checkout and `site/content/`, preserving note bodies and filesystem modification times. Neither command stages, commits, or pushes changes. Review additions before committing them in the appropriate checkout.

A staged new file is already tracked but has no commit history, so the formatter reports an error rather than inventing dates. Format new notes before staging, or commit them first and let the formatter or Actions recover dates from that commit. Missing dates in a shallow tracked checkout also cause an error; fetch full history first. Invalid existing dates are reported, not replaced.

## Use a different data checkout

`VAULT_ROOT` points to the directory **containing `vault/`**, rather than `vault/notes/` itself. For example, from `site/` on macOS/Linux:

```sh
VAULT_ROOT=/absolute/path/to/english-vault npm run build
VAULT_ROOT=/absolute/path/to/english-vault npm run fix:timestamps
```

For a repository-subpath preview, set `SITE_BASE_URL=example.invalid/your-repository` when building. Do not include `https://` in that variable. `SITE_OUTPUT=public-review` selects a separate ignored output directory; use the same variable when previewing it.

## Tests for website changes

`npm run test:publication` checks publication rules. `npm run check:types` checks TypeScript. After a successful build, `npm run test:output` audits the generated site. `npm test` runs the full suite, including builds and browser checks at root and repository-subpath URLs. It selects starter-specific checks for the sample checkout and collection-independent checks for other data. To run this original collection’s full browser matrix, use `VAULT_ROOT=/absolute/path/to/english-vault SITE_TEST_PROFILE=reference npm test`. This project’s CI retains that matrix and also verifies the pinned sample; both jobs must pass before deployment.

Browser tests use installed Chrome on macOS or Playwright Chromium; install Chromium with `npx playwright install chromium` when needed. The full suite uses local ports 4173 and 4174 and can take several minutes. Content-only contributors can rely on Actions instead.
