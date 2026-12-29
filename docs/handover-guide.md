# The handover guide

Written on 29 December 2026, for the release v0.8.0: commit 5a38ba10,
tagged on 27 December 2026. The maintainer who built the application
leaves the company it was built for on 31 December 2026. This page says
what is handed over, what happens next by itself, and where whoever
picks the work up starts. Each line points to the page that holds the
detail and copies nothing from it. No person, password or key is named
here: what is the company's own is kept privately.

## Part 1: for the company, in plain words

### What Panivo is

Panivo is an inventory application for a company that buys, makes,
stores and sells goods by lot: buying and receiving, making under a
licence, selling and shipping, invoices, returns, goods lent and on
consignment, and counting a shelf. [The README](../README.md) says it
in a paragraph, and [the release notes](releases/v0.8.0.txt) list what
this release holds.

- **The site:** <https://web-app-foundation-client.onrender.com>.
- **The code** is public, under [the Apache 2.0 licence](../LICENSE),
  and the company has a copy of its own on GitHub.
- **It is a trial.** The application has not been used for real work.
  It runs on free hosting, with a demo organization, Panivo Demo, that
  holds made-up data.

### The dates

| Date | What happens |
| --- | --- |
| 31 December 2026 | The maintainer's last day. Sign-up closes. |
| 28 January 2027 | The free database stops answering, as its page at the host says, and the site with it. |
| About 11 February 2027 | The host deletes the stopped database, 14 days after it stops. The maintainer then closes the outside services the trial ran on. |

The database was moved to its last free month on 29 December 2026, by a
backup and a restore that kept every account and record
([the log of restores](runbooks/restore.md#the-log-of-restores-by-hand)).

### The choice before 28 January 2027

- **Let it stop.** Nothing needs doing, and nobody needs to write to
  anybody. The site stops on 28 January by itself.
- **Take it over.** The company builds Panivo in accounts of its own,
  on the platform it chooses, by the written steps in Part 2. This
  needs a developer. The trial's own accounts are the maintainer's and
  are not handed over: a company that runs the application owns what
  it runs on. A site built again has a new address, and sends its
  email from a domain of the company's own.

Either way, anything a person entered during the trial and wants to
keep is downloaded before 28 January 2027: an organization's Owner
downloads everything it holds, at the end of Organization settings
([the Help guide](../client/src/help/guides/en/organization.md)).

### What works, and what it does not do

- **What works** is the release notes' list, each part with its Help
  guide inside the application, in English, French and Chinese.
- **Not there:** barcode scanning ([#441]), an import from Excel
  ([#552]) and a Reports page
  ([Open decisions, "Reports"](adr/open-decisions.md#reports)). Most
  lists download as CSV, which Excel opens. Nor can one person belong
  to two organizations
  ([ADR-077, Deferred](adr/0077-invitations.md#deferred--each-with-what-brings-it-in)),
  or an AI assistant read the data without the screens ([#978]).
- **French and Chinese are marked beta** in the language picker: no
  fluent reader has read them.
- **On a phone** most pages work, counting a shelf among them. A new
  order needs a tablet or a computer ([#608]), and so do the lists that
  stay tables ([#970]).
- **The known issues** are in the release notes, each with what to do
  meanwhile.

### Who gets in after December

- **Nobody starts a new organization.** Sign-up is closed on 31
  December, and a new organization then needs a command run against
  the live database
  ([`render.md`, "Inviting an organization"](runbooks/render.md#inviting-an-organization)),
  whose password is not handed out. The closed sign-up page still
  speaks of a link to ask for: after December nobody sends one.
- **An organization that exists invites its own people,** from Members,
  in the browser, each with the lowest role that fits the work.
- **The demo stays.** Its shared logins were given to the staff by
  email. They do every everyday task and cannot change members, roles
  or the organization's settings
  ([the demo's runbook, section 5](runbooks/demo.md#5-the-demos-accounts)).

### What is kept privately

Who holds each outside account, the backups' key and the demo Owner's
sign-in are not in this repository. The company needs nothing more
from the maintainer: its copy of the code is owned by an account of
the company's own, the trial's data is made-up, and no backup of it is
handed over. What was handed over is on the handover's own paper,
which the company holds.

## Part 2: for whoever maintains it

### Where to start

1. [Start here](README.md): the system on one page, and which document
   answers which question.
2. [The handoff](handoff.md): where the work stands and what is next.
3. [The working agreements](engineering.md): how a change is planned,
   built, verified and reviewed.
4. [The README's Setup](../README.md#setup): the application running on
   a developer's machine.

Another tool or model starts from the same pages, with
[`CLAUDE.md`](../CLAUDE.md), the rules in brief. On the day a second
tool joins, those rules move to the cross-tool name, as
[ADR-086](adr/0086-docs-as-code.md#considered-and-not-done) has it.

### Setting it up again

Everything needed to run the application again is written down, for a
person or for an AI tool that reads the repository. In this order:

1. **On a developer's machine:**
   [the README's Setup](../README.md#setup), with `npm run seed:demo`
   for a worked example to click through.
2. **Online, the accounts:** one of each service in
   [`services.md`](runbooks/services.md), which names every setting
   and what moving off each service takes. Each has a free plan; only
   a domain to send email from costs money.
3. **Online, the application:** the database, the API and the site,
   by
   [`render.md`, "Building the services from nothing"](runbooks/render.md#building-the-services-from-nothing),
   each setting the one in use today.
4. **GitHub and CI:** [`github.md`](runbooks/github.md): Actions
   turned on, the rules that guard `main`, the security settings, and
   the secrets and variables for deploys and backups, by name, each
   with the command that reads it back. The deploy's own steps are
   [`render.md`, "Setting it up, by hand, in this order"](runbooks/render.md#setting-it-up-by-hand-in-this-order).
5. **Backups:**
   [`restore.md`, section 1](runbooks/restore.md#1-one-time-setup).
6. **A first organization:**
   [`render.md`, "Inviting an organization"](runbooks/render.md#inviting-an-organization),
   then a demo organization filled as
   [`demo.md`](runbooks/demo.md) says.
7. **The check:** the site's `/api/health/ready` says the database is
   up and the migrations are counted
   ([`render.md`, "Replacing the database"](runbooks/render.md#replacing-the-database),
   steps 4 and 6); then a person signs in.

Another host than Render needs the same three things, a PostgreSQL 18
database, a Node service and a place for static files; `services.md`
says what each move takes.

### The services and the runbooks

| Runbook | For |
| --- | --- |
| [`services.md`](runbooks/services.md) | Every outside service: what it does, its settings by name, moving off it |
| [`render.md`](runbooks/render.md) | The host: building from nothing, deploys, replacing the database, what the free tier costs, what a first customer needs |
| [`restore.md`](runbooks/restore.md) | Backups and restores: the key, a restore by hand, the monthly drill, the bucket's rules |
| [`release.md`](runbooks/release.md) | Cutting a release: the go/no-go, the tags, a patch release, the way back |
| [`github.md`](runbooks/github.md) | GitHub's settings outside the files: CI, the rules on `main`, the secrets by name |
| [`demo.md`](runbooks/demo.md) | Filling a demo organization, and its accounts |
| [`SECURITY.md`](../SECURITY.md) | How a fault is reported privately |

- **Every secret is new at a change of hands:** the database's
  password, the file store's tokens, the backups' key pair, the mail
  key and the deploy hooks
  ([`render.md`, "Before real customers' data"](runbooks/render.md#before-real-customers-data);
  [`restore.md`, section 6](runbooks/restore.md#6-if-a-secret-leaks)).
- **The data:** a site built again starts empty, and a demo
  organization is filled as [the demo's runbook](runbooks/demo.md)
  says. The trial's rows are made-up, and no backup of them is handed
  over.
- **The free tier:** the database is replaced every 30 days, about 45
  minutes
  ([`render.md`, "Replacing the database"](runbooks/render.md#replacing-the-database)),
  until it is paid for.
- **The sending domain** is the maintainer's own; a company that runs
  the application uses one of its own
  ([`services.md`, "Email's DNS"](runbooks/services.md#emails-dns-25-october-2026)).

### A copy of the repository

- **The original stays where it is.** The trial is deployed from it,
  and its backups run from it.
- **The company's copy** was made at v0.8.0, in an organization of its
  own on GitHub, and is owned by an account of the company's own; the
  maintainer's account leaves it on 31 December 2026. It was last
  brought up to the original on 29 December 2026 and does not follow
  it by itself: its owner presses Sync fork. It holds the code and its
  history. The issues and pull requests stay in the original, which
  is public.
- **A copy takes the code and its history, and nothing else:** no
  secret, no ruleset, no private vulnerability reporting, and its
  scheduled workflows stay off until someone turns them on
  ([the release's runbook](runbooks/release.md#a-copy-made-from-a-release)).
  So a copy backs nothing up until it has its own `BACKUP_*` secrets.
- **A copy made without its tags** is mended by pushing the release's
  one tag to it.
- **GitHub pauses schedules** after 60 days without a commit, and a
  failed scheduled run emails whoever last changed its workflow
  ([`restore.md`, "What runs by itself"](runbooks/restore.md#what-runs-by-itself)).

### Backups

- **What runs by itself:** a nightly encrypted backup, a freshness
  check and a monthly restore drill
  ([`restore.md`](runbooks/restore.md#what-runs-by-itself)).
- **What they do not prove** ([#869]): a lock on the bucket guards
  against a mistake and a stolen job key, not against the account's
  administrator; the drill proves the newest backup only; two backups
  have been 29 hours apart; and nothing watches whether the monthly
  drill ran, which December's did not until it was started by hand.
- **Measured, on a database of 17 MB:** a restore by hand took about a
  minute from the download to the last count on 15 December 2026; on 29
  December the move restored 87 tables in 40 seconds, and the site was
  away for about 17 minutes. A database this small proves little about
  a large one.
- **A restore's tools are the target server's own major,**
  `postgresql@18` on a Mac, never the newest
  ([`restore.md`, section 3](runbooks/restore.md#3-practise-a-restore-on-your-mac)).

### How far it scales

Nothing is scaled before a trigger fires, since nobody uses the
application for real work yet. Each figure has its date, its machine
and its data size.

- **Measured** (ADR-051, read on 9 December 2026): the large volume,
  five organizations and about 2 million stock movements together; the
  timed reads inside 300 ms for 95 of 100 requests at 10 connections,
  on the maintainer's Mac; and a stress pass at 100 connections.
- **Measured at the release** (24 December 2026, GitHub's runners, the
  small volume): three rounds whole and no request failed; 15 reads
  over their budget there, each inside it on the Mac ([#953]).
- **Not measured:** thousands of people at once; anything on the host
  itself; tens of millions of rows.
- **Watched in production:** whether it answers, by the uptime
  monitor, and its errors, by the error tracker (ADR-084); not its
  speed.

| When | Then | Written in |
| --- | --- | --- |
| The first real customer's data | The database and the web service on paid instances | [`render.md`, "Before real customers' data"](runbooks/render.md#before-real-customers-data) |
| The first day real people use it | `pg_stat_statements`, which records the slow queries | [ADR-051, "Production, beyond these measurements"](adr/0051-performance.md#production-beyond-these-measurements) |
| Someone reports it slow while documents print | A PDF drawn in a worker thread | [ADR-051's Watch](adr/0051-performance.md#watch-each-with-its-trigger) |
| Requests wait for a database connection, or a second server runs | The pool's size as a setting, 10 today in `server/src/database/database.module.ts`, then PgBouncer | ADR-051, "Production, beyond these measurements" |
| A second server | Redis for the rate limits' counters; a queue once sending mail is slow | ADR-011, ADR-005 |
| An organization past 3,000 partners | The Partners list paged | ADR-051's Watch |
| Tables of millions of rows under traffic | Indexes built with `CREATE INDEX CONCURRENTLY` | ADR-051's Watch |
| The audit log's volume | The audit log split by month | [Open decisions, "The audit log records that something changed, never what"](adr/open-decisions.md#the-audit-log-records-that-something-changed-never-what) |

- **Written nowhere yet:** a split by month for stock movements.
- **Considered and not done:** the pool's size as a setting now, its
  trigger not having fired; and a load test of 1,000 people at once,
  about a day's work.

### Upkeep, in order

1. **Security first:** Dependabot's alerts page and `npm audit` in the
   three folders; a security fix is taken at once
   ([conventions.md, Dependencies](conventions.md#dependencies)).
2. **Dependabot's four pull requests of the freeze** ([#973] to
   [#976]), none a security fix: one at a time, each deploy read before
   the next, [#976] last, since it moves the framework, the file
   store's client, the mailer and the error tracker together. [#974]
   holds a new Playwright, read on Linux Firefox first.
3. **The lock files' indirect packages,** refreshed after a merge, at
   most weekly; last done on 14 December 2026, so due first.
4. **Held:** TypeScript 7 ([#336]) and jsdom 31 ([#522]).
5. **The monthly restore drill:** read that it ran.
6. **PostgreSQL's major** is named in nine places, 18 today; moving it
   is a pull request of its own that changes all nine.
7. **No seed is run in a terminal that names a live database** until
   [#966] is fixed: the seeds' guard reads the machine, not the
   database.
8. **A dev database ahead of its migrations** is left as it is, since
   it holds a person's own rows; `npm run migrate:all` says so and goes
   on ([engineering.md, "Adding a migration"](engineering.md#adding-a-migration)).

### Known limits

- The Partners list and the pickers read every partner of an
  organization at once, inside their budget to about 4,500 ([#848]).
- The side menu holds 22 links at one level, and has room for no more
  ([#921]).
- On a phone, a list that stays a table shows its first column and
  little else ([#970]).
- A recall list can count a return under a lot's newer code ([#971]).
- The full Performance run stops in its own set-up ([#967]), a fault of
  the measuring script, so no full run passes until that is fixed. The
  waiver for [#953]'s reads ends on 9 January 2027.
- Before v0.8.0 the regression checks were walked by a browsing agent
  on the maintainer's computer, and no person sampled its passes.
  [The release's runbook](runbooks/release.md#v080-as-it-went) tells
  the release as far as 24 December; its last days are still to write
  ([the handoff, "Still to do, by hand"](handoff.md#still-to-do-by-hand)).

### Left out in December, and why

- **The rename of products to items in the code** ([#553]) needs two
  deploys, and its second could not land before the freeze of 24
  December.
- **The restore drill's gaps** ([#869]), **earlier passwords refused**
  ([#906]), **a simpler menu** ([#921]) and **the later lint rules**
  ([#724]) wait, in that order
  ([the handoff, "After the handover"](handoff.md#after-the-handover)).

### What comes next

1. **v0.8.1, the fixes,** one at a time, each live and checked before
   the next: [#967], [#970], [#952], [#966], [#957], [#917]'s second
   part, [#947], [#963], [#938], [#933] and [#946]. One tag for the
   batch, with no candidate
   ([a patch release](runbooks/release.md#a-patch-release)). After
   them, [#142]'s first step.
2. **Then the handoff's list,**
   ["After the handover"](handoff.md#after-the-handover), whose issues
   are also one milestone of that name on GitHub. It is where to
   start, not a promise: whoever picks the work up orders it again by
   what the first people who use the application ask for.

### Before real customers' data

Whatever the order above, these come first:

- the host's list
  ([`render.md`, "Before real customers' data"](runbooks/render.md#before-real-customers-data)):
  paid instances, new secrets throughout, terms and a privacy policy;
- [a security review](adr/open-decisions.md#a-security-review-before-real-customers);
- the audit log showing costs and prices to whoever may read it
  ([#181]), the upload fault's second part ([#917]) and a browser
  content policy ([#142]), whose first step is a header set at the
  host;
- a recall drill timed by a person, and the regression checks walked
  by one ([manual-checks.md](manual-checks.md)).

The number becomes 1.0.0 once a first customer's data is on it
([which number](runbooks/release.md#which-number)).

[#142]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/142
[#181]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/181
[#336]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/336
[#441]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/441
[#522]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/522
[#552]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/552
[#553]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/553
[#608]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/608
[#724]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/724
[#848]: https://github.com/Zhenzhong-Zhou/web-app-foundation/pull/848
[#869]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/869
[#906]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/906
[#917]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/917
[#921]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/921
[#933]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/933
[#938]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/938
[#946]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/946
[#947]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/947
[#952]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/952
[#953]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/953
[#957]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/957
[#963]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/963
[#966]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/966
[#967]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/967
[#970]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/970
[#971]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/971
[#973]: https://github.com/Zhenzhong-Zhou/web-app-foundation/pull/973
[#974]: https://github.com/Zhenzhong-Zhou/web-app-foundation/pull/974
[#976]: https://github.com/Zhenzhong-Zhou/web-app-foundation/pull/976
[#978]: https://github.com/Zhenzhong-Zhou/web-app-foundation/issues/978
