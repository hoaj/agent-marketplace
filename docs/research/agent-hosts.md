# Agent hosts: a renamed marketplace, and plugins from other repos

Research for [hoaj/plugins#13](https://github.com/hoaj/plugins/issues/13), 2026-11-29. Each claim is marked **tested** (seen in a run), **source** (read in the host's code), **docs** (read in official docs), **staff** (a host employee's forum post) or **unknown**.

## Summary

| | Claude Code | Copilot CLI | Codex | Cursor |
|---|---|---|---|---|
| Version | 2.1.332 | 1.0.116 | 0.162.0-alpha.17.2 | not run; CLI 2026.11.22 code read |
| Marketplace file | `.claude-plugin/marketplace.json` | `.github/plugin/marketplace.json` | `.agents/plugins/marketplace.json` | `.cursor-plugin/marketplace.json` |
| Entry for a repo-root plugin | `url` | `github` (`url` works too) | `url` | `url` ending in `.git` |
| Follows the rename | yes, tested | yes, tested | yes, tested | unknown |
| Source move, name kept: installed plugin updates | yes, **if the version changes** (tested) | yes (tested) | yes (tested) | unknown; a personal marketplace is pinned (staff) |
| A plugin's own later release arrives | on `plugin update` (tested) | on `plugin update` (tested) | **not** on `marketplace upgrade` or startup unless the catalog has a new commit (tested) | unknown; personal: no (staff) |

Nobody has to reinstall on Claude Code, Copilot CLI or Codex. Three traps decide how the migration must be done:

1. **Claude Code compares version strings only.** A plugin whose first release from its own repo has the version already installed is reported as "already at the latest version" and the old files stay. Give the first release from each new repo a version that differs from the last one released here.
2. **The new repo name cannot be added on top of the old one.** All three hosts refuse a marketplace named `hoaj` while one from another source is registered. Tell existing users to do nothing but update.
3. **Codex refreshes plugins only when the catalog's commit changes.** In a catalog-only marketplace a plugin release makes no catalog commit.

## How it was tested

Runs were on macOS in throwaway config directories (`CLAUDE_CONFIG_DIR`, `COPILOT_HOME`, `CODEX_HOME`, a temporary `HOME`), signed in nowhere. Codex was the CLI bundled in the ChatGPT desktop app, an alpha build.

- **Local simulation.** A small HTTP git server held a catalog `hoaj/plugins` with a dummy plugin at `./plugins/logbuy` 0.6.0, and the same plugin at the root of a second repo. Git's `insteadOf` mapped `https://github.com/hoaj/` to that server, so the hosts saw the production entries and URLs. The source move was a commit to the catalog; the rename was an HTTP 301 from the old repo path to the new one, switched on between two host commands.
- **Real GitHub.** [hoaj/skills](https://github.com/hoaj/skills) is the old name of hoaj/site-cli-creator and redirects. It was added as a marketplace under the old name (at the tag `archive/research/mcp-sdk-bun-compile`, which has marketplace files) and used as a plugin source under the old name. Only plugin files were fetched; no plugin was run.

Not covered: Windows and Linux, interactive sessions, each host's desktop or IDE surfaces, and any Cursor run.

## 1. Marketplace files and entries

### Claude Code

Reads `.claude-plugin/marketplace.json` ([docs](https://code.claude.com/docs/en/plugins/marketplace-reference.md)).

```json
{
  "name": "site-cli-creator",
  "source": { "source": "url", "url": "https://github.com/hoaj/site-cli-creator.git" },
  "description": "..."
}
```

- `url` installs and updates over HTTPS, with or without `.git`, with or without `ref` (tested).
- `github` (`{"source": "github", "repo": "owner/repo"}`) clones over SSH first. On real GitHub, with an `ssh` that always fails, the install failed (tested). The docs say `claude plugin install` in the shell can fall back to HTTPS, but installs from `/plugin` and plugin updates do not ([docs](https://code.claude.com/docs/en/plugins/host-marketplace.md)). Do not use it.
- **Do not use `git-subdir` with `"path": "."` or `"./"`.** The install reports success, but the plugin has no files; `claude plugin list --json` shows "has nothing to copy: its folder is empty" (tested). `"path": ""` is rejected.
- A bare `"owner/repo"` or URL string as `source` is rejected: a string must start with `./` (tested).

### GitHub Copilot CLI

Looks for `marketplace.json`, `.plugin/marketplace.json`, `.github/plugin/marketplace.json`, then `.claude-plugin/marketplace.json`, in this order ([docs](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)).

```json
{
  "name": "site-cli-creator",
  "source": { "source": "github", "repo": "hoaj/site-cli-creator" },
  "description": "..."
}
```

- `github` clones `https://github.com/<repo>.git` (tested on real GitHub, with no working SSH). `url`, and `git-subdir` with `"path": "."`, also install (tested). A string source is a path in the marketplace, never a repo (tested).
- An entry with an invalid source object rejects the **whole** marketplace: "Invalid marketplace.json: plugins.0.source" (tested).

### Codex

Looks for `.agents/plugins/marketplace.json`, `.agents/plugins/api_marketplace.json`, `.claude-plugin/marketplace.json`, then `.cursor-plugin/marketplace.json` ([source](https://github.com/openai/codex/blob/8b2a4a40a9fd10b7371ceaaf4d9b3d2cdcdef4df/codex-rs/core-plugins/src/marketplace.rs#L20-L25)). The Claude file works as a fallback, and the Cursor file too (tested; the [docs](https://developers.openai.com/codex/plugins/build) mention only the Claude one). So `hoaj/plugins` already works in Codex today, through its Claude file.

```json
{
  "name": "hoaj",
  "interface": { "displayName": "hoaj" },
  "plugins": [
    {
      "name": "site-cli-creator",
      "source": { "source": "url", "url": "https://github.com/hoaj/site-cli-creator.git" },
      "policy": { "installation": "AVAILABLE", "authentication": "ON_INSTALL" },
      "category": "Productivity"
    }
  ]
}
```

- The docs say to use `url` for a plugin at the repository root and `git-subdir` for a subdirectory ([docs](https://developers.openai.com/codex/plugins/build)). `url` was tested on real GitHub.
- `github` is not a source Codex knows, and `git-subdir` with `"."`, `"./"` or `""` is refused. Such an entry is silently dropped from the list: "plugin was not found in marketplace" (tested, and [source](https://github.com/openai/codex/blob/8b2a4a40a9fd10b7371ceaaf4d9b3d2cdcdef4df/codex-rs/core-plugins/src/marketplace.rs)). A `url` needs no `ref`.
- An entry whose repo cannot be cloned makes `marketplace upgrade` fail for that plugin; the installed copy stays (tested).

### Cursor

The Cursor CLI reads `.cursor-plugin/marketplace.json`, then `.claude-plugin/marketplace.json` (source: the schema in the CLI package 2026.11.22-e9042b2, `index.js`, which the [installer](https://cursor.com/install) points to).

```json
{
  "name": "site-cli-creator",
  "source": { "source": "url", "url": "https://github.com/hoaj/site-cli-creator.git", "ref": "main" },
  "description": "..."
}
```

- That code accepts a string, `github` (`repo`), `url` or `git-subdir` (`url`, `path`), each with an optional `ref` and `sha`. For `url` and `git-subdir` the URL **must** end in `.git`.
- An external plugin on a host other than github.com is rejected; hoaj's are all on github.com.
- `ref` is included because install looks up `main` when no branch is stored ([staff](https://forum.cursor.com/t/allow-to-define-tracked-branch-for-cursor-plugin-installatation/174428)).
- Not run. The entry follows from the code and the staff post.

## 2. Renaming the marketplace repo

GitHub redirects git operations on a renamed repo, but **not** its GitHub Pages site ([docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository)), so `hoaj.github.io/plugins` stops working. Creating a new repo with the old name ends the redirect.

| | Claude Code | Copilot CLI | Codex |
|---|---|---|---|
| Add a marketplace by its old name, real GitHub | works (tested) | works (tested) | works (tested) |
| Refresh a marketplace renamed after it was added | works (tested, simulated) | works (tested, simulated) | works (tested, simulated) |
| Installed plugin gets a release made after the rename | yes (tested, simulated) | yes (tested, simulated) | yes, with a new catalog commit (tested, simulated) |
| Plugin entry with the old repo name, real GitHub | works with `url` (tested) | works (tested) | works with `url` (tested) |
| Stored source after the rename | keeps the old name | keeps the old name | keeps the old name |

In these runs the hosts shelled out to `git`, which follows the 301. The old name therefore stays in each user's config for good, and the redirect must live as long.

**Adding the new name while the old one is registered fails on all three** (tested), because the marketplace name is the same:

- Claude Code: `Cannot add marketplace "hoaj": its source doesn't match its extraKnownMarketplaces entry`.
- Copilot CLI: `Marketplace "hoaj" already registered`.
- Codex: `marketplace 'hoaj' is already added from a different source; remove it before adding this source`.

A user who wants the new name in their config:

- **Claude Code:** `claude plugin marketplace remove hoaj` uninstalls its plugins and deletes their saved options and data, so they must be installed again (tested). Editing `repo` under `extraKnownMarketplaces` in the user `settings.json` and then running `claude plugin marketplace add hoaj/agent-marketplace` keeps the install and it updates (tested).
- **Copilot CLI:** `copilot plugin marketplace remove hoaj --force` uninstalls the plugins; without `--force` it refuses (tested). Editing `repo` in `settings.json` keeps the install, and `copilot plugin update` then works (tested).
- **Codex:** `codex plugin marketplace remove hoaj`, then `add hoaj/agent-marketplace`, keeps the plugin enabled at its old version; `codex plugin add logbuy@hoaj` then fetches the new one (tested).

**Cursor:** unknown. Parsing partly happens on Cursor's servers.

## 3. Source moves, names stay

Simulated on all three hosts: install `logbuy@hoaj` 0.6.0 from `./plugins/logbuy`, change the entry to the other repo, then update. The id `logbuy@hoaj` and the enabled state survive everywhere.

**Claude Code: updates, no reinstall, provided the version differs** (tested).

- `claude plugin update logbuy@hoaj` refreshed the catalog and went 0.6.0 to 0.6.1 from the new repo, also when the move and the rename happened together. Within about 30 seconds of the last refresh it uses the catalog it has; `claude plugin marketplace update hoaj` forces it.
- Same version in the new repo: "already at the latest version (0.6.0)" and the old files stay, although the new repo was cloned. `plugin install` says it is already installed; uninstall and install gets the new files.
- A different version is enough; a lower one (0.5.0) was also taken as the update.
- Auto-update is off by default for a marketplace like this one ([docs](https://code.claude.com/docs/en/plugins/loading.md)). With it on, it runs in an interactive session after a random delay of up to ten minutes; that was not tested.

**Copilot CLI: updates, no reinstall** (tested). `copilot plugin update logbuy@hoaj` refreshes the catalog and takes the files from the new repo. With the same version it says "already at latest" but still replaces the files. Auto-update needs `autoUpdate: true` on the marketplace in the user's settings ([docs](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)).

**Codex: updates, no reinstall** (tested).

- `codex plugin marketplace upgrade` reinstalled the plugin from the new repo, also with the same version, also for a user who had installed through the Claude file before the Codex file existed.
- It also happens unattended: starting `codex app-server` on an old config, with the move and the rename done, upgraded the catalog and the plugin.
- Later releases are the problem. With a new plugin version and no new catalog commit, `marketplace upgrade` says "already up to date", and app-server startup does nothing more. `codex plugin add logbuy@hoaj` fetched the new version, and so did the app-server's `plugin/list` request (tested), which compares versions ([source](https://github.com/openai/codex/blob/8b2a4a40a9fd10b7371ceaaf4d9b3d2cdcdef4df/codex-rs/core-plugins/src/manager.rs#L3359)). When the user interface sends that request was not established. A catalog commit for each plugin release would make updates automatic; without it, users run `codex plugin add` again.

**Cursor:** unknown, not run. Staff say a **personal** marketplace stays on the commit it was first imported at: `agent plugin marketplace update` "re-reads the same pinned commit", and removing and adding it again can land on the old one; no fix as of 2026-11-05 ([staff](https://forum.cursor.com/t/add-plugin-github-imports-can-get-stuck-on-stale-plugin-versions/163895)). The same post says Cursor imports a marketplace from a clone Claude Code has under `~/.claude/plugins/marketplaces/`, at that clone's commit. If the pinning holds, a personal install never sees the source move. Whether it still holds when the entry names another repo is unknown. A team marketplace is refreshed by an admin, or on push with Auto Refresh, which needs the Cursor GitHub App on the repo ([docs](https://cursor.com/docs/plugins.md)); that covers pushes to the catalog, and whether a push to a plugin's own repo counts is unknown.

## 4. Can Cursor list a plugin from another repo?

**Yes, most likely. The README here is wrong or out of date**, and the other marketplace the maintainer runs, whose Cursor file lists only plugins from other repos, uses a supported form. Evidence, strongest first:

1. The shipped Cursor CLI parses `github`, `url` and `git-subdir` sources and has code that clones the external repo (source, CLI 2026.11.22).
2. Cursor staff told a user, on 2026-10-12, to use "the same object form Claude Code uses" in `marketplace.json`; the user replied that `git-subdir` with `url` "worked like charm" (Cursor 3.24.12, [staff](https://forum.cursor.com/t/allow-to-define-tracked-branch-for-cursor-plugin-installatation/174428)). In that thread the entry pointed to the same repo.
3. The docs say `source` is a "path to plugin directory, or object with `path` and options", without naming the options ([docs](https://cursor.com/docs/reference/plugins.md)).

Against it: Cursor's published [schema](https://github.com/cursor/plugins/blob/main/schemas/marketplace.schema.json) allows only a string ("or a remote URL"), and in March 2026 a user reported that a plugin in another repo was not indexed ([forum](https://forum.cursor.com/t/cursor-2-6-team-marketplaces-for-plugins/153484)); that user wrote `{"type": "github", "owner": ..., "repo": ...}`, which is not the accepted shape. Likely the README was right about an earlier version.

**Plans:**

- **Team marketplaces:** Teams (one) and Enterprise (unlimited) only ([docs](https://cursor.com/docs/plugins.md)).
- **Personal marketplaces:** `agent plugin marketplace add <git-url>` and `/plugin marketplace add` in the CLI ([docs](https://cursor.com/docs/cli/changelog.md)), and `/add-plugin <url>` in the IDE. No plan requirement is documented; a user on a Personal plan reports using it ([forum](https://forum.cursor.com/t/add-plugin-github-imports-can-get-stuck-on-stale-plugin-versions/163895)). Whether every individual plan allows it is unknown.
- **Cloud Agents** load marketplace plugins only from GitHub, or from Cursor's own mirror ([staff](https://forum.cursor.com/t/cloud-agents-marketplace-plugins-hosted-on-azure-devops-dev-azure-com-are-silently-dropped-github-hosted-plugins-install-fine/172143)).

Listing is the smaller problem: on a personal marketplace the pinning in section 3 means users do not get updates.

## Not established

- Anything in Cursor by running it: the entry, the rename, the source move, and which plans allow a personal marketplace.
- Claude Code's background auto-update and Copilot CLI's session-start auto-update across the move. The manual commands were tested.
- When Codex's interface asks for `plugin/list` in normal use, and whether a stable Codex release behaves like the alpha that was tested.
- Claude Code's HTTPS fallback for `github` sources on a machine with no SSH key. The test used an `ssh` that fails outright.
- Real GitHub's redirect for a marketplace renamed between two updates. The redirect itself was tested on real GitHub, the order of events only in the simulation.
