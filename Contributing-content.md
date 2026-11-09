Write notes on the **`vault` branch**. You can use Obsidian or any Markdown editor; no website build tools are required.

## 1. Get the content

For a content-only checkout:

```sh
git clone --branch vault --single-branch https://github.com/yuitof/encyclopedic_knowledge_of_english_language.git english-vault
cd english-vault
```

Open **`english-vault/vault/`** as the vault in Obsidian, rather than the checkout's top-level folder.

If you already cloned the full website, its `.vault-data` is now a **sample collection**, not your live workspace. Use a separate `english-vault` checkout as above. Website builds and timestamp formatting can read it through `VAULT_ROOT`; content commits in that checkout do not change the website's sample pointer. See [Sample and live vaults](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Sample-and-live-vaults).

## 2. Write a note

Put Markdown files in **`vault/notes/`** and supported images in **`vault/assets/`**. Subfolders are supported. Choose clear filenames; the filename supplies the default article title.

```markdown
---
description: A short explanation of the topic.
tags:
  - vocabulary
---

# Example topic

Explain the topic here. Link related notes with [[Another note]].
Use [[Another note|different display text]] when useful.
Embed an image with ![[example.png]].
```

You may add `title`, `description`, `tags`, `lang`, `created`, and `modified` metadata as needed. Existing dates should be strings such as `"2026-11-09T14:00:00Z"`; missing dates can be repaired automatically after pushing.

Keep these publication rules in mind:

- Every nonhidden `.md` file under `vault/notes/` is selected automatically. A `publish: true` field is unnecessary. **`publish: false` and `draft: true` cause validation errors**, rather than silently hiding a note.
- Use Markdown, note links, and image embeds. Supported image formats are PNG, JPEG, GIF, WebP, and AVIF; only referenced images are copied to the website.
- Avoid raw HTML and extra plugin metadata. Frontmatter `aliases` redirects and `unlisted: true` are not supported for collection notes; displayed wikilink aliases are supported.
- Make note references unambiguous. Missing Markdown targets become temporary blank pages on the website. Missing images stay unresolved; add the actual image when you intend to show it.

Contribute material you have the right to share and identify third-party sources. See the [content license](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/blob/vault/CONTENT-LICENSE.md).

## 3. Optional automatic dates in Obsidian

The checkout includes **Update modified date 1.5.4** and shared settings. In **Settings > Community plugins**, review and exit Restricted mode if you want community plugins to run. Refresh the installed-plugin list if necessary, then enable **Update modified date**.

It preserves an existing `created` date, updates `modified` after typing, and waits 10 seconds after typing stops. Updates are also limited to approximately once per 30 seconds. New missing creation dates come from the file's creation time, so use the [Git-history formatter](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Local-tools-and-timestamps) for older imported notes before editing them. The plugin is optional.

## 4. Commit and push

From the data checkout, with changes reviewed:

```sh
git status
git add vault/notes/ vault/assets/
git commit -m "Add notes about example topic"
git push origin vault
```

These commands require write access. Without it, make a branch based on `vault` in your fork and open a pull request with **`vault` as the base branch**. A maintainer's merge triggers publication; opening the pull request itself does not deploy.

## 5. Check the result

Open the repository's [Actions tab](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/actions). The workflow fills missing dates using Git history, commits repairs back to `vault` if needed, validates the collection, and deploys the site. If it fails, inspect the failed step; the previous deployment stays available.

Pull again after automatic repair:

```sh
git pull --ff-only origin vault
```

Existing `modified` values are not refreshed by the build: maintain them with the editor plugin or edit them yourself. See [Troubleshooting](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Troubleshooting) if your branch has diverged or a note fails validation.
