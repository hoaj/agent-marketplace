# AGENTS.md

This repo is the `hoaj` marketplace: a catalog of plugins that live in their own repos. No plugin code goes here. Make a new plugin in its own repo (site-cli-creator's `new --dir`), never with `new --into` this one.

## Listing a plugin

After the plugin's first release, add it to all four files and the README table, with the same name and description:

| File | Source |
|---|---|
| `.claude-plugin/`, `.cursor-plugin/`, `.agents/plugins/marketplace.json` | `{"source": "url", "url": "https://github.com/hoaj/<repo>.git", "ref": "main"}` |
| `.github/plugin/marketplace.json` | `{"source": "github", "repo": "hoaj/<repo>"}` |

- Use the full HTTPS URL ending in `.git`: Claude Code's `owner/repo` shorthand clones over SSH, and Cursor requires the `.git`.
- The listed name must equal the name in the plugin's `plugin.json`. The plugin keeps its own marketplace files, if it has any.
- A plugin's releases need no change here.
- The page (`index.html`, on GitHub Pages) reads `.claude-plugin/marketplace.json`, so it needs no change either. `.nojekyll` lets Pages serve that folder.

Never create a repo called `hoaj/plugins`, this repo's old name: it would end GitHub's redirect.
