# laravel-idioms

An agent skill that makes AI coding agents write Laravel the way the framework, its docs and well-maintained packages do. It covers thin controllers, Form Requests for every input, policies, API authentication and JSON errors, collections instead of accumulator loops, Eloquent `casts()`/scopes/attributes, N+1 prevention, migrations, race conditions and locking, queued jobs and workers, Redis and Valkey connections (TLS, ACL users, timeouts, persistent connections, outages), the scheduler, Artisan commands, file uploads and CSV imports, outbound HTTP calls, inbound webhooks, a security baseline (sort allow-lists, raw SQL bindings, LIKE escaping, typed `exists` rules, pinned hosts for mailed links, safe Markdown), events, notifications and mail, caching, Blade components, Livewire, the server side of Inertia, Filament 5, error reporting and logging, dates and money, the Spatie packages that change the idiom (permission, query-builder, data, model-states, medialibrary), Pest 5, and the current Laravel 11–13 app structure. It ends every change with a mandatory self-check list.

It also has an **audit mode**. Ask the agent to "audit this Laravel codebase" and it maps the app and hunts for real bugs as well as idiom problems. It verifies its suggested fixes by applying them to a scratch copy and running the test suite, and then writes a self-contained HTML refactor report.

It works on its own, and it works alongside [Laravel Boost](https://github.com/laravel/boost). With Boost, the package adds a guideline so the agent loads this skill together with Boost's `laravel-best-practices`. Claude Code users without Boost can [install it as a plugin](#claude-code-plugin).

## Install

### With Laravel Boost (recommended)

```bash
composer require alfhen/laravel-idioms --dev
php artisan boost:install
```

Boost's third-party guidelines are opt-in. When `boost:install` asks *"Which third-party AI guidelines/skills would you like to install?"*, select `alfhen/laravel-idioms`. For non-interactive installs, add the package to `boost.json` first:

```json
{
    "packages": ["alfhen/laravel-idioms"],
    "skills": ["laravel-idioms", "...your other skills"]
}
```

This installs the skill for every agent Boost manages. It also merges a short guideline into Boost's generated `CLAUDE.md`/`AGENTS.md` that tells the agent to activate `laravel-idioms` alongside `laravel-best-practices`. Without that guideline, the agent usually picks Boost's skill and ignores this one.

### Skill only, via Boost

```bash
php artisan boost:add-skill alfhen/laravel-idioms
```

This installs the skill but not the guideline, so in a Boost project the agent may not activate it reliably. Prefer the Composer route.

### Claude Code plugin

For Claude Code without Boost, install the repo as a plugin. In a Claude Code session:

```
/plugin install laravel-idioms --marketplace alfhen/laravel-idioms
```

Claude Code asks you to confirm the new marketplace, then opens the plugin's details so you can choose a scope. From a terminal, the same install is:

```bash
claude plugin install laravel-idioms --marketplace alfhen/laravel-idioms
```

On older versions of Claude Code, add the marketplace first and then install:

```
/plugin marketplace add alfhen/laravel-idioms
/plugin install laravel-idioms@alfhen
```

The skill loads as `laravel-idioms:laravel-idioms`. If you copied the folder into `~/.claude/skills/laravel-idioms` before, remove that copy. Otherwise both load.

**For a whole team**, run these once in the project and commit the `.claude/settings.json` they write. Teammates get the plugin when they trust the folder.

```bash
claude plugin marketplace add alfhen/laravel-idioms --scope project
claude plugin install laravel-idioms@alfhen --scope project
```

**The `SessionStart` hook.** The plugin adds a short note at the start of each session in a Laravel app. The note says to use this skill when you review, plan, build, refactor, debug or test the code, even if your request never says "Laravel". Without it, the agent often skips the skill unless you ask for a review or a refactor ([measurements](docs/evaluation.md#skill-triggering)).

- The note is added when the project has an `artisan` file and `laravel/framework` in `composer.json`.
- In a repository whose root isn't a Laravel app, the hook looks one and two folders down, for example `backend/` or `apps/api/`, skipping `vendor/` and `node_modules/`. The note then names the apps it found.
- It skips any app whose `CLAUDE.md` or `AGENTS.md` already mentions `laravel-idioms`. Boost puts that mention there when the project requires this package. A Boost project without the package does get the note.
- Anywhere else the hook prints nothing.
- On Windows the hook needs Git Bash. Without it, Claude Code shows a hook error at session start, and the skill still works.
- To turn the hook off, disable the plugin, or set `"disableAllHooks": true` in your settings. That setting also turns off every other hook and any custom status line. A change takes effect in a new session or after `/reload-plugins`.

**Updating.** Auto-update is off by default for third-party marketplaces. A new version is published when a release bumps `version` in `.claude-plugin/plugin.json` on `main`; a tag alone publishes nothing. To update, run these in a terminal, then restart Claude Code or run `/reload-plugins`:

```bash
claude plugin marketplace update alfhen
claude plugin update laravel-idioms@alfhen
```

To remove it, run `claude plugin uninstall laravel-idioms@alfhen`. For a team install, add `--scope project` and commit the changed `.claude/settings.json`.

Projects that use Boost should keep the Composer route above. The plugin installs the skill but not the guideline in `resources/boost/guidelines/core.md`, and Boost already copies the skill into `.claude/skills/`, so adding the plugin would load it twice.

### Copy the folder (Claude Code)

If you can't use plugins, copy `resources/boost/skills/laravel-idioms` into your project's `.claude/skills/` directory, or into `~/.claude/skills/` to use it in every project.

## What's inside

```
.claude-plugin/
├── plugin.json                         # Claude Code plugin manifest
└── marketplace.json                    # makes this repo its own marketplace
hooks/
├── hooks.json                          # plugin SessionStart hook
└── laravel-context.sh                  # adds the skill pointer in Laravel apps that lack it
resources/boost/
├── guidelines/core.md                  # merged into Boost's CLAUDE.md/AGENTS.md
└── skills/laravel-idioms/
    ├── SKILL.md                        # core rules + "Before you finish" checklist
    ├── references/                     # loaded on demand
    │   ├── http-layer.md  eloquent.md  migrations.md  concurrency.md
    │   ├── collections-and-helpers.md  architecture-and-testing.md
    │   ├── queues-and-workers.md  scheduling.md  console-commands.md
    │   ├── files-and-uploads.md  http-client.md  events-and-notifications.md
    │   ├── webhooks.md  security.md  observability.md  dates-and-money.md
    │   ├── caching.md  redis.md  blade.md  livewire.md  inertia.md  filament.md
    │   ├── pest.md  modern-laravel.md  style.md  packages.md
    │   └── audit-mode.md
    └── assets/audit-report-template.html
```

The skill targets **Laravel 11–13, Pest 4–5 and Filament 5**. It recommends upgrading Laravel 11, which no longer gets security fixes. It checks the installed versions in `composer.lock` and follows the project's existing conventions before applying its own defaults.

## Does it help?

It was measured with blind A/B tests. Claude Sonnet built the same features in fresh Laravel 13 apps with and without the skill, and Claude Opus judges scored the anonymised results. Every build passed its own tests.

| Setup | Mean judge score (1–10) |
|---|---|
| Laravel Boost only | 5.82 |
| This skill only | 7.10 |
| Boost + this package (guideline + skill) | **7.27** |

This is a small sample: 6 tasks, one build per setup, two judges each.

Later rounds compare each change with the skill on `main` just before it (for the second round, that already includes the first). Their new tasks also have hidden behavioural tests that the builder never sees, and two independent judge replicates score the builds:

| Round | Key check, new vs `main` before | Mean judge score, new vs `main` before (two replicates) |
|---|---|---|
| Queues, scheduler, Artisan commands | 119/120 vs 116/120 | 7.78 / 7.79 vs 7.27 / 6.95 |
| Races, API auth, uploads, migrations, HTTP, events | API guest gets a JSON 401: 23/23 vs 3/23 | 7.92 / 7.96 vs 7.64 / 7.65 |
| Webhooks, security, Livewire, Inertia, errors and logging, dates and money | Pre-registered misses on fresh builds: 0/21 vs 7/21 (15/21 on the builds they were read from; the new text was written knowing the list) | 8.30 / 8.28 vs 7.51 / 7.25 |
| Spatie packages, trust boundaries (typed `exists`, validated uploads, tiebreakers, pinned hosts, Markdown) | Pre-registered misses on target tasks: 4/21 vs 11/21 (the draft, written before the list: 7/21); two holdouts worse by one build each | 8.08 / 7.95 vs 7.91 / 7.47 |
| Redis and Valkey connections (TLS, ACL, timeouts, persistent connections, outages) | Hidden tests against a real TLS Valkey: 181/181 vs 169/181; persistent connections keep locks in their database in 3/3 builds vs 0/3 | 7.63 / 7.58 vs 7.60 / 7.66 (targets: 6.47 / 7.08 vs 7.47 / 7.08) |

In every round the tasks held back from revising the skill improved too, and the mean score on the earlier tasks held or rose (in the Redis round it dipped by 0.22 in one replicate, inside the 0.3 bar). In the Redis round the judges scored the target tasks lower in one replicate, including persistent-valkey, where every older build loses locks in the hidden tests; see the round's section. Single tasks move by up to about 3.5 points between replicates, so a task can still score lower in one replicate. In the latest round the probe and four regression tasks (blog-crud, orders-api, shipment-sync, stock-csv-import) scored lower in both, while the regression mean held level. The rubric also reflects the conventions the skill teaches. See [docs/evaluation.md](docs/evaluation.md) for the method, all rounds and the caveats. The harness and raw results are in [`eval/`](eval), so you can rerun it against your own tasks.

## Credits

The rules were distilled from reading the source and documentation of [laravel/framework](https://github.com/laravel/framework), [laravel/docs](https://github.com/laravel/docs), [laravel.io](https://github.com/laravelio/laravel.io), [Spatie's Laravel & PHP guidelines](https://spatie.be/guidelines/laravel-php) and packages, [Pest](https://github.com/pestphp/pest), [Filament](https://github.com/filamentphp/filament) and [Horizon](https://github.com/laravel/horizon). The rules are paraphrased; evidence paths in the reference files point to those repositories. Not affiliated with Laravel or Spatie.

## License

MIT
