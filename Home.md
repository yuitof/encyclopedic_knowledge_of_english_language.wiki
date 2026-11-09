Welcome to the English Encyclopedia project wiki. The project turns an Obsidian note collection into a searchable, Wikipedia-inspired website.

**[Read the website](https://yuitof.github.io/encyclopedic_knowledge_of_english_language/)** | **[Source repository](https://github.com/yuitof/encyclopedic_knowledge_of_english_language)**

## Start with your goal

| I want to...                                    | Read this                                                                                                                          |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Choose production branch or repository          | [Content sources](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Content-sources)                       |
| Choose sample or live content                   | [Sample and live vaults](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Sample-and-live-vaults)         |
| Write or improve notes                          | [Contribute content](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Contributing-content)               |
| Publish the website on GitHub Pages             | [Deploy the site](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Deploying-the-site)                    |
| Preview changes or repair missing dates locally | [Local tools and timestamps](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Local-tools-and-timestamps) |
| Understand the branches, build, and components  | [Project overview](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Project-overview)                     |
| Resolve a setup or publication problem          | [Troubleshooting](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Troubleshooting)                       |

Content contributors do not need to install Node or understand the website implementation. Deployers can follow the deployment guide without reading the component reference.

## Code and content

- **`main`** contains the website code and deployment workflow.
- **`vault`** contains notes, attachments, and shared Obsidian settings.

The `.vault-data` submodule pins **sample-vault**, a small starter collection. Without `VAULT_ROOT`, local builds and formatting use that sample. Keep live content in a separate checkout of **vault** and select it with `VAULT_ROOT`. By default, GitHub Actions publishes the latest **vault** branch after a push to main or vault. [Content sources](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Content-sources) explains other branches/repositories and the pinned sample fallback when the production branch is absent. See [Sample and live vaults](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Sample-and-live-vaults) for the workflow. All nonhidden Markdown notes under `vault/notes/` are selected for publication, so keep private drafts outside the shared collection.

The [project overview](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Project-overview) explains the rest when you need it.
