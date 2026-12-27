# Cutting a release

One list, in order. Each step's rule keeps its own home, linked beside
it; this page holds only what has no other home: the go/no-go, how a
candidate's Performance run is read, and the tags. It was written while
v0.8.0 was cut, in December 2026, and
[how that went](#v080-as-it-went) is at its end.

Whoever maintains the repository does every step. Nothing here needs
the live database's password.

## Which number

| What changed since the last release | The tag | A candidate first |
| --- | --- | --- |
| Fixes only | patch, as v0.8.1, one tag for the batch | no |
| A feature, or a refactor | minor, as v0.9.0 | yes, as v0.9.0-rc.1 |
| A first customer's real data is on it | v1.0.0 | yes |
| A blocker found on a candidate | the next candidate, as rc.2 | its run again |

Where each version lives and how it is read on the live site:
[conventions.md, Versions](../conventions.md#versions).

## Before the candidate

1. **Nothing is merging.** No pull request is open, and `main`'s CI and
   its Deploy are green on one commit: that commit is the candidate.
2. **A full Performance run by hand on `main`, the day before,** from
   Actions, Performance, Run workflow, in its `full` mode. The tag
   starts the same run, so a fault in the measuring script shows a day
   early and not on the candidate
   ([what a run measures](../../server/perf/README.md#what-a-run-measures)).
3. **No Dependabot alert is open,** and `npm audit` finds nothing in
   `server/`, `client/` and `scripts/fix-issue/`. A finding moves its
   own package alone.
4. **A restore drill has passed within the last 30 days,** by its
   monthly schedule or by hand, from Actions, Restore drill, Run
   workflow. Its summary names the backup it restored, the migrations
   in it and the seconds the restore took, which is the real recovery
   time ([restore.md, What runs by itself](restore.md#what-runs-by-itself)).
5. **A fix made for this release is live and checked** by its issue's
   own steps at least two hours before the tag. One that cannot be
   waits for the next release.
6. **The go/no-go,** below.

## The go/no-go

Every open `fix-now` issue, and every budget a Performance run found
over, gets one of three marks. The maintainer decides; nothing is
tagged until each has one.

| Mark | Meaning |
| --- | --- |
| Blocks the candidate | No tag until it is fixed and live |
| Blocks the release only | The candidate goes; the release waits for it |
| Known issue | Named in the release notes, with what to do meanwhile and the release it is planned for |

**The bar for a blocker:** data lost or wrong in ordinary use, a hole
open to someone outside the organization, or something the last release
did right. Anything else is a known issue.

The decision is written down with its evidence: the commit, the day,
and the numbers of the CI run and the Deploy that were green on it.
No label is added for it
([Issues and labels](../engineering.md#issues-and-labels)).

## The candidate's tag

```bash
git fetch origin --tags
git tag -a v0.9.0-rc.1 <commit> -m "v0.9.0-rc.1: the release candidate for v0.9.0"
git push origin v0.9.0-rc.1
```

- It names the commit that is green and live, never a later one.
- It starts the full Performance run and nothing else: no CI, no
  deploy (`.github/workflows/perf.yml`).
- **A pushed tag is never moved or deleted.** A wrong one gets the next
  number. On GitHub a ruleset for tags named `v*` holds this, with
  "Restrict deletions" and "Restrict updates" and no bypass; it is read
  back after any change to it:

  ```bash
  gh api repos/{owner}/{repo}/rulesets --jq '.[] | "\(.name): \(.target) \(.enforcement)"'
  ```

- Tags are annotated and not signed. Signing commits and tags is still
  to set up.

## Reading the candidate's run

The figures come from the rounds' reports, judged again on a computer,
never from a job's log
([Reading a timed run on CI](../../server/perf/README.md#reading-a-timed-run-on-ci)).
The release goes when all of these hold:

1. **Every round ended whole:** none cancelled at its time limit.
2. **No request failed,** in any round, and the concurrency check and
   the plan check passed.
3. **Every read over its budget is already known:** it is named in an
   open issue, or it is over by a tenth of its budget or less, which is
   the shared runners' spread. A read inside that tenth at two releases
   running is looked at all the same.
4. **No known read is more than 30% above** its figure in the last
   judged run.
5. **The three control reads** (open orders, Movements, Partners'
   search) are within 30% of theirs. If they are not, the runners were
   slow that night, and the maintainer chooses: run again, or accept.

A read left over its budget at a release is a waiver, not a pass. It
has an end: by a named day it is fixed, or it carries a dated known
miss with a ceiling
([Known misses](../../server/perf/README.md#known-misses)).

**When the run's own script fails,** and not the application: the
failed round is run again once, and the fault is filed as a "Flaky:"
issue the same day
([conventions.md, Tests](../conventions.md#tests)). If it fails the same
way again, the budgets are judged by a run in `budgets` mode on the
same tag, and the stress pass is left out of that release's check by
name, with the issue as its reason. The stress pass never decides a
run by its figures.

## Before the release's tag

1. `/production-readiness` on the whole application
   ([conventions.md, Production readiness](../conventions.md#production-readiness)).
2. `npm run perf:plans` at large, on a volume database kept for it
   ([The plan check](../../server/perf/README.md#the-plan-check)).
3. The walkthrough by hand, from
   [manual-checks.md](../manual-checks.md): its
   [Regressions](../manual-checks.md#regressions) list, the
   [recall drill](../manual-checks.md#9-recall-drill-timed), timed, and
   the [real week](../manual-checks.md#11-real-week-by-hand-end-of-milestone).
4. **The candidate has sat in use:** the error tracker shows no new
   report since its commit went live, and the uptime monitor no time
   down outside a deploy
   ([services.md, In production](services.md#in-production)).
5. **What the migrations took away since the last release** is read,
   for [the way back](#the-way-back) and the notes' Upgrade lines:

   ```bash
   git diff v0.8.0 v0.9.0-rc.1 -- server/src/database/migrations | grep -i -E '^\+.*(DROP (COLUMN|TABLE)|RENAME (COLUMN|TO))'
   ```

6. **The release's pull request,** as
   [engineering.md's "At each release"](../engineering.md#process) has
   it: both packages' versions, the README's status and its lists, and
   the notes' file in `docs/releases/`. Its versions change
   `server/package.json` and `client/package.json`, so
   `scripts/verify.sh` runs in full before its push.
7. **After its merge,** `main`'s CI and its Deploy are green, and the
   live site's health route gives the new version. Then the difference
   from the candidate is read, and it holds Markdown, the notes, the
   two packages' versions and their lock files, and nothing else:

   ```bash
   git diff --stat v0.9.0-rc.1 origin/main
   ```

## The release's tag

```bash
git tag -a v0.9.0 <the merge's commit> -m "v0.9.0: <its notes' first line>"
git push origin v0.9.0
gh release create v0.9.0 --verify-tag --title v0.9.0 --notes-file <the notes' file>
```

The notes are release notes only: what changed for the people who use
it, the known issues in three groups (using it, administering it,
developing it), the Upgrade lines (the migrations, what they took away
and the settings that are new), and one line on what 1.0 still needs
([Before real customers' data](render.md#before-real-customers-data)).

## The way back

A release that misbehaves is taken back on the host to **a recent
deploy**, code only ([render.md, A rollback](render.md#a-rollback)).
That is safe because a migration leaves working everything the deploy
before it reads
([conventions.md](../conventions.md#migrations-against-the-running-release-adr-081)).

**It is never taken back a whole release.** Over many deploys what was
kept for the older code is taken away, so the last release's code may
not run on today's database: v0.7.0 reads a column that a migration
dropped on the way to v0.8.0. What went is read before the tag
([Before the release's tag](#before-the-releases-tag), step 5) and
said in the notes. Going back a whole release would mean restoring a
backup taken before it ([restore.md](restore.md)), which loses
everything entered since, so a bad release is mended forward.

The tag stays; the fix is the next patch.

## A patch release

It keeps: CI and Deploy green on its commit, each fix checked on the
live site by its issue's own steps, the versions, the notes, and the
tag. It has no candidate. It adds a Performance run in `budgets` mode
by hand when a fix changes a read or a write the budgets time.

## A copy made from a release

A fork made at a tag takes the code and its history. It does not take
the repository's settings: its secrets, its ruleset for tags and its
private vulnerability reporting are set again on the fork, and GitHub
leaves a fork's scheduled workflows off until someone turns them on.
How a fault is reported privately is in `SECURITY.md`.

The two settings, each made and then read back, from the copy's own
folder:

```bash
gh api -X PUT repos/{owner}/{repo}/private-vulnerability-reporting
gh api repos/{owner}/{repo}/private-vulnerability-reporting --jq .enabled
gh api -X POST repos/{owner}/{repo}/rulesets -f name='Release tags' -f target=tag -f enforcement=active -f 'conditions[ref_name][include][]=refs/tags/v*' -f 'conditions[ref_name][exclude][]' -f 'rules[][type]=deletion' -f 'rules[][type]=update' -f 'rules[][type]=non_fast_forward'
gh api repos/{owner}/{repo}/rulesets --jq '.[] | "\(.name): \(.target) \(.enforcement)"'
```

Nor does a copy take anything of the host: the header rules, the
environment's values and the health check belong to the host's own
account, and a copy run elsewhere sets them from
[render.md](render.md).

## v0.8.0, as it went

Times are Vancouver's.

- **23 December 2026, the go/no-go,** on `main` at 1de612ef, CI
  51424354313 and Deploy 51428849598 green on it, no alert and no audit
  finding. Of 28 open `fix-now` issues none blocked the candidate. One
  blocked the release, until the candidate's run showed no round cut
  off (#949). The other 27 were marked known issues, with the 18 reads
  that a run of 22 December had found over their budgets on GitHub's
  runners (#953).
- **4:00 pm, the candidate's tag,** `v0.8.0-rc.1`. A first try to sign
  it stopped, the computer having no signing key; nothing had been
  tagged, and the tag was made annotated.
- **Its full run, 51459017185.** Round 1 stopped at 6:11 pm in the
  stress pass's set-up, a fault of the measuring script (#967). Rounds
  2 and 3 passed, in 1 hour 40 and 1 hour 24. Round 1 was run again
  once and stopped the same way at 11:48 pm, so the median judged
  nothing. No round was cut off by its time limit.
- **24 December, a run in `budgets` mode on the same tag,**
  51614160898, measured from 9:08 am to about noon. The stress pass
  was left out of this release's check by name, with #967 as its
  reason, and #967 became the first fix of v0.8.1.
- **Judged the same day:** every round whole, no request failed,
  concurrency and the plan check passed. Fifteen reads were over their
  budget, each one of #953's 18 and each lower than on 22 December;
  the controls read 38, 94 and 40 ms against 42, 94 and 47. Every
  condition above was met, and none needed the tenth of a budget. The
  reads go out as known issues, their waiver ending on 9 January 2027.
- **The same day, `/production-readiness` on the whole application:**
  no blocker. It found this page wrong: The way back said a release
  could be taken back a whole release, and v0.7.0 reads a column that
  migration 0073 dropped. It found too that December's scheduled
  restore drill had not run, so one was started by hand.
- **Also that day:** private vulnerability reporting turned on, and
  the ruleset for tags named `v*` made, each read back by its command.
- **What this page gained from it:** the full run by hand the day
  before, the restore drill before a candidate, the tenth of a budget,
  the rule for a run whose own script fails, the list of what
  migrations took away, and a way back that stops at a recent deploy.

The rest of this section is written when the release's tag is on.
