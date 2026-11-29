# How does a generated plugin move from this shared repo to its own?

Research for [#15](https://github.com/hoaj/plugins/issues/15), 2026-11-29. Sources: `hoaj/plugins` at [`66959ea`](https://github.com/hoaj/plugins/tree/66959ea), the generator at [`c86d54a`](https://github.com/hoaj/site-cli-creator/tree/c86d54a) (0.25.0), and [cph-activities PR 59](https://github.com/hoaj/cph-activities/pull/59).

Each claim is marked **tested** (run in throwaway local copies), **read** (from source or docs, not run) or **unknown**. No site was called, no `check` or `login` was run, and nothing on GitHub was changed. The own repos are called `hoaj/<plugin>-plugin`, as in the map.

## Short answer

1. **The generator has no supported path.** `new --dir` writes only into an empty folder, `upgrade` reads the layout from `generated.json` and never changes it, and no doc or mode converts a plugin. (read: [`new.ts`](https://github.com/hoaj/site-cli-creator/blob/c86d54a/skills/site-cli-creator/tools/new.ts), [`lib/upgrade.ts`](https://github.com/hoaj/site-cli-creator/blob/c86d54a/skills/site-cli-creator/tools/lib/upgrade.ts), [new.md](https://github.com/hoaj/site-cli-creator/blob/c86d54a/skills/site-cli-creator/reference/new.md), [upgrade.md](https://github.com/hoaj/site-cli-creator/blob/c86d54a/skills/site-cli-creator/reference/upgrade.md))
2. **Editing `generated.json` and then running `upgrade` is a trap.** `install.sh`, both workflows and the Railway guide keep the old repo, path or tag prefix, and for yousee and totalkredit the report does not mention those files. (tested)
3. **As documented, `upgrade` works only for totalkredit.** It refuses logbuy (0.6.0) and yousee (0.9.1): the first generator tag is `v0.10.0`. Both run with `--starters` and a folder taken from the generator's git history. (tested)
4. **Upgrade can come before, with or after the move.** For yousee and totalkredit all three end in the same files with one conflict, if the layout is swapped properly (render the shared and own-repo layouts, merge the difference). Logbuy conflicts on every order, because its shared layout was made by hand. (tested)
5. **An installed copy never follows the plugin to another repo.** The binary and `install.sh` have the release repo fixed and nothing updates itself. Old versions need their releases to stay, under the same tags, in the repo that `hoaj/plugins` redirects to. (tested and read)

## 1. What differs between the layouts

From the layout lines (`#@shared`, `#@standalone`) and tokens in the generator's [`starter/`](https://github.com/hoaj/site-cli-creator/tree/c86d54a/skills/site-cli-creator/starter), [`template.ts`](https://github.com/hoaj/site-cli-creator/blob/c86d54a/skills/site-cli-creator/tools/lib/template.ts), [`render.ts`](https://github.com/hoaj/site-cli-creator/blob/c86d54a/skills/site-cli-creator/tools/lib/render.ts) and [`manifests.ts`](https://github.com/hoaj/site-cli-creator/blob/c86d54a/skills/site-cli-creator/tools/lib/manifests.ts); checked against rendered copies.

| Part | Shared repo | Own repo | Does `upgrade` change it? |
|---|---|---|---|
| `generated.json` | `pluginDir: plugins/<p>`, `tagPrefix: <p>-v` | `.` and `v` | only `generatedWith` (and drops `skills`) |
| Four manifests | `repository` is the shared repo, `homepage` its folder (Copilot's has no homepage) | both the own repo | no |
| Marketplace files | entries in the repo root's | four of its own: `.claude-plugin`, `.cursor-plugin`, `.github/plugin`, `.agents/plugins` | no |
| Workflows | root, `<p>-ci.yml` and `<p>-release.yml`, path-filtered, `PLUGIN_DIR` and `TAG_PREFIX` set | `ci.yml`, `release.yml`, no path filter | yes, by the layout `generated.json` states |
| Daily drift check | the shared repo's own `status/check.ts` | `drift-check.yml`, `scripts/drift-check.ts`, its test | added when the layout is own-repo |
| Tags and releases | `<p>-vX.Y.Z`, title `<p> vX.Y.Z`, never "Latest" | `vX.Y.Z`, normal "Latest" | through the workflow |
| `install.sh` | `REPO`, `OWNER`, `TAG_PREFIX="<p>-v"` | own repo, `TAG_PREFIX="v"` | merged; see the trap |
| CLI | `repo:` in `site.ts`, compiled into the binary | own repo | no (`site.ts` is site code) |
| Feedback skill | every command names the shared repo, adds label `<p>`, reads only `fixed-in:<p>-v…` | own repo, no plugin label, reads `fixed-in:v…` | merged |
| Deploy skill, README | say "in `plugins/<p>` of the shared repo"; no Codex section | own repo, Codex section, daily-check section | merged |
| Labels | `feature`, `drift`, `bug`, `unverified`, `needs-account`, plus `<p>` | the five plus `ci-session` | no; only `new` creates them |
| `LICENSE` | at the shared root | **none**: `new --dir` writes no licence | no |

- The repo name is compiled into the CLI through `site.repo`, which the runtime uses in two places: the MCP "report it" link (`runtime/envelope.ts`) and `doctor`'s repo access check (`runtime/doctor.ts`). Found in the released totalkredit binary: `repo: "hoaj/plugins"`. (tested)
- `scripts/*.ts` and their tests take the folder as `--dir` and are the same in both layouts, except in logbuy (below).
- Local state does not depend on the repo: it is `~/.<plugin>/`, and the session format gained only optional fields from 0.6.0 and 0.9.1 to 0.25.0. A sign-in should survive the move and upgrade. (read; not run on a real session)

**Tag prefix.** `layoutTokens()` derives the prefix from the layout, so `upgrade` ignores `tagPrefix` ([#172](https://github.com/hoaj/site-cli-creator/issues/172)), while `add-skill` uses it. A standard conversion sets `.` and `v` together, so #172 does not block it. Keeping `<p>-v` tags in the own repo does not work: in a copy with `pluginDir: "."` and `tagPrefix: "totalkredit-v"`, `add-skill` gave the new skill `TAG_PREFIX="totalkredit-v"` while the release workflow and first skill kept `v`, so the new skill would look for a release that never exists. (tested)

**logbuy is different.** It was adapted to this repo by hand in generator 0.7 to 0.9 times, so its shared-layout files are edits, not renders: the README, `install.sh`, both workflows, the Feedback and Deploy skills, `scripts/{fixed-in,stale-prs,version-check}.ts` (no `run.ts`) and two tests. `generatedWith: 0.6.0` is also too old: its `mcp.ts` equals 0.7.1 to 0.9.0 and the `newerBases` report points to 0.9.0. (tested)

## 2. Is there a supported path?

No (read). The three workable unsupported ones:

1. **Layout swap.** Render the plugin's Starter version in both layouts and merge the difference three ways, after moving the files. A roughly 30-line script reusing the generator's own `renderStarter` and `mergeStarter` did this in the copies. (tested)
2. **Fresh scaffold, then transplant.** `new --dir` and `add-skill` with 0.25.0, then copy `operations/`, `commands/`, `lib/`, `captures/`, the plugin's own tests, `site.ts`, `SKILL.md` and `cli/bun.lock`; set `repo`, `generatedWith` and the version; `bun run bump minor`; `regen`. Built for all three: typecheck is clean, `regen` ran, and the five plugin script test files (40 tests) pass. (tested) The new Starter's `SKILL.md` lines must still be merged into the plugin's. The tools' label step and admin check were skipped. With it the repo history would be fresh unless the result is committed on top of a filtered history.
3. **Edit `generated.json` and the manifests by hand, then `upgrade`.** Do not use (below).

Whichever is used, these need doing by hand: the six labels (`gh label create`), four manifests, `generated.json`, `repo` in `site.ts`, four marketplace files, a `LICENSE`, and removing the old folder, its workflows and its root marketplace entry. Paths 1 and 3 also move the files and rename the workflows. In this repo the removal must delete `<p>-ci.yml` and `<p>-release.yml` in the same commit: deleting files under `plugins/<p>/` otherwise matches the path filter and starts a release job in a folder that is gone. (read)

A supported path would be one small generator feature (read `pluginDir` from a flag, render the shared and own-repo layouts, merge, rewrite `generated.json`, manifests, `site.ts` and marketplaces). Whether it pays for three plugins is #24's call.

## 3. `upgrade` before, with or after the move

Copies of `plugins/<p>` as of `66959ea`. `--starters` is a folder of `<X.Y.Z>/` copies of `starter/`: the untagged 0.1.0 to 0.9.1 come from the first-parent merges of the generator's `main` at `plugins/site-cli-creator/skills/site-cli-creator/starter`, the tagged ones from the tags.

### (a) In the shared layout (upgrade first)

| | With GitHub tags | With `--starters` from history | Conflicts |
|---|---|---|---|
| totalkredit (0.10.0) | works | same result | `SKILL.md` |
| yousee (0.9.1) | **refuses**: "no Starter code at or below 0.9.1" | works: 14 added, 30 updated, 1 merged | `SKILL.md` |
| logbuy (0.6.0) | **refuses**, same message | works: 14 added, 28 updated | README, Feedback `SKILL.md`, Deploy `SKILL.md` (3 hunks), `hosts/railway.md`, `SKILL.md` |

- (tested) `SKILL.md`'s conflict is the "When NOT to use" list in all three: the Starter reworded a line the plugin had rewritten for its site. Keep the plugin's lines and take the new wording of the last one.
- (tested) Upgraded copies of all three typecheck, `regen` runs, and the five plugin script test files pass (40 tests for yousee and totalkredit, 38 for logbuy, whose scripts it does not touch).
- (tested) For logbuy, `scripts/run.ts` is reported `deletedInPlugin`, and its hand-made workflows and scripts are left as they are. The workflows are not in the report at all, because their closest past base already equals 0.25.0.
- (tested) Setting yousee's `generatedWith` to `0.10.0` first makes the GitHub-tag run work: 0.9.1 and 0.10.0's `starter/` differ only in one README link. It leaves that old link in the README. The same trick on logbuy gives three conflicts and one clean merge (`doctor.ts`), but its README, `railway.md` and `run.ts` problems then go unreported. Prefer `--starters`.
- (tested) The `compare` link in the report is dead (404) for a base below 0.10.0.
- The conflicts above are all in prose files. The result still needs the live check (section 5). An upgrade merged here also releases `<p>-v<next minor>` from this repo.

### (b) Own-repo layout

| Route | totalkredit | yousee | logbuy |
|---|---|---|---|
| **Naive**: edit `generated.json` and manifests, then `upgrade` | 4 conflicts | 4 conflicts | 5 conflicts |
| **Move first** (layout swap at the plugin's own version) | swap: 7 files, 0 conflicts; then `upgrade`: 1 conflict | same | swap: 4 conflicts |
| **Upgrade first**, then swap at 0.25.0 | 1 conflict, then swap: 7 files plus 3 added, 0 conflicts | same | swap: 7 conflicts |
| **One merge** (shared at the old version to own-repo 0.25.0) | 1 conflict | 1 conflict | 7 conflicts |

- (tested) For yousee and totalkredit, move first, upgrade first and one merge give the **same file tree**, except the identity files (manifests, `generated.json`, `site.ts`) that only one of the copies had edited and the labels in the conflict markers.
- (tested) Move first makes `drift-check.yml`, `scripts/drift-check.ts` and its test appear in the upgrade's `added`; upgrade first leaves them out until the swap.
- (tested) **The naive route leaves these silently wrong** for totalkredit and yousee: `install.sh` (`REPO="hoaj/plugins"`, `TAG_PREFIX="<p>-v"`), `ci.yml` and `release.yml` (paths, `working-directory: plugins/<p>`, tag prefix), `hosts/railway.md`. Conflicts appear only in the README, `SKILL.md` and the Feedback and Deploy skills. Reason: upgrade's base and target renders already both say `hoaj/<p>-plugin`, so the plugin's old line counts as its own edit. Logbuy additionally conflicts in `install.sh` but keeps stale `fixed-in`, `stale-prs` and `version-check` code.
- For the logbuy column, the swap after the upgrade ran on a tree that still held the upgrade's conflict markers, and `upgrade` was not run after its move-first swap, since that swap already had conflicts. The transplant route gives the standard layout for all three, also for logbuy. For logbuy it replaces the hand-made scripts and prose, so check its README's and Deploy skill's own content first.

### Recommendation on order (for [#23](https://github.com/hoaj/plugins/issues/23))

The order does not change the effort for yousee and totalkredit. What differs is risk: upgrade first proves the runtime here with a checked release before the repo changes, but publishes one extra release and renders the shared layout once more for nothing. Move first keeps the move commit free of behaviour changes. One PR with both has no separate "before" to compare with when a check fails. For **logbuy**, the transplant is the cleanest, and it makes the move and the upgrade one step.

## 4. Releases and history

### What old installs do

- **The release repo is fixed at build and copy time.** (tested) `install.sh` has `REPO` and `TAG_PREFIX` as text; the binary has `repo` compiled in for reporting. Both say `hoaj/plugins`.
- **Nothing updates itself.** (read) No update check or download is in the runtime. `install.sh` runs only when an agent runs it, and only for the version in the `SKILL.md` next to it (`bin/` missing). It downloads `https://github.com/<REPO>/releases/download/<TAG_PREFIX><version>/…`; when that is not 200 it tries `gh release download`.
- **Someone on an old version keeps working.** (read; the download part tested) The binary makes its calls straight to the site. `install.sh` at totalkredit 0.1.0 still installs today. After the repo is renamed it depends on GitHub's redirect, which `curl -L` follows: an old name of this kind (`hoaj/skills`) answers 301 for release URLs and works with `gh issue list`. #14 covers the limits of the redirect.
- **So the old releases and tags must stay in the renamed repo.** If they were deleted or moved, a fresh install of an old version would get a 404 and a message that blames a release "still being built" or missing access. (tested on a copy pointed at a repo that does not exist: with `gh`: "cannot see … ask hoaj for access"; without: the "still being built" text.) Copying the releases to the new repo serves no old install, because old `install.sh` never looks there.
- **The redirect leads to the marketplace repo, not to the plugin's repo.** A plugin's own new repo is reachable only from a new `install.sh`, which comes with the next plugin version. Whether an installed plugin gets that version after its marketplace source changes is #13.
- **Old Feedback skills** file into `hoaj/plugins` (the renamed repo, with the plugin label) and compare `fixed-in:<p>-v…` labels there. Reports from old installs therefore land in the marketplace repo, and a `fixed-in:v…` label in the new repo is never seen by them. An issue transferred away is no longer found by their duplicate search. (read; transfer not tested)
- **Order matters on a move:** publish `v<next>` from the new repo before any marketplace entry points at it, else `install.sh` finds no release for that version. (tested as above)
- **A hosted remote-mode server** (Railway) is an image built from a checkout. It keeps running, and nothing rebuilds it. (read; whether a host's repo connection or root folder setting needs changing is unknown)

### Tags

`<p>-vX.Y.Z` versus `vX.Y.Z`. `release.yml` publishes a version with no tag of its own prefix, so in a new repo the filtered history's tip without a `v<current>` tag is a candidate for release. Starting with the minor bump avoids publishing the old version again. `fixed-in.ts` finds no previous tag on the first release and reads the whole first-parent history, but asks the new repo which PRs hold each commit and gets none, so it should label nothing. (read)

### Options for history

| Option | Keeps | Result |
|---|---|---|
| Fresh repo | nothing | one commit |
| `git filter-repo` | per-file history | (tested) the files at the tip are identical. With the two workflow files included: logbuy 10 commits, yousee 2, totalkredit 1 |
| `git subtree split` | per-file history | (tested) yousee 2 and totalkredit 1 commit, same tree. logbuy **fails**: a join trailer names a commit that is only in the old private repo. With `--ignore-joins` it works (10 commits). It cannot move the workflow files and carries no tags |

What a filtered history copies (tested):

- **Author email:** all 10 of logbuy's commits carry the maintainer's real author email, as author and committer, and a filtered history would copy it into the new public repo. yousee's and totalkredit's commits (made by GitHub) have noreply addresses only. `--mailmap` rewrites it. It is in this repo's public history already.
- **Trailers:** five of logbuy's commits have co-author trailers; a `--message-callback` removes them.
- **Numbers:** `(#9)` in a commit subject would link to the new repo's #9; `--replace-message` can write `hoaj/agent-marketplace#9`.
- **Other plugins' tags:** they survive in a filtered repo, pointing at this plugin's commits (`yousee-v0.1.1` in logbuy's). Push only this plugin's tags. `--tag-rename yousee-v:v` gives `v0.1.0`, `v0.1.1`.
- **What never carries over:** history before logbuy's import (in the old private repo), releases, issues and PRs. Commit hashes change, so this repo's tags keep pointing at the old commits.

### Options for releases

1. **Leave them** in the renamed repo, with the old tag names. Old installs need nothing else (above). Simplest.
2. **Copy assets** to the new repo under `v…` tags (renamed by `--tag-rename`). Only for a visible version history; the copied binaries still say `repo: hoaj/plugins`.
3. **Delete or move them:** breaks old installs.

## 5. What an upgrade across these versions needs from a person

- **Conflicts to decide** (tested): `SKILL.md`'s "When NOT to use" list in all three. Logbuy also README, Feedback and Deploy `SKILL.md`, `railway.md`, its `run.ts` and `install.sh` (own-repo route), all from hand edits. By upgrade.md's rule, "cannot tell" keeps the plugin's lines and lists the file for the maintainer.
- **Live checks** (read): upgrade.md demands `check --writes` per skill. These plugins have only reads (no write Operation), so it runs the same calls as `check`. logbuy and yousee need a **signed-in session** (yousee's sign-in is MitID); totalkredit needs none. The runtime changed enough in this span that only a live check proves it: from 0.19.0 plain requests send the user's Chrome user-agent and `accept-language`.
- **Captures** (read): not needed. Raw traffic is never written to disk (`capture.ts`: "Raw traffic stays in memory"), only shapes are committed, and nothing in `upgrade`, `regen`, `check`, `build.ts` or the workflows reads `captures/`. A Capture is needed only to add or change a Task or to fix Drift. The committed shapes are still in the repo: 20 files for totalkredit, 40 for logbuy, 232 for yousee.
- **Questions for the maintainer**, not blocking: the daily check's `dailyCheck` per skill (none of the three `site.ts` files has the line, so it means on; a login skill is also skipped until its CI session is stored as a secret), and a `never` list, which none of them has. (read) `regen` hints that no command has an `output` schema (4 each); writing them is optional. (tested)
- **Nothing to do for 0.24.0's `lines` change:** no plugin uses HTML fields. (read: `operations/` and `commands/` have none)
- **A `workflow`-scoped token** to push workflow changes, and admin on the new repo for labels. (read)
- **The name** `hoaj/logbuy-plugin` is taken by the old private repo ([#17](https://github.com/hoaj/plugins/issues/17)): logbuy's new repo cannot exist before that is settled.
- **Precedent:** cph-activities PR 59 (0.12.1 to 0.23.0, a plugin already in its own repo, all skills without login) had 5 hand-ported conflicts to drop, 6 `SKILL.md` conflicts and passed live checks on 12 skills. It moved no layout, so it supports only the upgrade step. Its release is tagged `vX.Y.Z`. (read)

## 6. Not established

- Whether the three Starter-updated runtimes still match the live sites (no `check` was run).
- The full test suites and the Chrome-driving tests on the upgraded copies; those run in CI. One `bun test tests/` on the totalkredit transplant matched more files than meant (the CLI's own tests, the Chrome-driving ones included) and was stopped before it finished; its outcome is not used here.
- What a first push of a filtered history does in GitHub Actions (path filters on a new branch).
- How agent hosts treat an installed plugin whose marketplace source moves (#13), and the redirect's limits (#14).
- Whether a Railway service built from a checkout needs changes.
- Whether anyone but the maintainer installed the plugins: release assets showed 0 to 2 downloads each before this research's own test install.
