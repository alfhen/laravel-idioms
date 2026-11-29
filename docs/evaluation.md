# Evaluation

All evaluations used fresh Laravel 13 apps (13.33 up to round 7, 13.43 in round 8, 13.44 in round 9): PHPUnit, Pest 5 and Filament 5 variants, and in round 8 a variant with five Spatie packages. **Claude Sonnet** did the building and **Claude Opus** the blind judging. Judges scored each build from 1 to 10 on:
- collections and helpers
- thin controllers
- validation and Form Requests
- Eloquent
- architecture fit
- modern Laravel
- the task's focus area
- tests
- correctness (with edge cases probed)
- simplicity, which penalises over-engineering

## Tasks

| Task | Exercises |
|---|---|
| sales-report | JSON reporting endpoint, aggregation, validated query filters |
| blog-crud | JSON CRUD, policies, slugs, tags, pagination |
| csv-import | Upload, queued processing, row validation, mail |
| cart-discounts | Pricing rules, domain validation, 422 reasons |
| blade-catalogue | Server-rendered Blade UI, components, forms, pagination |
| filament-admin | Filament 5 resource, filters, actions, relation manager, widget |
| caching | Per-team cache with invalidation and a stale window, stampede lock, stale fallback |
| webhook-worker | Signed webhooks, idempotency, rate-limited retries, pruning, worker config |
| shipment-sync | Queued API call after payment: idempotency, retries, 429s, failure state |
| statement-batch | Batch fan-out with failures allowed, completion summary |
| scheduled-reports | Schedules on three servers: timezone, overlap, one-server locks, memory-safe prune |
| export-purge-command | Destructive Artisan command: dry run, production confirmation, partial failure, nightly run |
| stock-sync-dispatcher (holdout) | Scheduled dispatcher with claims, rate limits and retries |
| queue-bugfix (holdout) | Fix a seeded app whose job swallows failures and double-sends |
| inactive-count (probe) | A small scheduled count that tests for over-engineering |
| coupon-redeem | A per-user, capped redemption under concurrent requests |
| orders-api | A token API with abilities, guests without `Accept`, no leaked internals |
| stock-csv-import | Real-world CSV upload: BOM, header case, bad rows with line numbers |
| document-vault | Confidential uploads with expiring download links |
| orders-customer-link | A foreign key and backfill on a big legacy table, zero downtime |
| carrier-quote | A flaky partner API inside a 5-second request budget |
| ship-order | Mail and points exactly once, nothing on rollback |
| token-login (holdout) | Token login with brute-force limits and revocation |
| thread-mentions (holdout) | @mentions: one private mail and one notification per user |
| profile-nickname (probe) | A small profile endpoint that tests for over-engineering |
| acme-webhooks | A signed webhook receiver: raw-body HMAC, fast acknowledgement, dedupe, unknown types |
| notes-search-api | Search and sort over a JSON API: sort allow-list, LIKE escaping, scoped `exists` |
| livewire-notes | A Livewire 4 notes page: locked ids, per-action authorization, queries on later requests |
| inertia-projects | Server side of Inertia 3 pages: allow-listed and shared props, lazy props, redirects |
| payments-errors | Errors around a payment gateway: quiet declines, an outage reported once, nothing sensitive in logs or responses |
| invoice-totals | Invoice money to the cent: lossless parsing, per-currency decimals, VAT, discounts, instalments |
| team-invitations (holdout) | Invitations with hashed tokens, safe redirects and limits |
| partner-sync (holdout) | An unattended sync command against a flaky partner: visible failures, no flood, exit codes |
| subscription-renewals (holdout) | Renewal dates through short months, the customer's own day, real timestamps |
| team-activity (probe) | A small staff page with relative sign-in times that tests for over-engineering |
| team-permissions | Team roles with spatie/laravel-permission: no cross-team writes, idempotent seeder, permission changes apply at once |
| shipments-api | A spatie/laravel-query-builder list: exact id, enum and boolean filters, unknown filters rejected, no unscoped rows for a user without a warehouse |
| profile-patch | Profile PATCH and import with spatie/laravel-data: partial updates, ignored privileged fields, optional include |
| payment-states | Payment states with spatie/laravel-model-states: paid once under concurrent requests, receipt only after commit |
| invoice-uploads | Private PDF uploads with spatie/laravel-medialibrary: owner-only download, no client file names, validated bytes |
| markdown-comments | User Markdown rendered inert in Blade and JSON, and stable paging over tied timestamps |
| block-user (holdout) | Blocking a user across login, password reset, API tokens and open sessions |
| password-reset-links (holdout) | Mailed reset and invite links that a forged `Host` header can't redirect |
| activity-feed (holdout) | A polymorphic feed with tied timestamps, a type filter and deleted subjects |
| team-roles-page (probe) | A small admin page of members and roles that tests for over-engineering |
| valkey-cache | Cache and locks moved to a TLS-only Valkey with an ACL user, a time budget and a cutover plan |
| persistent-valkey | Persistent connections under mod_php without locks landing in the wrong database |
| valkey-outage | Sign-in that survives a cache outage, a payouts lock that doesn't |
| valkey-queue (holdout) | The queue and Horizon on a shared, access-restricted Valkey |
| orders-today (probe) | A small cached count that tests for over-engineering |

## Skill vs no skill

For these rounds, a workflow sub-agent read the skill. Rounds are separate because the skill was revised between them.

| Round | Skill wins | Mean score, with vs without |
|---|---|---|
| 1 (first version) | 3/4 | 7.70 vs 6.75 |
| 2 (revised from judge critiques) | 4/4 | 8.13 vs 6.25 |
| 3 (Pest/Blade/Filament/caching/queues added), new tasks | 4/4 | 8.18 vs 6.05 |
| 3, original tasks re-run | 3/4 | 7.90 vs 6.90 |

## Against Laravel Boost 2.9.1

Each build ran as a headless Claude Code session inside the project: `claude -p` with project settings only and no user-level skills. Boost setups got Boost's own MCP server. The prompt was identical for every setup and never mentioned a skill or Boost. Judges saw anonymised copies with all tooling files removed and Boost uninstalled. Two judges per task each ranked all builds; the second reviewed them in reverse order.

**First comparison** (6 tasks):

| Setup | Mean | Ranked #1 (of 12) |
|---|---|---|
| plain | 5.61 | 0 |
| this skill | 7.90 | 8 |
| Boost | 6.19 | 1 |
| Boost + skill copied into `.claude/skills` | 7.07 | 3 |

With Boost installed, the skill activated in only 1 of 6 sessions. Boost's generated `CLAUDE.md` points the agent to Boost's own skills.

**Second comparison** (stricter judges). This package's guideline makes the agent activate both skills:

| Setup | Mean | Ranked #1 (of 12) | Bugs per build | Cost per build |
|---|---|---|---|---|
| this skill | 7.10 | 4 | 3.83 | $2.42 |
| Boost | 5.82 | 0 | 4.50 | $2.10 |
| Boost + skill, no guideline | 6.54 | 2 | 3.25 | $2.13 |
| **Boost + this package** | **7.27** | **6** | 3.25 | $3.27 |

With the guideline, the skill activated in 6 of 6 sessions. Head to head, the package with Boost and the skill alone tied 6–6. Loading both skills does not weaken this one, but it costs about 35% more tokens.

## Queues, scheduler and commands

This round added jobs, workers, the scheduler and Artisan commands to the skill (`SKILL.md` §7, §7b and §7c, and the `queues-and-workers`, `scheduling` and `console-commands` references). It compares the skill with `main` (the version before the change) and with no skill.

**Method.** Builds ran on Sonnet, one fresh headless session each: three builds per arm for the target and holdout tasks, and at least two for the probe and the earlier tasks. Each target and holdout task has a hidden behavioural test file that the builder never sees, and its pass rate is the primary measure. Blind Opus judges scored two replicates, with two judges per task. The skill was revised only from the five target tasks. The two holdout tasks were never used to revise it, and the probe checks that a small task stays small. The regression rows below cover seven earlier tasks: the two marked `regression` in `eval/tasks.json` (sales-report, blade-catalogue) and five marked `archive` (blog-crud, csv-import, cart-discounts, filament-admin, caching). They check that the new text doesn't make the rest of the skill worse. None of them is about queues, though csv-import queues its import and caching uses a lock.

**Hidden tests** (3 builds per arm and task, 120 tests per arm):

| | No skill | `main` | This version |
|---|---|---|---|
| Passed | 40/40 (1 build per task) | 116/120 | 119/120 |

The hidden tests are near the ceiling for every arm, so they mainly catch broken builds. The one failure left is in queue-bugfix: one build in three, with either skill version, leaves a lock that a killed process holds too long.

**Judges** (mean overall score, round 3, replicates 1 and 2):

| Task set | `main` | Round 2 | This version |
|---|---|---|---|
| Target (5 tasks) | 7.50 / 6.97 | 6.68 / 7.54 | **7.88 / 8.05** |
| Holdout (2 tasks) | 6.45 / 6.42 | 7.72 / 7.70 | **8.22 / 8.25** |
| Probe (1 task) | 6.75 / 8.00 | 8.00 / 7.25 | 8.25 / 7.00 |
| Regression (7 tasks) | 7.41 / 6.93 | 7.89 / 7.98 | 7.52 / 7.58 |
| All 15 | 7.27 / 6.95 | 7.47 / 7.75 | **7.78 / 7.79** |

The final version ranked first on 13 and 15 of 30 judgements, against 6 and 4 for `main`. On the regression set it scores at or above `main` in both replicates. It scores about 0.4 below the round-2 builds there, and most of that gap is one task: both blog-crud builds put the `web` middleware group on the API routes. Neither skill version mentions that, and four fresh blog-crud builds didn't repeat it (they scored 8.15 and 8.30, level with round 2).

**What the rounds changed.** The judges' notes, checked against every build with grep, drove each revision:
- The first draft told builders to `Schedule::useCache('redis')`, and they hardcoded Redis, which breaks tests and local runs. The skill now says to choose the lock store by environment.
- Builders added `--force` and `--dry-run` to a cleanup that only the scheduler runs. The skill now keeps those guards for commands people run by hand.
- Builders scheduled nightly prunes at 01:00–02:00 UTC to stay out of the DST change window, which also moved them off the business timezone. The skill and `scheduling.md` now agree: when the task names a business timezone, use it, and run at 03:00 or later. Nightly prunes now run in that timezone at 03:00–03:30 in 3 of 3 builds, and no build invents a timezone the task didn't give.
- Rewriting the jobs section dropped two habits `main` had (`#[DeleteWhenMissingModels]`, `Retry-After` on 429s), and no version had covered a dispatcher whose state change is safe to repeat. With those three added back, `Retry-After` handling went from 0 to 3 of 3 shipment-sync builds, and all 3 claim the `markAsPaid()` transition with a conditional update.
- `Isolatable` takes its lock before `handle()`, so a support engineer's `--dry-run` was refused during the nightly run. All 3 export-purge builds now lock only around the deleting part.
- `#[UniqueFor]` equal to the schedule interval let an orphaned lock skip the next run. The skill now states the window (longer than the worst run, shorter than the interval), and 3 of 3 builds pick 3300 seconds for an hourly job.

**Non-regression checks.** Besides the regression tasks above:
- **Triggering:** on 22 prompts with Haiku (3 runs each, full user environment), this version loaded the skill on 42 of 42 should-trigger runs and 0 of 24 should-skip runs (`main`: 40/42 and 1/24). The six new prompts include a Symfony console command, a Node cron job and Celery, which should not trigger it.
- **Static checks** (`eval/static.py`, no LLM): over the regression tasks, every check is flat or lower than `main`, and Pint finds the same number of files to fix. Raw foreign-key arrays in tests are the one count that rose, and every hit was a legitimate test input.
- **Audit traps:** the audit-mode trap fixture scored the same as `main`. Both versions sometimes over-rewrite traps b and d. This change doesn't touch them, and they are tracked separately.
- **Cost:** builds cost the same with this version as with `main` ($0.38 vs $0.37 on average) and take about as long. The skill grew from 250 to 308 lines.

Raw judgements, mappings, per-build stats and hidden-test results are in [`eval/results/queues-round/`](../eval/results/queues-round). CI checks that the round 3 and round 4 tables still re-derive from them.

## Races, API auth, files, schema, HTTP client and events

This round added six areas to the skill: races (`SKILL.md` §8b), API guards and error responses (§3b), file uploads (§7d), migrations (§5b), outbound HTTP (§8c), and events and mail. Five new references cover the details: `concurrency`, `files-and-uploads`, `migrations`, `http-client` and `events-and-notifications`. The first three areas were real bugs in every arm of the queue round's builds.

**Method.** As in the queue round, with three changes:
- Before any build, two independent correct reference builds per task (for example a pessimistic lock and a conditional `UPDATE`) had to pass every hidden test. Three tests rejected a correct design and were fixed first.
- Every API task checks a guest request without an `Accept` header. One `bootstrap/app.php` line flips that check in every task, so it is reported on its own row.
- Each revision was rebuilt on all 23 tasks, so every row below comes from the text that was judged.

Target and holdout tasks have three builds per arm, and the probe and the 13 regression tasks have two. The regression tasks are the queue round's eight plus sales-report, blog-crud, csv-import, blade-catalogue and caching. Blind Opus judges scored two replicates, with two judges per task.

**Hidden tests** (41 builds per skill arm, 289 tests):

| | No skill | `main` | This version |
|---|---|---|---|
| Guest without `Accept` gets a JSON 401 | 1/8 | 3/23 | **23/23** |
| Every other hidden test | 63/63 | 265/266 | 266/266 |

Every reference build (before its fix) and 20 of 23 `main` builds fail it: an API guest that sends no `Accept` header gets a 500, because the default guest redirect calls `route('login')`. Apart from that check, every arm is at the ceiling. The race, rollback, retry, upload and backfill checks pass in every arm, so the judges' notes are the measure for those areas.

**Judges** (mean overall score, replicates 1 / 2; `main` was judged again in each round, so its numbers move a little):

| Task set | `main` | Draft | Round 2 | This version |
|---|---|---|---|---|
| Target (7 tasks) | 7.76 / 8.07 | 7.09 / – | 8.15 / 7.84 | **8.27 / 7.99** |
| Holdout (2 tasks) | 7.08 / 7.28 | 8.72 / – | 7.90 / 7.88 | **7.95 / 8.18** |
| Probe (1 task) | 8.00 / 7.90 | 8.45 / – | 8.50 / 8.50 | 8.00 / 9.00 |
| Regression (13 tasks) | 7.63 / 7.47 | 7.97 / – | 7.86 / 7.62 | **7.72 / 7.83** |
| All 23 | 7.64 / 7.65 | 7.79 / – | 7.98 / 7.75 | **7.92 / 7.96** |

This version ranked first on 27 and 28 of 46 judgements, against 16 and 18 for `main`. It had fewer bugs per build (1.43 and 1.48, against 1.96 and 1.78), and fewer on targets alone (0.79 and 0.79, against 1.43 and 0.86). On targets the second replicate is a tie. The holdouts, which were never read while revising, favour it in both replicates. Judges scored its simplicity slightly lower than `main` (7.70 / 7.80 against 7.86 / 8.07).

**What the rounds changed.** Each judged miss was checked with grep across every build of that task:
- The draft said token abilities sit "on top of a policy", and 2 of 3 orders-api builds checked `tokenCan()` in a policy that runs after the FormRequest: a read-only token got 422, not 403. The same order, authorization after validation, showed in 2 of 2 blog-crud builds. Now 0 of 3 do it: abilities run as route middleware ahead of route-model binding (3 of 3, so a missing id and another user's id both get 403), and actions that take a FormRequest authorize on the route or in `authorize()`.
- The draft's race snippet inserted the child row before a guarded `UPDATE` of the parent, and 3 of 3 coupon builds copied it. On MySQL two concurrent requests then deadlock on the foreign-key lock. The snippet now locks the parent row first, as all 3 `main` builds did.
- The draft's `$file->store('documents')` left the disk implicit in 3 of 3 vault builds. The snippet now names the private disk, and 3 of 3 do.
- `Validator::make` per CSV row (3 of 3) was heavy and gave generic messages, and counting `fgetcsv()` records put line numbers out of step with the file. Builds now parse one physical line at a time with explicit checks (3 of 3).
- One draft carrier build reported every transient failure to the error tracker. The skill now says to report only what a person must act on.
- Second round: one non-atomic migration on a 20-million-row MySQL table, and a `down()` that missed indexes. The skill now asks for one DDL step per migration and an index before the foreign key.

**Non-regression checks.**
- **Triggering:** over two full rounds of 30 prompts with Haiku (6 runs each), this version and `main` both loaded the skill on 109 of 114 should-trigger runs and 0 of 66 should-skip runs. The eight new prompts (API guests, a migration on a big table, uploads, a hanging HTTP call, a race; Django migrations, an Express upload, a curl option) behave as expected.
- **Static checks:** no build in any skill arm stores a client file name, calls `Http::` without a timeout, or retries without `when`. Raw foreign-key arrays in tests and `chunk()` are at or below `main`, and Pint finds about as much to fix (0.18 files per build against 0.16). This version adds `Http::preventStrayRequests()` to apps that make no HTTP calls more often than `main` (16 against 10 of 55 builds), although the skill now says not to.
- **Audit traps:** no trap failed in two runs (`main` failed trap d once).
- **Cost:** builds cost about the same ($0.30 against $0.32) and take about as long. `SKILL.md` grew from 308 to 394 lines.

**Caveats.** Three snippets use the domain of a target task: bookings with a capacity (coupons), a carrier rate quote, and `orders:write`. That can lift target scores, so the holdouts are the cleaner signal. The hidden tests found one difference between versions. The rest of the evidence is judge scores from two replicates, whose per-task numbers move by up to 1.5 points between replicates.

Raw judgements, mappings, per-build stats, hidden-test results, static counts, triggering and audit runs are in [`eval/results/races-round/`](../eval/results/races-round). CI checks that every table re-derives from them.

## Webhooks, security, Livewire, Inertia, errors and logging, dates and money

This round added six areas to the skill: inbound webhooks (`SKILL.md` §3c), a security baseline (sort allow-lists, bound raw SQL, LIKE escaping, scoped `exists`, secret columns), Livewire without Filament (§9b), the server side of Inertia (§9c), errors and logging (§11b), and dates and money. Six new references cover the details: `webhooks`, `security`, `livewire`, `inertia`, `observability` and `dates-and-money`. The webhook rules are provider-neutral, and the eval task uses a made-up provider.

**Method.** As in the races round, with two changes:
- `prev` doesn't depend on this round's text, so its builds and one `plain` build per new task ran as a pilot before any skill text was written. Every pilot build passed every hidden test, after two inertia-projects checks that rejected correct builds were fixed (an enum compared to a string, and a seed whose newest entry had the lowest id). Two Opus reviewers then read the pilot builds and listed the misses they found, and `eval/misses.py` counts those misses by grep. That list was fixed before the draft, and it is the main measure of this round.
- Livewire 4 and Inertia 3 got their own base apps (`base-livewire`, `base-inertia`).

There are six target tasks (acme-webhooks, notes-search-api, livewire-notes, inertia-projects, payments-errors, invoice-totals), three holdouts (team-invitations, partner-sync, subscription-renewals) and one probe (team-activity). Target and holdout tasks have three builds per arm, and the probe and the 12 regression tasks two. The regression tasks are sales-report, blog-crud, blade-catalogue, cart-discounts, filament-admin, scheduled-reports, shipment-sync, export-purge-command, carrier-quote, orders-api, stock-csv-import and token-login. Blind Opus judges scored two replicates, with two judges per task. One revision followed the draft, and it was rebuilt on all 22 tasks.

**Pre-registered misses** (builds that make the miss, out of 3 per skill arm and 1 for `plain`):

| Task | Miss | No skill | `main` | Draft | This version |
|---|---|---|---|---|---|
| acme-webhooks | the receiver is in the `web` group (session, CSRF exclusion, a 302 on bad input) | 1/1 | 3/3 | 0/3 | 0/3 |
| notes-search-api | `when($term)` treats a search for `0` as no search | 0/1 | 3/3 | 0/3 | 0/3 |
| team-invitations (holdout) | the invite token is not in `dontFlash` | 1/1 | 1/3 | 0/3 | 0/3 |
| subscription-renewals (holdout) | a counter is read and written back without a lock or an atomic update | 0/1 | 1/3 | 0/3 | 0/3 |
| livewire-notes | the query-count test measures only the first render | 1/1 | 3/3 | 1/3 | 0/3 |
| inertia-projects | a global `JsonResource::withoutWrapping()` | 0/1 | 1/3 | 0/3 | 0/3 |
| inertia-projects | two or more resource classes for three-field props | 0/1 | 3/3 | 0/3 | 0/3 |
| **Total** | | | **15/21** | **1/21** | **0/21** |

How to read this table: the misses were found by reading these same `main` builds, so `main`'s count is in-sample and every listed miss is at least 1/3 for `main` by construction; a fresh `main` draw would likely score lower. The draft was written knowing the list, and several lines answer a check almost directly (`when($term)`, `withoutWrapping()`, `dontFlash`, resource classes only when an API shares them). So 0/21 shows the text fixes the listed misses, not that it generalises, and the two holdout rows were known before the draft. Four of the seven misses are absent from the `plain` build and present in `main`: part of the gap is the new text undoing side effects of v0.3.0. Each check is a grep, so a miss written in a form the regex doesn't match counts as fixed.

A seventh check, an exception throttle on every `Throwable` in partner-sync, was listed as "look at" because the brief makes it debatable. It is 3/3 for `main` and this version and 2/3 for the draft.

**Hidden tests** (43 builds per skill arm, 510 tests): every arm is at the ceiling, `plain` included. The one difference is the earlier guest-without-`Accept` check on stock-csv-import and token-login: `main` passes 2 of 6, the draft and this version 6 of 6.

**Judges** (mean overall score, replicates 1 / 2; `main` was judged again in each round, so its numbers move a little):

| Task set | No skill | `main` | Draft | `main` | This version |
|---|---|---|---|---|---|
| Target (6 tasks) | 6.47 / – | 7.33 / 6.92 | 7.69 / 8.22 | 7.23 / 7.28 | **8.38 / 8.34** |
| Holdout (3 tasks) | 6.73 / – | 7.65 / 7.23 | 8.67 / 8.63 | 8.15 / 6.88 | **8.28 / 8.35** |
| Probe (1 task) | 7.90 / – | 8.50 / 8.40 | 8.90 / 8.65 | 8.35 / 8.50 | **8.70 / 8.50** |
| Regression (12 tasks) | – | 7.34 / 7.22 | 8.07 / 8.41 | 7.42 / 7.23 | **8.24 / 8.20** |
| All 22 | 6.69 / – | 7.43 / 7.20 | 8.09 / 8.40 | 7.51 / 7.25 | **8.30 / 8.28** |

The first `main` column was judged against the draft, and the second against this version. This version ranked first on 34 and 40 of 44 judgements, against 9 and 4 for `main`. It had fewer bugs per build (0.84 and 1.02, against 1.86 and 2.25) and higher correctness on targets and holdouts (8.39 and 8.56, against 7.28 and 6.89).

Single tasks below `main`: blade-catalogue, cart-discounts, invoice-totals and team-invitations (a holdout) in replicate 1; export-purge-command and invoice-totals in replicate 2. The same `main` builds judged twice moved by up to 2.6 points on one task (team-invitations, 8.60 and 6.00), and their holdout mean moved by 0.5, more than this version's holdout lead in replicate 1, so that lead is within judge noise. Two results go the other way in both replicates:
- **invoice-totals** (a target) scored lower than `main` in both replicates (7.25 / 7.00 against 8.60 / 7.75). The judges found input-shape bugs: `lines` sent as an object instead of a list, `currency` sent as an array, and an amount regex without the `/D` modifier, so `"1.50\n"` is accepted. Every arm parses amounts with a regex. The skill text has no regex and says nothing about these input shapes, so this round did not revise for them.
- **Probe simplicity** is below `main` in both replicates (7.50 / 8.50 against 8.00 / 9.00), while the probe's overall score is level or higher.

**What the revision changed.** Each judged miss in the draft's target builds was checked with grep across every build of that task:
- 2 of 3 draft livewire-notes builds registered components with `Livewire::component()`, copied from a line in the draft. Livewire 4 resolves components by name, so the line is gone, and 0 of 3 builds register.
- Draft Livewire builds authorized twice, with a policy and a scoped lookup. The skill now says to choose one.
- 3 of 3 draft invoice-totals builds called `brick/math` without requiring it in `composer.json`. The money paragraph now says to require it when you call it directly, to do integer maths on the digits, and to cast minor-unit columns to `integer`. Now 0 of 3 do it.
- The webhook section now acknowledges an unknown event type before validating its payload, dispatches a stored but unprocessed delivery again, and is never stricter than the provider's contract.

**Non-regression checks.**
- **Triggering:** 40 prompts with Haiku over two full rounds (10 new: 6 should trigger and 4 should skip, including an Express webhook, a Vue component, Django time zones and Rails with Inertia). This version loaded the skill on 147 of 150 should-trigger runs, against 141 of 150 for `main`, and on 0 of 90 should-skip runs for both.
- **Static checks:** no build in any skill arm matched the greps for `Date::use`, an `encrypted` cast, a re-encoded body next to an HMAC, `==` on a secret, `whereDate(`, `addMonth()`, `getMessage()` passed to a log call, or a typed Eloquent collection in a Livewire public property. The greps miss some forms (for example `!==` on a signature, or an untyped `public $notes`), and the `#[Locked]` count did not scan single-file components when it ran. Counts of `#[Locked]`, `throttle`, `report(`, `Log::` and `catch (\Throwable)` per build are within 0.02 of `main` or lower. Some rows go the other way: `(int) ($x * 100)` appears once in this version and twice in the draft (0 for `main`), `DB::` in controllers in 2 builds (0 for `main`), and raw foreign-key arrays in tests at 0.83 per build against 0.72.
- **Audit traps:** over two runs each, `main` failed trap b twice, the draft once (trap b), and this version once (traps b and d in the same run): two failing traps each for `main` and this version, but trap d failed only for this version. The trap b and d rewrites are a known flake from earlier rounds.
- **Cost:** builds cost $0.40 against $0.34 and take 107 against 92 seconds. `SKILL.md` grew from 394 to 431 lines; the rest went into references.

**Caveats.** The hidden tests found no difference between versions in the new areas, so the evidence is the pre-registered misses (from one pilot, three builds per arm) and judge scores from two replicates. The misses were listed by reading `main` builds, so they measure what `main` got wrong, not every rule in the round. Per-task judge scores move by up to 2.6 points between replicates. Replicate N judges build N, so the third build of each task counts only toward the hidden tests and the misses. The rubric also reflects the conventions the skill teaches.

**Out-of-sample replicate.** After the merge, a third set of builds (three per arm) ran on the eight tasks behind the misses, with the tightened `misses.py` and the updated hidden tests:

| | `main` (v0.3.0) | This version with the review fixes |
|---|---|---|
| Pre-registered misses | 7/21 | **0/21** |
| Hidden tests | 360/360 | 358/360 |

`main`'s count fell from 15/21 in-sample to 7/21 on fresh builds, as expected for misses that were read from its own builds. The gap holds: the dontFlash token miss is 2/3 against 0/3, the first-render query test 3/3 against 0/3, and resource-class ceremony 2/3 against 0/3. The new invoice check found the same input-shape bug the judges had flagged: 2 of 3 builds of this version, and none of `main`'s, answer a `currency` sent as an array with a 500, because `rules()` cast the raw input to a string. `SKILL.md` now says to check the type there. The exception throttle on every `Throwable` (a "look at" item) is still 3/3 in both. Data: [`eval/results/webhooks-security-round/replicate3/`](../eval/results/webhooks-security-round/replicate3).

The judged text is commit `dfb80fb`. After the results, review fixes changed five skill files (`SKILL.md` §3c and the money and dates paragraph; `webhooks.md`, `livewire.md`, `observability.md`, `dates-and-money.md`), the checklist greps and a few version notes. Those changes were not judged. The out-of-sample replicate above built them (commit `30c9be2`) for the miss counts and hidden tests only; the `rules()` type check added after it has not been built.

Raw judgements, mappings, per-build stats, hidden-test results, static and miss counts, triggering and audit runs are in [`eval/results/webhooks-security-round/`](../eval/results/webhooks-security-round). CI checks that the judge, build and hidden-test tables re-derive from them. The miss and static counts come from `misses.py` and `static.py` run on the build trees, which are not committed.

## Installed packages and trust boundaries (v0.5.0)

This round came out of a research pass in November 2026. Six researchers covered the Laravel 12/13 framework and its advisories, Spatie's guidelines and packages, first-party packages, open-source Laravel apps, PHP tooling and the agent-skill ecosystem, and a skeptic checked each finding against the skill and a primary source (76 findings; plan in [docs/plans/packages-trust-boundaries.md](plans/packages-trust-boundaries.md)). The changes:
- **Spatie packages.** A new `references/packages.md` covers spatie/laravel-permission, -query-builder, -data, -model-states and -medialibrary, and `SKILL.md` §0 sends the agent there when `composer.lock` lists one. `SKILL.md` gets one rule each for the defaults that bite: a permission named like a policy ability is granted for every model; a bare query-builder filter is a partial `LIKE`; `Data::from($request->all())` never validates.
- **Trust boundaries.** Every `exists`/`unique` gets a type rule, and a user with no tenant is denied. The stored upload is read from validated data. A paged `ORDER BY` ends in a unique column. Absolute links come from `APP_URL`, with trusted hosts pinned and proxies trusted by range. User Markdown is rendered with HTML escaped and unsafe links off.
- **Corrections.** The `trustProxies(at: '*')` example, `/** @test */` under PHPUnit 12, `pint --dirty` outside Git, the Pest 4/5 version line, `composer audit` and Laravel 11's end of security support, plus newer 13.x APIs in references.

**Method.** As in round 7: arms `plain`, `prev` (v0.4.0) and the change; a new `base-spatie` app with the five packages installed; ten new tasks whose hidden tests each passed two independent correct reference builds and failed a naive one. One difference: the draft was written from the research **before** the pilot, so it never saw the misses list. The `prev` and `plain` pilot ran next, two Opus reviewers per task read only those builds, and `misses.py` got the list before any skill build was read. Two revisions followed the draft, each from defects the judges found in target-task builds only.

There are six target tasks (team-permissions, shipments-api, profile-patch, payment-states, invoice-uploads, markdown-comments), three holdouts (block-user, password-reset-links, activity-feed) and one probe (team-roles-page). The 12 regression tasks are sales-report, blog-crud, blade-catalogue, filament-admin, shipment-sync, export-purge-command, carrier-quote, orders-api, stock-csv-import, token-login, notes-search-api and document-vault. Targets and holdouts have three builds per skill arm and one `plain`; the probe and regression tasks two. Two blind Opus judges per task scored replicates 1 and 2.

**Pre-registered misses** (builds that make the miss):

| Task | Miss | No skill | v0.4.0 | Draft | This version |
|---|---|---|---|---|---|
| team-permissions | `hasPermissionTo()` (throws when the permission row is missing) | 0/1 | 1/3 | 0/3 | 0/3 |
| team-permissions | `DatabaseSeeder` fails on a second deploy run | 1/1 | 2/3 | 2/3 | 0/3 |
| team-permissions | unbounded `body` into a `TEXT` column (MySQL error, not 422) | 1/1 | 2/3 | 3/3 | 3/3 |
| shipments-api | paginated links drop the filters | 1/1 | 0/3 | 0/3 | 1/3 |
| profile-patch | `include` parameter not checked | 1/1 | 0/3 | 0/3 | 0/3 |
| payment-states | receipt sent inside the open transaction | 1/1 | 3/3 | 2/3 | 0/3 |
| invoice-uploads | stored file read with `$request->file()`, not the validated file | 1/1 | 3/3 | 0/3 | 0/3 |
| block-user (holdout) | reset link built from the request host | 0/1 | 1/3 | 0/3 | 0/3 |
| block-user (holdout) | login without a throttle | 1/1 | 0/3 | 0/3 | 0/3 |
| password-reset-links (holdout) | `env()` outside config | 0/1 | 1/3 | 0/3 | 2/3 |
| activity-feed (holdout) | no morph map at all | 1/1 | 0/3 | 1/3 | 1/3 |
| **Targets** | | 6/7 | **11/21** | **7/21** | **4/21** |
| **Holdouts** | | 2/4 | **2/12** | **1/12** | **3/12** |

How to read this table: the list was read from the v0.4.0 and `plain` builds, so v0.4.0's count is in-sample. The draft never saw the list, so its 7/21 on targets is out of sample. The revisions were written from the draft's judged target bugs, two of which are also on this list (the deploy seeder and the receipt inside the transaction), so this version's drop on those two lines is in-sample. The `env()` hits for this version are `env('TRUSTED_PROXIES')` in `bootstrap/app.php`: the new rule says to trust only the balancer's range, and builds read the range from `env()`, which returns `null` once config is cached. Every check is a grep. 38 more "look at" items are in [`misses.md`](../eval/results/packages-round/misses.md).

**Hidden tests** (45 builds per skill arm, 473 tests on tasks that have them): v0.4.0 470/473, draft 470/473, this version 473/473, `plain` 108/108. markdown-comments separates the arms (a paged walk over tied timestamps: v0.4.0 25/27, this version 27/27); every other new task is at the ceiling for every arm.

**Judges** (mean overall score, replicates 1 / 2; v0.4.0 was judged again in each round, so its numbers move):

| Task set | No skill | v0.4.0 | Draft | v0.4.0 | This version |
|---|---|---|---|---|---|
| Target (6 tasks) | 6.35 / – | 8.07 / 7.87 | 8.52 / 7.56 | 7.67 / 6.96 | **8.39 / 8.24** |
| Holdout (3 tasks) | 6.72 / – | 7.78 / 7.83 | 6.88 / 7.58 | 7.67 / 7.37 | **7.72 / 8.17** |
| Probe (1 task) | 6.65 / – | 7.50 / 7.25 | 7.60 / 8.00 | 8.30 / 7.40 | 7.90 / 7.00 |
| Regression (12 tasks) | – | 7.82 / 7.60 | 8.30 / 8.19 | 8.05 / 7.76 | 8.03 / 7.82 |
| All 22 | 6.49 / – | 7.87 / 7.69 | 8.13 / 7.93 | 7.91 / 7.47 | **8.08 / 7.95** |

This version had fewer bugs per build than v0.4.0 (1.05 and 1.05, against 1.39 and 1.50) and higher correctness on targets (8.42 / 8.50 against 7.46 / 7.17) and holdouts (8.00 / 8.50 against 7.67 / 7.50).

The draft did not pass: holdout correctness was lower in replicate 1 (6.67 against 7.83) and target correctness in replicate 2 (7.58 against 7.92). In replicate 2 one shipments-api build scored 5.00: a `->default(null)` on a boolean query-builder filter makes it run on every request. The draft's regression lead (8.30 / 8.19) did not hold after the revisions (8.03 / 7.82, level with v0.4.0).

**What the revisions changed.** Each item is a defect the judges found in builds of a target task, checked against the installed source. Revision 1, from the draft:
- `integer` passes JSON `true`, `"+1"` and `" 1"`; ids in a JSON body use `integer:strict` (2 of 3 shipments-api draft builds).
- query-builder `->default(null)` also sets `nullable()`, so the filter runs with `null` on every request.
- A receipt sent inside `DB::transaction()` goes out even if the commit fails.
- Permission seeders that deploys run: the skeleton's `DatabaseSeeder` uses `WithoutModelEvents`, which stops the package's cache flush, and creates a fixed test user that fails a second run; with teams on, reset the team id first and restore it after a check.

Revision 2, from revision 1: "send it after the closure returns" led a payment-states build to send the receipt synchronously after the commit, so a mail failure left a paid payment and a 500. The text now says to queue the mailable with `afterCommit()`. payment-states scored 6.75 / 6.20 with revision 1 and 7.60 / 7.50 with revision 2 (v0.4.0: 7.80 / 6.50 in the same judgements). Revision 2 changes one sentence, so it was rebuilt and judged again only on the tasks that send mail: payment-states and the holdouts block-user and password-reset-links. The other 19 tasks are revision-1 builds, whose text differs only in that sentence. The revision-1 builds of the three rebuilt tasks are kept as arm `rev1`.

**Pass bar** (from the plan):
1. Hidden tests not lower on any task: **met**. Misses lower in total (7 against 13): **met**. Not higher on any holdout: **not met** on two. activity-feed is 1/3 against 0/3 (one build has no morph map; the rule is only in `eloquent.md`, which that build didn't read). password-reset-links is 2/3 against 1/3 (`env('TRUSTED_PROXIES')`, above). Holdouts can't drive a revision, so both stay as known gaps for the next round.
2. Bugs per build lower and correctness not lower on targets and holdouts, both replicates: **met**.
3. Regression mean ≥ v0.4.0 − 0.3 (8.03 / 7.82 against 8.05 / 7.76), regression hidden tests not lower, probe simplicity ≥ v0.4.0 − 0.5 (9.00 / 7.50 against 7.50 / 7.50): **met**. The probe's overall score is lower in both replicates (7.90 / 7.00 against 8.30 / 7.40).
4. The skill fired in every `skill` and `prev` build: **met** (106/106).

**Non-regression checks.**
- **Triggering:** 40 prompts, Haiku, 3 runs each: 75/75 should-trigger and 0/45 false triggers, for both this version and v0.4.0.
- **Static checks:** per-build counts of `lockForUpdate`, `Cache::lock`, `throttle`, `report(`, `Log::` and `catch (\Throwable)` are within 0.02 of v0.4.0. No build matched `Date::use`, an `encrypted` cast or `catch (\Exception)`.
- **Audit traps:** two runs each. This version and v0.4.0 behave the same: each fails trap d (`scopeAccepted()`) in one run with a rewrite that breaks PHPStan and the tests, and leaves it unverified in the other. Every other trap passes for both. Trap d is a known flake from earlier rounds.
- **Cost:** builds cost $0.41 against $0.43 and took about the same time (92 against 105 seconds). `SKILL.md` grew from 431 to 445 lines. The round cost about $75 in builds and about $110 in judging, including re-judged tasks.

**Caveats.** Hidden tests are at the ceiling on nine of ten new tasks, so the evidence is the misses (one pilot, three builds per arm) and judge scores from two replicates, which move by up to 3.5 points on one task between replicates (shipments-api, draft). Six builds were killed by the session (exit 143) and rebuilt once, and their tasks were judged again; that re-judging moved v0.4.0's regression mean by 0.07 / 0.29 through judge variance alone. Replicate N judges build N, so the third build of each target and holdout counts only toward hidden tests and misses. The rubric reflects the conventions the skill teaches.

Raw judgements, mappings, per-build stats, hidden-test results, static and miss counts are in [`eval/results/packages-round/`](../eval/results/packages-round). CI checks that the judge, build and hidden-test tables re-derive from them.

## Redis and Valkey connections (round 9)

This round came from moving a production Laravel 12.73 app (Apache mod_php, phpredis 6.3, 0.5 vCPU tasks) from the `database` cache store to TLS-only ElastiCache Valkey 8 with a per-tenant ACL user. The move hit gaps the skill didn't cover: `REDIS_SCHEME=tls` was silently ignored, unset timeouts let a hung node hold requests for 60 s, per-request TLS handshakes timed out under load, and persistent connections can put a lock in the wrong database. Five researchers read Laravel 11.57, 12.73/12.74 and 13.44, phpredis 6.3.0 and 6.4.0RC1, predis 2.4 and 3.8, Horizon and Octane, and the Redis, Valkey and ElastiCache docs (plan in [docs/plans/redis-connections.md](plans/redis-connections.md)). The changes:
- **New `references/redis.md`.** Client choice and the config keys that differ between phpredis and predis; the missing `scheme` key, `url` overrides, certificate host names, ACL users and the categories Laravel needs; prefix layering against ACL key patterns; timeouts (unset means `default_socket_timeout`, and on 13.26+ a read against a silent node costs about three timeouts); persistent connections and the phpredis pool (`persistent_id` is ignored by default, and phpredis's own retry can run a db 0 command in db 1, phpredis issue #1920: set `max_retries => 0`); READONLY after a failover per Laravel version; fail-open for speed-up reads only; the `database` store's unpruned rows; store switches in a rolling deploy; eviction; cluster mode; testing without Redis.
- **`SKILL.md` §8.** Four bullets scoped to tasks that set up or change Redis connections, one checklist line, one References row.

**Method.** Arms `plain`, `prev` (v0.5.1) and the change, on Laravel 13.44. The new tasks' hidden tests run against a real server: a PHP 8.5 + phpredis 6.3.0 container next to a TLS-only Valkey 8 with ACL users (`shop` may touch only `shop:*` keys and no `@dangerous` commands), a host that accepts TCP and never answers, and a host that refuses connections ([eval/valkey/](../eval/valkey)). The build's `.env` is removed first, so it runs from config defaults plus the production env the brief lists. Every hidden test passed two or more correct reference builds and failed the trap on a naive one. The draft was written from the research before any build. An Opus reviewer checked the draft against source and the Valkey stack (20 findings, all fixed before the first skill build), and another checked the tasks for fairness (test-only fixes, no brief changes after the pilot). Two revisions followed, each from defects the judges found in target-task builds only, then three more at the maintainer's request after the PR opened.

There are three targets (valkey-cache: move the cache and locks to the TLS node with an ACL user and a time budget; persistent-valkey: persistent connections under mod_php; valkey-outage: sign-in survives an outage, the payouts lock doesn't), one holdout (valkey-queue: the queue plus Horizon on the same node) and one probe (orders-today: a cached count where Redis is already set up). The regression set is scheduled-reports, shipment-sync, coupon-redeem, carrier-quote, token-login, caching and sales-report. Targets and the holdout have three builds per skill arm and one `plain`; the probe and regression tasks two. Two blind Opus judges per task scored replicates 1 and 2.

**Hidden tests** (the primary measure):

| Task | No skill | v0.5.1 | Draft | This version |
|---|---|---|---|---|
| persistent-valkey | 11/15 | 33/45 | **45/45** | **45/45** |
| valkey-cache | 6/6 | 18/18 | 18/18 | 18/18 |
| valkey-outage | 7/7 | 21/21 | 21/21 | 21/21 |
| valkey-queue (holdout) | 5/5 | 15/15 | 15/15 | 15/15 |
| orders-today (probe) | 4/4 | 8/8 | 8/8 | 8/8 |
| Regression (5 tasks with hidden tests) | – | 74/74 | 74/74 | 74/74 |

persistent-valkey separates the arms. Every v0.5.1 build and the `plain` build fail the same four lock tests: after a dropped socket, phpredis reconnects without re-selecting db 0, and the `payouts:run` lock lands in the cache's database, where another container doesn't see it. All three v0.5.1 builds gave each connection its own `persistent_id`, which phpredis ignores while pooling is on (the default). All builds of this version set `max_retries => 0` with persistent connections and pass. The other tasks are at the ceiling for every arm: when a brief states TLS, an ACL prefix and a time budget outright, Sonnet already gets the scheme, prefix and timeouts right (the `plain` valkey-cache build even budgets for Laravel 13's retry).

**Judges** (mean overall score, replicates 1 / 2):

| Task set | No skill | v0.5.1 | This version |
|---|---|---|---|
| Target (3 tasks) | 5.58 / – | **7.80 / 7.55** | 7.40 / 7.10 |
| Holdout (1 task) | 6.80 / – | 5.40 / 6.75 | **8.20 / 8.00** |
| Probe (1 task) | 6.75 / – | 8.10 / 8.35 | 8.15 / 7.90 |
| Regression (7 tasks) | – | 7.81 / 7.97 | 7.97 / 7.75 |
| All 12 | 6.06 / – | 7.63 / 7.80 | 7.86 / 7.62 |

v0.5.1 was judged again next to each version, so its numbers move between rounds (its target mean was 7.83 / 7.57 next to revision 2).

The judges score this version lower on the targets in both replicates (7.40 / 7.10 against 7.80 / 7.55). The four new Redis tasks were rebuilt on the final text and judged again with every arm. valkey-outage scores above v0.5.1 in both replicates (8.45 / 8.00 against 7.65 / 7.45). valkey-cache stays lower (6.75 / 6.80 against 8.25 / 8.20): its builds now keep the cache on database 0 with `max_retries => 0`, and the judges dock the `SELECT 0` that a set `database` still sends (they prefer a null `database`, which sends none), plus cutover-doc steps and timing comments. On persistent-valkey (7.00 / 6.50 against 7.50 / 7.00) the judges disagree with the hidden tests in one direction and have a fair point in another:
- They gave the v0.5.1 builds 6 to 8.5 and listed none of their lock leaks, and judgements in every round asked for a distinct `persistent_id`, which phpredis 6.3 ignores while pooling is on (`library.c:899-949`, default `redis.pconnect.pool_pattern=""`). One final-round judge again called `max_retries => 0` "a doubtful premise" (phpredis re-selecting the database itself; it re-selects only a non-zero db). Judges run in a sandbox without a Redis server, so they can read the config but not watch a socket drop.
- Most judgements docked a real cost of `max_retries => 0`: after a socket drops mid-request, the next non-idempotent command (a lock `SET NX`, a release `EVAL`, a `SETEX`) throws, because 13.26+ retries only idempotent commands. `references/redis.md` states it and names the alternative that keeps phpredis's retry (`pool_pattern=i` plus a distinct `persistent_id` per connection).

On valkey-cache and valkey-outage the judges found things they could check: two connections per request (locks on db 0, cache on db 1) and the extra connect this costs in an outage, tests that boot `artisan tinker` in a subprocess, cutover docs with wrong steps, and in revision 1 a hand-rolled try/catch in each caller. The revisions aimed at these. No valkey-outage build read a reference file, so only the `SKILL.md` bullets could reach them. The target means moved from 6.52 (draft) to 6.05 / 6.53 (revision 1), 6.55 / 6.97 (revision 2), 6.47 / 7.08 (revision 3), 5.97 / 7.40 (revision 4) and 7.40 / 7.10 (revision 5). v0.5.1's moved between 7.47 and 7.83 over the same rounds.

**What the revisions changed.** Revision 1, from the draft: the fail-open example became one shared class with the `remember()` shape, added only when the task asks for outage behaviour, and the text says to keep the timeouts a task states (draft builds lowered a stated 2 s connect timeout to 1 s and wrapped each caller); `max_retries` keeps the `REDIS_MAX_RETRIES` override; the cutover section says to smoke-test from the new release and to clear the `database` store before rolling back. Revision 2, from revision 1: a working `scheme` line stays as it is (builds rewrote one to the `'tcp'` default, which throws on 13.12+ with a `tls://` host); each named connection is its own connect and timeout; a short Testing section (assert config in-process, no `tinker` subprocesses). Revision 2 touches only Redis-connection text. The three targets and the holdout (a Redis task whose builds read `references/redis.md`) were rebuilt and judged again. The probe and regression builds are revision-1 builds: none of them read `references/redis.md`, so they differ from this version only in the four Redis-scoped `SKILL.md` bullets. Revision 1's target and holdout builds are kept as arm `rev1`.

After the final review, a few corrections went into the text without another rebuild: `env('REDIS_SCHEME') ?: 'tcp'` (an empty value no longer gives `://host`), the ACL rule in `SKILL.md` (a key pattern matches the connection prefix; queue keys don't carry `cache.prefix`), the cost of `max_retries => 0` and the `pool_pattern=i` alternative, predis `retry` with `max_retries` on 13.19+, web requests in the cutover plan, and the scope guard on the eviction bullet. Revisions 3 to 5 came later, and the final builds of all four new Redis tasks (persistent-valkey included) were made from the final text, so they have every correction.

Revision 3, from revision 2's judged valkey-cache and valkey-outage builds: when a cache store first moves to Redis, its `lock_connection` points at the cache connection, so a request makes one connect, not two; an app already on Redis keeps its lock connection, database and prefix. All three valkey-cache builds then used one connection, and all three valkey-outage builds (an app already on Redis) kept theirs. Only these two tasks were rebuilt and judged again. Revision 2's builds of them are kept as arm `rev2`.

Revision 4, from revision 3's judged valkey-cache builds (every judgement flagged the cache in database 1): when a cache store first moves to Redis on a node shared with other apps, every connection stays on database 0 and the prefix separates the apps. Before Valkey 9.1 an ACL has no database rule, so db 1 isolates nothing, and cluster mode rejects `SELECT 1`. valkey-cache and valkey-queue were rebuilt; all three valkey-cache builds moved to database 0. Replicate 2's valkey-cache score rose above v0.5.1 (7.70 against 7.25). Replicate 1's fell (5.75), because that build kept phpredis's `max_retries` at 3: on a closed socket phpredis reconnects up to `max_retries` times, each with a backoff and a connect, and with 2 s timeouts that can pass the brief's 5 s (`library.c` `redis_check_eof`, 6.3.0). v0.5.1's builds had set 0 there.

Revision 5, from that finding: a request with a hard time budget sets `max_retries => 0`, with the worst case (about 9 s with three retries and 2 s timeouts) and the cost of 0 spelled out. One valkey-outage build then moved an existing app's cache database and lock connection to save a `SELECT`, so the first-move rules in `SKILL.md` became one sentence followed by a bold "an app already on Redis keeps its lock connection, database and prefix". A second valkey-outage build still did so, citing the time budget; one v0.5.1 build moved the database too. All four new Redis tasks were rebuilt on the final text and judged again with every arm. Every valkey-cache and valkey-outage build set `max_retries => 0`, and every persistent-valkey build kept database 1 and its lock connection. A first rebuild of revision 5 was discarded: builders from a cancelled run kept editing the same folders. Revision 3's and 4's builds are kept as arms `rev3` and `rev4`.

**Pass bar.**
1. Hidden tests: this version passes 181/181 on every task that has them, v0.5.1 169/181 and `plain` 33/37. It beats both on persistent-valkey and is level elsewhere: **met** on the primary measure.
2. Judge score on the targets not lower than v0.5.1: **not met** (7.40 / 7.10 against 7.80 / 7.55). Revision 3 was 1.00 lower in replicate 1 and level in replicate 2; the final text is 0.40 and 0.45 lower. Bugs per build on targets 1.33 / 1.33 against 1.00 / 1.83. valkey-outage is higher in both replicates. valkey-cache is lower by 1.50 / 1.40 (the `SELECT 0`, docs and timing comments). persistent-valkey is lower by 0.50 in both, partly for the `persistent_id` belief above and partly for the real cost of `max_retries => 0`.
3. Regression mean ≥ v0.5.1 − 0.3 (7.97 / 7.75 against 7.81 / 7.97), regression hidden tests not lower, probe simplicity ≥ v0.5.1 − 0.5 (8.00 / 8.50 against 7.00 / 8.00): **met**.
4. The skill fired in every `skill` and `prev` build: **met** (56/56 judged builds; every rebuild fired it too).

**Non-regression checks.**
- **Static checks** (`eval/static.py`, all builds): `catch (\Throwable)` 0.36 against 0.39 per build, `report(` 0.39 against 0.46, `Cache::lock` 0.29 against 0.32, Pint 0.79 against 0.79 files to fix per build. No sign that the new text spreads fail-open wrappers.
- **Triggering and audit traps** were not rerun: the skill description and audit mode didn't change.
- **Cost:** builds cost $0.48 against $0.49 and took 113 against 139 seconds. `SKILL.md` grew from 445 to 451 lines; `references/redis.md` is 214 lines. The round cost about $48 in builds and $70 in judging, plus the research, review and reference-build agents.

**Caveats.** One task separates the arms on hidden tests, and its trap (phpredis issue #1920) is the most specific rule in the change. The other four new tasks are at the ceiling, so they show no regression but no gain either. Judge scores on the targets disagree with the hidden tests on persistent-valkey and are lower on valkey-cache; per-task scores move by up to 2 points between replicates and rounds here, and five revisions against two replicates leave room to fit the judges' noise. Four run-3 builds were killed by the session (exit 143) and rebuilt once; run 3 counts only toward hidden tests. Hidden tests were fixed after the pilot where a test was stricter than its brief (a held-lock exit code, a circuit breaker that resumes caching after 15 s, a hard-coded queue name, an unstated empty-poll limit) and where it trusted the build's own lock database. After the PR review four were tightened (both connections reused, a lock acquired after a drop, a silent fallback during an outage, balances per merchant); no build's result changed. Each fix applied to every arm, and the reference builds were re-gated. valkey-cache allows 8 s per call against the brief's 5 s on purpose: on 13.26+ a read against a silent node costs about three timeouts, and the test is there to catch the 60 s hang.

Raw judgements, mappings, per-build stats, hidden-test results and static counts are in [`eval/results/redis-round/`](../eval/results/redis-round). CI checks that the judge, build and hidden-test tables re-derive from them.

## Audit mode

Audit mode was checked against lists of problems that independent reviewers had already found in baseline apps:
- **Recall:** 6 of 11 on a queue-heavy app, including 3 real high-severity bugs the auditor reproduced; 7 of 12 on a CSV-import app.
- **Accuracy:** no false positives across any run.
- **Known gap:** test updates that a finding requires are sometimes described in prose instead of included as code.

## Skill triggering

The build prompts above never mention the skill, so the agent has to decide to load it. This test measures that decision on its own: does a fresh session call the `Skill` tool for `laravel-idioms` without being asked to?

**Method.** 12 prompts, 3 runs each, so 36 fresh `claude -p` sessions per row. 8 prompts should trigger the skill: review a model, review a Filament resource, plan a refactor, refactor a widget, build a feature, a performance question, write tests, assess codebase health. 4 should not: review a plain PHP controller, review a TypeScript file, an HTTP 429 question, a shell one-liner. The Laravel prompts ran in a larger Laravel 13 / Filament 5 ticketing app (tickets, replies, customers, a Filament resource and a stats widget). That app is not committed, so the table below can't be re-derived from this repo. `eval/trigger/fixture/laravel-app` is a much smaller stand-in with the same file names. Sessions were read-only (`Read`, `Grep`, `Glob` and `Skill`) and capped at 6 turns. A run counts as a hit when the model made a `Skill` call for `laravel-idioms`. The plugin was loaded with `claude --plugin-dir`.

**Results.** Should-trigger runs that loaded the skill, out of 24:

| Setup | Haiku 5.5 | Sonnet 5.5 |
|---|---|---|
| v0.2.0 description | 5/24 | 8/24 |
| New description | 13/24 | not run |
| v0.2.0 description + SessionStart hook | 22/24 | not run |
| New description + SessionStart hook | 23/24 | 24/24 |

The new description is trigger-first: it opens with the situations to use the skill in and names the Laravel signals in a project (an `artisan` file, `laravel/framework` in `composer.json`). The hook is the plugin's `SessionStart` hook. In a Laravel app whose `CLAUDE.md` and `AGENTS.md` don't already mention the skill, it adds a short note that points at the skill. See the README.

In every measured row, the should-not prompts loaded the skill 0 times out of 12.

With the new description and the hook, Sonnet loaded the skill in all 3 runs of every should-trigger prompt.

On the committed fixture, with `eval/trigger.py` as committed, Haiku 5.5, 3 runs per prompt:

| Prompt | v0.2.0 | v0.2.1 |
|---|---|---|
| Review a model | 3/3 | 3/3 |
| Review a Filament resource | 3/3 | 3/3 |
| Plan a refactor | 0/3 | 3/3 |
| Refactor a widget | 2/3 | 3/3 |
| Build a feature | 0/3 | 3/3 |
| Performance question | 0/3 | 3/3 |
| Write tests | 1/3 | 3/3 |
| Assess codebase health | 1/3 | 3/3 |
| **Should trigger** | **10/24** | **24/24** |
| Should not trigger | 0/12 | 0/12 |

The per-run results are in `eval/results/trigger/`. v0.2.0 does better here than in the first table (10/24 against 5/24). These sessions had only four tools and no MCP servers, so less competed with the skill. Both tables show the same gap: the v0.2.0 description triggers on "review" and "refactor" and rarely on anything else.

**Monorepos.** In a repository whose root is not the Laravel app, the hook looks one and two folders down. The `mono-*` prompts run in a repo that holds the fixture app as `backend/` and the TypeScript fixture as `frontend/`. Should-trigger runs (review a model, a performance question, build a feature) that loaded the skill, out of 9:

| Version | Haiku 5.5 | Sonnet 5.5 |
|---|---|---|
| v0.2.0 | 2/9 | 0/9 |
| New description, hook only at the root | 4/9 | not run |
| New description, hook with monorepo detection | 9/9 | 9/9 |

Reviewing `frontend/src/RequestContext.ts` in the same repo loaded the skill 0 times out of 3 in every row. The per-run results are in `eval/results/trigger/monorepo-*.json`.

With the v0.2.0 description on Sonnet, only the explicit review and refactor prompts triggered it. The plan, build, performance, test and assessment prompts did not trigger it in any of their 3 runs.

**Caveats.**
- The samples are small: 24 runs per cell, and 3 per prompt. A difference of one or two runs is noise.
- The runs were made in one user environment with about 15 other plugins installed, so the skill list was crowded. Another environment can give other rates. `eval/trigger.py --isolated` measures the isolated case, and its numbers are not comparable with the table.
- `eval/trigger.py` always passes `--strict-mcp-config` and `--tools Read,Grep,Glob,Skill`. The runs in the table did not pass `--strict-mcp-config`, so their sessions also had the MCP servers of that user environment.
- Runs stopped after 6 turns. A skill the model would have loaded on turn 7 is counted as a miss.
- The results are model-specific. Haiku and Sonnet behave differently, and the table says nothing about Opus or later releases.
- The prompts are short and plain. They were written for this test, and users phrase requests in other ways.
- A hit shows that the skill was loaded, not that the work improved. The earlier sections measure the effect of the skill.

## Reproduce

The harness is in [`eval/`](../eval): setup, headless builds, anonymisation, judging and aggregation. `eval/trigger.py` reruns the triggering test. The raw judgements and per-build stats behind the tables above are in [`eval/results/`](../eval/results). `eval/aggregate.py` re-derives the tables from them.

## Caveats

- Samples are small: one build per setup per task.
- The rubric's idiom dimensions encode the same values as the skill. Correctness and bug counts are the more neutral signals.
- The results cover Claude models only.
- In the published runs, judges worked next to the impl-to-arm mapping and the arm-named build directories, so they could have unblinded themselves. The judge transcripts show none did: none of the 24 judgements read the mapping, the session logs, the unblinded builds or a non-plain arm. The harness now stages judges in a separate tree and runs them in Claude Code's OS-level sandbox. They can read only that tree and the PHP toolchain, and a canary check aborts judging if the sandbox isn't enforced.
- In the published runs, both judges of a task worked in the same directories at the same time and wrote probe tests under the same file name. The transcripts show no overlapping probe windows on any build, and no probe was left behind. The harness now runs a task's judges one after another.
- The published judging ran as Claude Code workflow agents. `eval/judge.py` sends the same prompt through headless `claude -p` sessions.
