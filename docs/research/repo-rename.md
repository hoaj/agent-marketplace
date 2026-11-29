# What survives renaming hoaj/plugins to hoaj/agent-marketplace

Research for [#14](https://github.com/hoaj/plugins/issues/14), 2026-11-29. Never merged. Counts are of `origin/main` at `66959ea` (plugins), `c86d54a` (site-cli-creator), `5280ed0` (slides-skill-creator) and `0e541fd` (cph-activities).

Each claim is marked:

- **tested**: a read-only call (GET, `git fetch`, `gh` reads) against a repo that has been renamed. Unless said otherwise, that is `hoaj/skills`, the old name of `hoaj/site-cli-creator`. It has no releases and no Pages site, so release assets were tested on `charliermarsh/ruff` (now `astral-sh/ruff`) and `jmorganca/ollama` (now `ollama/ollama`). Those changed owner, not name; same redirect as far as can be seen, but not the same case.
- **docs**: GitHub says so, with the URL.
- **source**: read in the code of gh 2.103.2 or of this repo.
- **unknown**: neither.

## Short answer

Nearly everything resolves through the old name, with no stated time limit, until a repo called `hoaj/plugins` exists again. Two things break:

1. **The catalog URL.** `https://hoaj.github.io/plugins/` is not redirected (docs).
2. **GitHub search by the old name.** `gh issue list --repo <old name>` with `--search` or `--label` returns `[]` and exit code 0 (tested). Every installed Feedback skill looks for an existing issue that way, so after the rename it finds none and files a duplicate, without an error.

`hoaj/agent-marketplace` answered 404 on the web and API (logged-in API too), so the name looks free (tested).

## What survives

| Thing | Result | Basis |
|---|---|---|
| `git clone`, `fetch`, `ls-remote` over HTTPS | Served in place: HTTP 200 on the old path, no redirect to follow, so `http.followRedirects` does not matter | tested; [docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository) |
| `git push` by the old name | Works | [docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository), not tested |
| git over SSH | Should work the same | docs say all git operations; not tested (no SSH access where this ran) |
| REST API, GET | 301 to `/repositories/<id>/...`; clients must follow | tested; [docs](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api#follow-redirects) |
| REST API, writes | The docs name 301, 302 and 307 and say to follow them; which one a write gets was not tested | unknown |
| `gh repo view`, `issue view`, `pr view`, `issue list` without filters, `label list`, `api`, `release list` | Work; `repo view` prints the new name | tested |
| `gh issue create` | Looks up the repo through GraphQL, then creates by repo id | [source](https://github.com/cli/cli/blob/v2.103.2/pkg/cmd/issue/create/create.go); the lookup is tested, the write is not |
| `gh issue comment`, `gh secret set` | Expected to work | unknown (writes) |
| Release asset download, anonymous | `releases/download/<tag>/<asset>` gives 301 to the new name, 302 to storage, then 200 | tested (ruff, ollama) |
| `gh release download`, logged in | Works by the old name | tested (ruff) |
| `releases/latest` | 301 | tested |
| `raw.githubusercontent.com` and `codeload.github.com` | 200 in place, same content (raw is cached 300 s) | tested; no docs found |
| Web: repo, `/tree`, `/blob`, `/commit`, `/issues`, `/issues/N`, `/pull/N`, `/pulls`, `/actions`, `/releases`, `/archive` | 301 to the same page | tested |
| Web: `issues/new?title=..&body=..&labels=..` and `issues?q=..` | 301, query string kept | tested |
| Issues, wikis, stars, followers | Redirected | [docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository) |
| Open PRs (#11) | Head branch is in the same repo, so nothing points outside it; old PRs of the renamed repo resolve | tested for links, inferred for the open PR |
| Actions secrets and variables | No statement found. This repo has none (repo or environment), so nothing to lose today | unknown; "none" tested |
| Workflows and the schedule | No statement found. The renamed repo's workflows are active today, but whether they predate its rename was not established | unknown |
| `GITHUB_REPOSITORY` / `github.repository` | Expected to be the new name in runs started after the rename; behaviour of a run in progress or of a re-run of an old run | unknown |
| Rulesets, branch protection, webhooks, deploy keys, forks | None on this repo | tested |

## What breaks

| Thing | Detail | Basis |
|---|---|---|
| `https://hoaj.github.io/plugins/` | A project site is `<owner>.github.io/<repositoryname>` and is the stated exception to redirects. Expected to become a 404, and the site to be at `/agent-marketplace/`. Whether it moves at once or needs a new deployment is unknown: run `pages.yml` after the rename | [docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository), [site types](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#types-of-github-pages-sites) |
| Issue and PR search by the old name | `gh issue list --search` and `--label`, `gh pr list --search`: `[]`, exit 0. Same query by the new name: 37 (`drift`), 2 (label `bug`), 23 (PRs). gh sends any list with a search, label, milestone or type filter to the search API ([source](https://github.com/cli/cli/blob/v2.103.2/pkg/cmd/issue/list/list.go#L235)). Anonymous REST search by the old name is a 422. Also inside a clone whose `origin` still has the old name | tested |
| `uses: <old name>@ref` in a workflow | "GitHub will not redirect calls to an action hosted by a renamed repository". This repo hosts no action and nothing found uses one from it | [docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository); absence tested |
| OIDC subject | Today `repo:hoaj@<owner id>/plugins@<repo id>`: the repo name is in it, so it changes. `pages.yml` is the only workflow here with `id-token: write`, for `deploy-pages`; no cloud trust policy was found in the repo | [docs](https://docs.github.com/en/actions/reference/security/oidc#immutable-subject-claims), current prefix tested |
| Names compared as strings | Anything outside GitHub that matches `hoaj/plugins` as text (an allow-list of marketplaces, for example) does not see a redirect. How the agent hosts behave is [#13](https://github.com/hoaj/plugins/issues/13) | unknown |
| Fine-grained tokens scoped to the repo | No statement found | unknown |

A custom domain keeps a Pages URL through a rename, and the docs recommend one before renaming ([docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository)). `pages.yml` already has a `CUSTOM_DOMAIN` switch. Without one, a user site repo `hoaj/hoaj.github.io` (does not exist today, tested) with a page at `/plugins/` could redirect the old URL and would not use the name `hoaj/plugins`; inferred from how user and project sites share the host, not tested.

## What ends the redirect

- **A new repo named `hoaj/plugins`** ([docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository)), **or a fork at that name** ([docs, transfers](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository): "permanently deleted"). Renaming or transferring another repo to that name presumably does the same (unknown).
- **Changing the account name `hoaj`**: the old name becomes free to claim, and a new owner who creates a repo of the same name overrides the redirect ([docs](https://docs.github.com/en/account-and-profile/concepts/username-changes)). GitHub retires an owner/name pair at an account rename only for a repo with an action on Marketplace, or over 100 clones or Actions uses in the week before ([docs](https://docs.github.com/en/account-and-profile/reference/username-reference)).
- **Deleting the repo, or making it private**: the redirect has nothing public to reach (inferred).
- **Time**: no expiry is documented. `hoaj/skills` still redirects (tested); the date of its rename was not established.

The same rule protects `hoaj/skills`: since the new name is no longer `hoaj/skills`, that redirect is not touched.

## How an installed client downloads a release

`install.sh` (the three copies behave the same here) holds `REPO="hoaj/plugins"`:

1. With curl, it runs `curl -sSL --retry 2 -o <file> -w '%{http_code}'` on `https://github.com/hoaj/plugins/releases/download/<tag>/<asset>`. `-L` follows the redirect; the code it compares with 200 is that of the last response. The same flags against a renamed repo gave 200 after two hops (tested). No login is involved.
2. Only when that is not 200 and gh is logged in, it runs `gh release download --repo hoaj/plugins`. Works by the old name when logged in (tested).
3. Without curl and without a gh login it stops: gh refuses with "To get started with GitHub CLI, please run: gh auth login" even for a public repo (tested). This is so before the rename too.

So an installed copy keeps installing **as long as the renamed repo keeps its release and tag** (`logbuy-v0.6.0`, `yousee-v0.1.0`, `yousee-v0.1.1`, `totalkredit-v0.1.0`). Moving a plugin to its own repo must not delete or move these.

## References

### Counts

| Repo | Lines | Files |
|---|---|---|
| hoaj/plugins | 132 | 38 |
| hoaj/site-cli-creator | 21 | 11 |
| hoaj/slides-skill-creator | 3 | 2 |
| hoaj/cph-activities | 0 | 0 |

These four are all the public `hoaj` repos. Lines that contain `hoaj/plugins` or `hoaj.github.io/plugins`, each counted once below. GitHub code search found no public file outside `hoaj` that names it, but its index is not complete.

### Not covered by the redirect: 23 lines in hoaj/plugins

- **Catalog URL, 11 lines in 7 files**: `.github/workflows/drift-check.yml:4`, `.github/workflows/pages.yml:1,46,51`, `AGENTS.md:14`, `README.md:5,46`, `plugins/logbuy/README.md:7`, `site/DESIGN.md:3`, `site/build.ts:1,14`. `pages.yml:51` (`SITE_URL`) and `build.ts:14` set the canonical URL of the built page, so they are wrong, not just stale.
- **`gh issue list` with a search or label, 9 lines in 6 files**: in each of the three `<plugin>-feedback/SKILL.md`, the Drift/bug lookup and the feature lookup (`logbuy` 37 and 43, `totalkredit` and `yousee` 38 and 44); in each plugin `README.md`, the `--label` line (70, 68, 68). The SKILL.md ones are in users' installed copies.
- **`status/check.ts`, 3 lines** (1 usage, 144, 299): the default when neither `--repo` nor `GITHUB_REPOSITORY` is set. The workflow passes `--repo "$GITHUB_REPOSITORY"`, so CI does not use it. A local run does, and its duplicate search would find nothing.

Also without the repo name in them, so not counted: the `git clone` block in `site/build.ts:235` then runs `cd plugins`, and the MCP paths (`/sti/til/plugins/...`, lines 231 and 243) assume that folder. After `REPO` changes, the clone folder is `agent-marketplace`.

### Compared as strings: change together

- **`site/build.test.ts` 10 lines and `status/check.test.ts` 3 lines** against **`site/build.ts` 4 and `site/DESIGN.md` 4** (constant `REPO`, title, wordmark, links, the spec of these). They agree with each other, so the rename itself fails no test; a change to one side alone does. `status/check.test.ts` passes the name in as an argument, so it needs no change.
- **site-cli-creator `tests/skills-docs.test.ts:60`** requires `/plugin marketplace add hoaj/plugins` in that repo's README. It passes until either changes.
- No code or test here compares `GITHUB_REPOSITORY` with a literal. The workflows read `GITHUB_REPOSITORY` or `github.repository` (23 lines) and so do `fixed-in.ts` and `stale-prs.ts` in each plugin and `status/check.ts`.
- `gh` inside those scripts searches by that value. A run that still carries the old name would search and find nothing (inferred).

### Compiled into the released CLIs

`cli/src/site.ts` (`repo: "hoaj/plugins"`, 3 lines) is compiled in. Found once in each of the darwin-arm64 release assets of logbuy 0.6.0, yousee 0.1.1 and totalkredit 0.1.0 (tested); the other platforms were not downloaded. It is used in two places (source):

- `runtime/doctor.ts:123` runs `gh repo view <repo>`: redirect covers it (tested).
- `runtime/envelope.ts:94` prints `https://github.com/<repo>/issues/new` to an MCP client: redirect covers it (tested).

Neither breaks while the redirect lasts. Changing it takes a release of each plugin.

### Covered by the redirect

hoaj/plugins, 109 lines, of which the 21 compared as strings above and the 3 compiled are counted here too:

| Group | Lines | Files |
|---|---|---|
| Plugin manifests (`homepage`, `repository`) | 21 | 12 |
| Tests (above) | 13 | 2 |
| `marketplace add` and Cursor "Add marketplace" in READMEs | 13 | 4 |
| `gh issue create`, `gh issue comment`, `gh secret set`, `issues/new?` links | 10 | 4 |
| `site/` constants and text (above) | 8 | 2 |
| `install.sh` `REPO` | 3 | 3 |
| `cli/src/site.ts` (above) | 3 | 3 |
| Prose and links in READMEs and SKILL.md files | 38 | 12 |

The `marketplace add` lines are covered as far as git goes. What each agent host does with the name is [#13](https://github.com/hoaj/plugins/issues/13).

`repository` in `.claude-plugin/plugin.json` is also read by the generator (`repoFromManifest`, used by `add-skill` and `upgrade`) to write the repo name into new files. Until it changes, an upgrade writes the old name again (source).

site-cli-creator, 21 lines in 11 files: `README.md` 4; `SPEC.md` 3; `reference/new.md` 3; `AGENTS.md` 2; `tests/scaffold.test.ts` 2 (comments); `tests/skills-docs.test.ts` 2 (one comment, one assertion); `ARCHITECTURE.md`, `.cursor-plugin/marketplace.json`, `tools/lib/render.ts` (comment), and two files in `.claude/skills/improve-site-cli-creator/references/`, 1 each. #10 also named `tools/new.ts`: it has none now.

slides-skill-creator, 3 lines in 2 files: `README.md:40,47`, `.cursor-plugin/marketplace.json:5`.

Open branch: PR #11 changes the three marketplace files and the root README (4 files), which the rename edits also touch, so merge it first. Issue and PR texts that mention the name (about 12 in hoaj/plugins, 23, 4 and 3 in the others, by fuzzy search) are links or prose the redirect covers; leave them.

## What has to change when

**Before the rename**

- Merge or close PR #11.
- Decide what happens to the catalog URL ([#21](https://github.com/hoaj/plugins/issues/21)): a custom domain before the rename keeps one URL that survives.
- Optional, and the only change that helps installed copies: release the Feedback skills with the name looked up first, `repo=$(gh repo view hoaj/plugins --json nameWithOwner --jq .nameWithOwner)`, then `--repo "$repo"`. `gh repo view` by an old name prints the new one (tested), so the search works before and after the rename. It helps only users who update.
- Have no run in progress.

**On the day**

- Rename. Do not create, fork or rename anything to `hoaj/plugins`.
- In the same hour: `SITE_URL` in `pages.yml`, `REPO`, `SITE_URL_DEFAULT`, the title, wordmark, `cd plugins` and the paths in `site/build.ts`, with `site/build.test.ts`; merging it runs `pages.yml`. Check the new Pages URL answers.
- Feedback skills and READMEs: the 9 search lines, with a version bump and release per plugin, unless the lookup above went out first.
- The install instructions (root README, plugin READMEs), so new installs use the new name.
- Run `drift-check.yml` by hand once and read the repo name in its log. Note that its last five scheduled runs (to 2026-11-28) ended `action_required` in 0 s, and there is no `status` branch, so a run that fails then does not show the rename broke it.
- `git remote set-url origin` in every clone: search from a clone with the old remote also finds nothing (tested).

**Later, each before its next release or whenever it is touched**

- Manifests (21 lines), `install.sh`, `cli/src/site.ts`: covered by the redirect, and will change anyway when the plugins move to their own repos.
- Prose, `AGENTS.md`, `site/DESIGN.md`, `status/check.ts` default.
- site-cli-creator: README with `skills-docs.test.ts:60` in one commit; the rest as prose.
- slides-skill-creator: 3 lines.

**Never**

- Delete the releases and tags above while an installed copy still points at them.
- Edit old issues and PRs for the name.

## Not established

- Whether Pages serves the new path before a new deployment, and for how long the old one stays cached.
- Secrets, schedules, fine-grained tokens and runs in progress across a rename.
- Any write by the old name (push, REST, `gh issue create`, `comment`, `secret set`): only reads were made.
- SSH.
