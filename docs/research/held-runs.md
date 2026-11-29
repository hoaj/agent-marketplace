# Why GitHub holds the daily drift check

Research for [hoaj/plugins#16](https://github.com/hoaj/plugins/issues/16) (map: [#12](https://github.com/hoaj/plugins/issues/12); background: [hoaj/site-cli-creator#184](https://github.com/hoaj/site-cli-creator/issues/184)). Read on 2026-11-29 with GET-only API and page reads. Nothing was approved, rerun, dispatched, cancelled or changed. This branch is never merged.

Each claim is marked **[observed]** (API, log or run page), **[docs]** (GitHub's own text) or **[inference]**.

## Answer

1. GitHub flagged the **workflow file**. The held run's page says: "GitHub detected that this workflow file may be malicious. It will not run until someone with write access approves it." [observed: [run 46153490105](https://github.com/hoaj/plugins/actions/runs/46153490105)]
2. `SECRETS_JSON: ${{ toJSON(secrets) }}` is very likely what it flagged. Removing that one line made hoaj/cph-activities' runs start, and another public repo shows the same pattern. GitHub does not publish the rule, so this stays an inference. For hoaj/plugins itself it is untested.
3. hoaj/plugins' drift check has **never run**, not once since it was added. "Held since 2026-10-29" and "last executed 2026-10-28" are wrong: every earlier run was held too and later expired into `failure`.
4. The `status` branch was never written.
5. "An approval covers one run only" (#184) does not follow from the cph-activities runs. An approval may cover a file version.

## What GitHub says

- Since 2026-07-28 Actions holds runs "identified as potentially malicious" in public repositories. A collaborator with write access must approve in "an authenticated web session". It is automatic and has no setting. The criteria are not given. [docs: [changelog](https://github.blog/changelog/2026-07-28-github-actions-holds-unproven-workflows-for-approval/)]
- "Workflow runs that have been awaiting approval for more than 30 days expire and are marked as failed. An annotation explains that the approval expired." That page is about fork pull requests; the runs below show the same for held runs. [docs: [approve runs from forks](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/approve-runs-from-forks)]
- The secrets context holds every secret available to the run, and `GITHUB_TOKEN` is always in it. [docs: [contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#secrets-context)] So `toJSON(secrets)` hands over the token even in a repo with no secrets. cph-activities' approved run log has one key in it, `github_token`, value masked. [observed: run 46095365904]
- GitHub recommends least-privilege credentials in workflows. [docs: [secure use](https://docs.github.com/en/actions/reference/security/secure-use)]
- The REST `/approvals` endpoint lists **environment** approvals only, and `POST …/approve` is for fork pull requests. [docs: [workflow runs](https://docs.github.com/en/rest/actions/workflow-runs)] `/approvals` returned `[]` for every run checked, including the approved one. [observed] So the API does not show who approved a held run. An approval shows only as a second attempt.

## hoaj/plugins

All times UTC.

| When | What |
|---|---|
| 2026-10-17 15:08 | Repo created. [observed] |
| 2026-10-17 23:38 | [#1](https://github.com/hoaj/plugins/pull/1) merges, with `drift-check.yml`. The file is the same blob, `20c19a26`, at the first and the latest scheduled run. [observed] |
| 2026-10-18 09:38 to 2026-11-28 14:12 | 42 scheduled runs, all attempt 1, all with **zero jobs**. [observed] |

- Runs 10-18 to 10-29 (12 runs) now show `failure`. Each was last updated 30.04 days after it was created, and the page of all 12 says "This workflow run required approval but was not approved before it expired". [observed, e.g. [run 39116133187](https://github.com/hoaj/plugins/actions/runs/39116133187) and [run 40866035098](https://github.com/hoaj/plugins/actions/runs/40866035098)]
- Runs 10-30 to 11-28 (30 runs) show `action_required`. The banner is present on the three checked (first, middle, last). [observed]
- So the line between the two groups is the 30-day expiry, and it moves forward a day each day. The run of 10-29 was still `action_required` when #184 was written and is now `failure`. [observed + inference]
- No run has a successful or approved attempt. [observed]

### The `status` branch

Never written, on these grounds:

- The [repository activity log](https://api.github.com/repos/hoaj/plugins/activity) covers every branch creation and deletion since the repo was created, and `status` is not in it. [observed] `git/matching-refs/heads/status` is empty. [observed]
- The step that creates it is inside a job that never started (above). [observed]
- The workflow's `Labels` step creates `ci-session`, and that label does not exist in the repo. [observed]
- The last step dispatches `pages.yml`. There are no `workflow_dispatch` runs in the repo at all. [observed]

There are no logs to read, because there were no jobs. `pages.yml` builds without status when the branch is missing, so the catalog has shown "Ikke tjekket" throughout. [observed in `pages.yml`; inference for the page itself]

## hoaj/cph-activities

Workflow file versions (blob): `40756e27` at 357154e6, `e3ea9532` at 2e1896a9, `68d1ea74` at 194f7564, `f5e565d9` at 0e541fde.

| Time (2026-11-28) | Run | Event | Commit | `toJSON(secrets)` | Result |
|---|---|---|---|---|---|
| 01:52:48 | [46095302880](https://github.com/hoaj/cph-activities/actions/runs/46095302880) | dispatch | 357154e6 (main) | yes | held, zero jobs |
| 01:53:36 | [46095365904](https://github.com/hoaj/cph-activities/actions/runs/46095365904) | dispatch | 357154e6 (main) | yes | attempt 1 held |
| 11:42:17 | same run, attempt 2 | | same | yes | success |
| 12:40:56 | (commit) | | 2e1896a9 | yes | timeout raised to 150 min; new file version |
| 12:49:44 | [46146577316](https://github.com/hoaj/cph-activities/actions/runs/46146577316) | dispatch | 2e1896a9 (main) | yes | held |
| 12:50:24 | [46146634447](https://github.com/hoaj/cph-activities/actions/runs/46146634447) | dispatch | 194f7564 (branch) | **no** | success |
| 13:09:39 | (commit) | | 0e541fde, [#64](https://github.com/hoaj/cph-activities/pull/64) merged | no | |
| 13:09:49 | [46148225102](https://github.com/hoaj/cph-activities/actions/runs/46148225102) | dispatch | 0e541fde (main) | no | ran; `failure` only because the release was still building |
| 13:11:34 | [46148378477](https://github.com/hoaj/cph-activities/actions/runs/46148378477) | dispatch | 0e541fde (main) | no | success |
| 14:18:34 | [46153986580](https://github.com/hoaj/cph-activities/actions/runs/46153986580) | schedule | 0e541fde (main) | no | success |

All [observed]. Actor and triggering actor are the owner in every row.

What changed between the last held run and the first free one is **one commit, one file**: `194f7564` deletes the `SECRETS_JSON` line and adds three comment lines. Its parent is the held commit `2e1896a9`. [observed] Actor, event, permissions, actions and steps are the same. The ref differs (branch, then `main`), but the later runs on `main` also start. [observed]

So the scheduled run succeeded because #64 removed the line about an hour earlier, not because it was scheduled. The event is ruled out as the cause here: dispatched runs were held and free, on both sides of the change. No scheduled run of the old file exists in this repo. [observed]

The new file still has the text `toJSON(secrets)` in a comment and is not held, so plain text in a comment is not enough. [observed]

### The approval

- Attempt 2 of run 46095365904 started by the owner at 11:42. The API cannot tell an approval from a rerun, but a held run with zero jobs that later ran is consistent with the web approval #184 reports. [inference]
- The next run with the line, at 12:49, was of a **different file version** (`e3ea9532`, approved version `40756e27`). No run of the approved version came after the approval. So cph-activities cannot tell "per run" from "per file version". [observed + inference]
- In another public repo, [alejo452/Danzi](https://github.com/alejo452/Danzi), the first run of a file version with `toJSON(secrets)` was held, its second attempt ran, and the next three runs of that same blob (`d8380394`) started on their first attempt. The next version (`2caa1933`, still with the line) was held again. That fits approval per file version. It does not prove it. [observed: runs of 2026-11-07; inference for the rule]
- The 42 held runs of hoaj/plugins share one blob that nobody ever approved, so they fit either reading. [observed]

## Controls

- `ci.yml` and `release.yml` in cph-activities, and every CI, release and pages workflow in hoaj/plugins, were never held. [observed] The releases have `contents: write` and `GH_TOKEN: ${{ github.token }}`, some have `issues: write`, and none has `toJSON(secrets)`. So those three on their own do not trigger the hold. [observed]
- The same repo settings apply to both: `allowed_actions: all`, default workflow permissions `read`, fork approval `first_time_contributors`, no rulesets. Neither repo has any secret or variable now. Settings do not explain the difference. [observed]
- **A public repo outside this account**, [nodecode-ai/cells](https://github.com/nodecode-ai/cells) (one CI workflow, read in full, 666 runs): 19 of 19 pushes held between 10-30 and 10-31 were of a file containing `toJSON(secrets)`. Its [PR #32](https://github.com/nodecode-ai/cells/pull/32) removed it on 10-31, and the next runs started at once. Every later held run (17 up to 11-28) came from a fork pull request and had no such line, which is the ordinary first-time-contributor approval. [observed]
- The same repo shows the line is **not always enough**. Its file with the line (blob `dc79a54f`) ran from 2026-09-25 to 2026-10-08 22:00 UTC. From 22:04 UTC that day, the same blob, pushed by the same actor, gave zero-job failures (listed up to 10-14; the five sampled from 10-17 to 10-29 carry the expiry annotation). So the file did not change when the hold began. GitHub's side changed, or it weighs something besides the file. [observed; inference] (That PR's text dates the hold from 09-28; the runs say 10-08.)
- Other public repos report the hold with the same line and the fix by naming secrets: [i2mint/wads#101](https://github.com/i2mint/wads/issues/101), [open-bim-suite#246](https://github.com/OpenAEC-Foundation/open-bim-suite/pull/246) (which also says "not every run of those workflows is held"), [free-llm-benchmarking#15](https://github.com/ons96/free-llm-benchmarking/pull/15). These are their authors' reports; only the two repos above were checked. [observed as reports]

## Hypothesis: for and against

Supports:

- cph-activities: 3 of 3 runs with the line were held, 4 of 4 without it started, on a one-line difference. [observed]
- nodecode-ai/cells: 19 of 19 held pushes have the line; after it was removed, no run from inside the repo was held. [observed]
- It is in both held drift checks and in no never-held workflow here. [observed]

Limits:

- Each single removal is one change, and only the cph-activities one is in our control.
- GitHub may weigh more than one signal. The line may be needed but not enough (the runs before 10-08 above).
- hoaj/plugins' file also has `contents: write`, `actions: write`, a push to `status`, and `gh workflow run`. Nothing shows that they matter, and nothing shows that they do not. Neither of those last two is in cph-activities' held file, so they were not needed for a hold there. [observed + inference]

Confidence (inference): about 95 % that the line is the trigger in cph-activities; about 85 % that removing it alone frees hoaj/plugins.

## Differences between the two repos

| | hoaj/plugins | hoaj/cph-activities (after #64) |
|---|---|---|
| `toJSON(secrets)` in the check step | yes | no |
| Token permissions | contents, issues and actions: write | contents: read, issues: write |
| Writes a branch, dispatches another workflow | yes (`status`, `pages.yml`) | no |
| Secrets in the repo | none | none |
| CLI skills with a login | logbuy, yousee | none |
| Runs that started, ever | 0 of 42 | 5 of 7 (one by approval) |

Everything in the table is [observed].

## Changes likely to help

Ordered by evidence.

1. **Drop `SECRETS_JSON`.** `status/check.ts` already reads `SESSION_*` from its own environment and treats a missing `SECRETS_JSON` as `{}`, so no script change is needed. Add `SESSION_LOGBUY_LOGBUY: ${{ secrets.SESSION_LOGBUY_LOGBUY }}` and the same for yousee only when those secrets exist. Today there are none, so both logins are skipped with or without the line. [observed in code; likely per the evidence above]
2. **Then, only for the least privilege.** Replace `actions: write` plus `gh workflow run` with a `workflow_run` trigger in `pages.yml` (it runs from the default branch when the drift check completes [docs: [workflow_run](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_run)]). `contents: write` is needed only while the results are stored on a branch. No evidence that either is part of the trigger. [inference]
3. If hoaj/plugins becomes a catalog only (map #12), each plugin repo runs its own check with the Starter's file, and this workflow may not be needed at all. [inference]
4. **The Starter's `drift-check.yml`** has the same line as of #184 and should lose it; the two points in #184's comment about unwired secrets still apply.
5. **Monitoring.** A held run looks like `action_required`, then like an ordinary `failure` after 30 days. Any watch should treat a run with zero jobs as "not run". [observed]

## Cheapest experiment

In hoaj/plugins, on a branch, delete **only** the `SECRETS_JSON` line, push it, and the owner runs `gh workflow run drift-check.yml --ref <branch>`. The hold is decided before any job starts, so the answer is there within seconds:

- It starts: the line alone was the cause here. Cancel it at once if the side effects are unwanted: a started run creates `status`, labels and possibly issues, and dispatches `pages.yml`.
- It is held: something else in the file matters. Repeat with permissions reduced to `contents: read` and `issues: write` (and the `status` and `pages.yml` steps removed), one change per run.

Only the repository owner can do this (write access). It is not possible to read it from outside.

A second question, approval per run or per file version, is not worth a run: change 1 makes it moot. If it matters, approving one held run and then waiting for the next scheduled run of the same file would show it, at the price of running the held file once.

## Uncertain

- GitHub's rule is undisclosed. All of this is behaviour seen between 2026-09-25 and 2026-11-28 and may change.
- The banner was read on hoaj/plugins runs 10-30, 11-14 and 11-28 only. The 12 expired runs were all checked; their pages now carry the expiry annotation and not the original banner, so "malicious" is inferred for those from the unchanged file.
- Secret counts are as of 2026-11-29. Whether a secret existed earlier is not known.
