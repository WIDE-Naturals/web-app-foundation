# GitHub: the settings outside the files

The workflows in `.github/workflows/` are files, so every copy of the
repository has them. What turns them on, what guards `main` and what
they deploy with are settings on GitHub's own pages, and no copy takes
them. This page gives each setting, why it is so, and the command that
reads it back, so that a person, or an AI tool that reads the
repository, can set a copy up the same way.

Read on 29 December 2026 from the original repository, by the commands
in section 5. Names only: a secret's value is never printed, and never
written here.

Settings live in three places, and only the first is this page's:

| Kind | Where it lives | Comes with a copy? |
| --- | --- | --- |
| GitHub's own: Actions' secrets and variables, the environment, the rulesets, the security settings | GitHub's pages | No: this page |
| The application's own: the database's address, the mail key, the file store and the rest | `.env.example` names every one; on a developer's machine they go in `.env`, online on the host ([`render.md`, "Building the services from nothing"](render.md#building-the-services-from-nothing)) | The names, yes; the values, never |
| What a workflow sets for itself while it runs | Each file in `.github/workflows/` | Yes |

GitHub's own settings come in three groups. The first is enough for
green checks on a pull request; the second guards `main`; the third
is needed only by a copy that deploys and backs up.

## 1. So that the checks run

Nothing in this group needs a secret.

- **Actions turned on.** A fork has them off until someone opens its
  Actions tab and enables them, and its scheduled workflows stay off
  until each is enabled
  ([the release's runbook](release.md#a-copy-made-from-a-release)).
  All actions are allowed; a workflow's own token is read-only by
  default, and a workflow may not approve a pull request.
- **On a developer's machine,** `scripts/verify.sh` runs what CI runs,
  and `git config core.hooksPath scripts/hooks`, once per clone, sets
  the pre-commit and pre-push hooks
  ([engineering.md, Commits](../engineering.md#commits)).

| Workflow | Runs | Needs |
| --- | --- | --- |
| CI | On each pull request, on each push to `main` that changes more than documents, nightly in every browser, and by hand | Nothing |
| Docs | On each pull request and each push to `main` | Nothing |
| Authors | On each pull request | Nothing |
| CodeQL | On each pull request and push, and weekly: GitHub's own default setup, not a file | Code scanning turned on (section 2) |
| Dependabot Updates | Weekly, by `.github/dependabot.yml` | Dependabot turned on (section 2) |
| Flake hunt | Sundays, and by hand | Nothing |
| Performance | Weekly, at a release candidate's tag, and by hand | Nothing |
| Deploy | After CI passes on `main`, and by hand | Section 3 |
| Backup, Restore drill | Daily and monthly, and by hand | Section 3 |
| Claude Code Review, Claude Code | On pull requests and comments | Section 4 |

A pull request that changes documents alone skips the suites: its
"CI — all jobs" passes in about a minute, and Docs is its gate.

## 2. So that `main` is guarded

Two rulesets, both active. As the read command printed them:

| Ruleset | Applies to | Rules | Who may bypass |
| --- | --- | --- | --- |
| `main` | The default branch | No deletion; no force push; changes by pull request alone, with no approval required and all three merge methods allowed; two required checks, "CI — all jobs" and "Commits — no placeholder identity", the branch not required to be up to date; code scanning by CodeQL, refusing an alert that is an error and a security alert that is high or higher | A repository admin, for a pull request only |
| `Release tags` | Tags named `v*` | No deletion, no update, no force push | Nobody |

The commands that make `Release tags` are in
[the release's runbook](release.md#a-copy-made-from-a-release). `main`
is made on GitHub's Rules page, rule by rule from the table, or by
sending GitHub what section 5's first command prints for it; that
second way has not been tried here.

The repository's other settings:

- **Merging:** merge commits, squash and rebase are all allowed, and a
  merged branch is deleted.
- **Code scanning:** CodeQL's default setup, for the workflows and for
  JavaScript and TypeScript, the default queries, weekly.
- **Dependabot:** alerts on and security updates on; version updates
  by `.github/dependabot.yml`
  ([conventions.md, Dependencies](../conventions.md#dependencies)).
- **Secret scanning,** with push protection, so a push that holds a
  known kind of secret is refused.
- **Private vulnerability reporting** on, which
  [`SECURITY.md`](../../SECURITY.md) points to.

## 3. So that it deploys and backs up

A copy that only reads and tests the code needs none of this.

- **The `production` environment,** allowed from `main` alone, holding
  two secrets, `RENDER_API_DEPLOY_HOOK` and
  `RENDER_CLIENT_DEPLOY_HOOK`; and one repository variable,
  `API_HEALTH_URL`. Each step, in order:
  [`render.md`, "Setting it up, by hand, in this order"](render.md#setting-it-up-by-hand-in-this-order).
- **The backups:** one repository variable, `BACKUP_DESTINATION`, and
  thirteen repository secrets, each explained in
  [`restore.md`, "GitHub secrets"](restore.md#github-secrets):
  `BACKUP_DATABASE_URL`, `BACKUP_AGE_RECIPIENT`, `BACKUP_AGE_IDENTITY`,
  `BACKUP_BUCKET`, `BACKUP_S3_REGION`, `BACKUP_S3_ENDPOINT`,
  `BACKUP_S3_ACCESS_KEY_ID`, `BACKUP_S3_SECRET_ACCESS_KEY`,
  `BACKUP_S3_READ_ACCESS_KEY_ID`, `BACKUP_S3_READ_SECRET_ACCESS_KEY`,
  `BACKUP_FILES_S3_ACCESS_KEY_ID`, `BACKUP_FILES_S3_SECRET_ACCESS_KEY`
  and `BACKUP_HEALTHCHECK_URL`.
- **Schedules:** GitHub pauses scheduled workflows after 60 days
  without activity, and a failed scheduled run emails whoever last
  changed its workflow
  ([`restore.md`, "What runs by itself"](restore.md#what-runs-by-itself)).

Every value is new in a copy: a hook, a key or a database's address
is never carried from one account to another.

## 4. Optional

- **Claude Code Review and Claude Code** need the secret
  `CLAUDE_CODE_OAUTH_TOKEN` and Anthropic's GitHub app. Nothing in the
  application depends on them
  ([`services.md`](services.md#in-production)). Without the token,
  disable the two workflows: `gh workflow disable "Claude Code Review"`
  and `gh workflow disable "Claude Code"`.
- **A second secret scanner** on pull requests, GitGuardian's GitHub
  app, is installed on the original. GitHub's own secret scanning
  covers a copy without it.

## 5. Reading it back

Each of these reads and changes nothing. From the repository's folder:

```bash
gh api 'repos/{owner}/{repo}/rulesets' --jq '.[].id' | while read -r id; do gh api "repos/{owner}/{repo}/rulesets/$id" --jq '{name, target, enforcement, conditions, rules, bypass_actors}'; done
gh api 'repos/{owner}/{repo}' --jq '{visibility, default_branch, allow_merge_commit, allow_squash_merge, allow_rebase_merge, delete_branch_on_merge, security_and_analysis}'
gh api 'repos/{owner}/{repo}/environments/production/deployment-branch-policies' --jq '.branch_policies[].name'
gh secret list --json name --jq '.[].name'
gh secret list --env production --json name --jq '.[].name'
gh variable list --json name --jq '.[].name'
gh api 'repos/{owner}/{repo}/actions/permissions'
gh api 'repos/{owner}/{repo}/actions/permissions/workflow'
gh api 'repos/{owner}/{repo}/code-scanning/default-setup'
gh api 'repos/{owner}/{repo}/private-vulnerability-reporting'
gh workflow list --all
```

## 6. Proving it

A setup is done when it is shown working:

1. Open a pull request that changes one line of a document. "CI — all
   jobs", "Commits — no placeholder identity", Docs and CodeQL appear
   and pass, and the pull request cannot merge before the two required
   ones do.
2. Open one that changes a line of code. The suites run, about half an
   hour.
3. In a copy that deploys: after that merge, Deploy runs once CI has
   passed on `main`, and the site names the new commit
   ([`render.md`, "Deploys"](render.md#deploys-adr-081)).

## Deferred

- **The settings kept as code,** a file that declares them and a job
  that compares GitHub with it. Brought in when a second maintainer
  joins, or when a setting is found changed and nobody knows since
  when. Until then this page and section 5 are the record.
