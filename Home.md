Welcome to the English Encyclopedia project wiki. The project turns an Obsidian note collection into a searchable, Wikipedia-inspired website.

**[Read the website](https://yuitof.github.io/encyclopedic_knowledge_of_english_language/)** | **[Source repository](https://github.com/yuitof/encyclopedic_knowledge_of_english_language)**

## Start with your goal

| I want to... | Read this |
| --- | --- |
| Write or improve notes | [Contribute content](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Contributing-content) |
| Publish the website on GitHub Pages | [Deploy the site](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Deploying-the-site) |
| Preview changes or repair missing dates locally | [Local tools and timestamps](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Local-tools-and-timestamps) |
| Understand the branches, build, and components | [Project overview](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Project-overview) |
| Resolve a setup or publication problem | [Troubleshooting](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Troubleshooting) |

Content contributors do not need to install Node or understand the website implementation. Deployers can follow the deployment guide without reading the component reference.

## The two branches

- **`main`** contains the website code and deployment workflow.
- **`vault`** contains notes, attachments, and shared Obsidian settings.

The `.vault-data` submodule connects them for local use. A recursive clone downloads both; GitHub Actions publishes the latest content after a push to either branch. All nonhidden Markdown notes under `vault/notes/` are selected for publication, so keep private drafts outside the shared collection.

The [project overview](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/wiki/Project-overview) explains the rest when you need it.
