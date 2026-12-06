# Reusable Workflows

Reusable GitHub Actions workflows for Laravel application CI. Five workflows: Pest tests, Pest type coverage, Pint styling, Larastan static analysis, and Dependabot auto-merge. Callers are tiny one-file wrappers, so every application you maintain updates in one place.

## Table of Contents

- [Getting Started](#getting-started)
- [Self-Hosted Runners](#self-hosted-runners)
- [Tests](#tests)
- [Type Coverage](#type-coverage)
- [Code Styling](#code-styling)
- [Code Analysis](#code-analysis)
- [Auto Merge](#auto-merge)
- [Support This Project](#support-this-project)
- [Contributing & Security](#contributing--security)
- [License](#license)

## Getting Started

Each workflow lives in this repo. You call it from your own repo with a small wrapper file under `.github/workflows/`. The wrapper passes inputs and secrets; the reusable workflow runs the actual job.

If your `composer.json` pulls private Git packages, create a `KEYMASTER_TOKEN` secret on the consuming repo with a PAT that has `repo` scope. You can rename the secret in your wrapper; the examples below use `KEYMASTER_TOKEN` to match my own setup.

### Shared defaults

The test, type coverage, code analysis, and code styling workflows all share a few opinionated defaults worth knowing about:

- **WIP commits skip CI.** If the commit message contains `wip`, the job exits before doing any work. Good for checkpoint commits you don't want burning CI minutes.
- **New commits cancel old runs.** A `concurrency` group keyed on workflow name and ref cancels any in-progress run when a new push arrives. This applies to pushes and pull requests equally, so rapid-fire commits only execute the final run. Branches are isolated from each other (different ref, different group). The test workflow also adds the PHPUnit config to its group, so one caller can run two suites side by side (say `phpunit.ci.xml` and `phpunit.browser.ci.xml`) without one cancelling the other.
- **Least-privilege permissions.** Tests, type coverage, and code analysis request `contents: read`. Code styling and auto merge request `contents: write` because they push commits or merge PRs.

## Self-Hosted Runners

Every workflow accepts a `runner` input. The default is `ubuntu-latest`; pass your own label to run on your own hardware:

```yml
with:
  runner: 'my-runner-label'
```

### One runner per machine: nothing to do

A single runner instance behaves like a GitHub-hosted machine, minus the teardown. The workflows already handle the usual self-hosted quirks: `COMPOSER_ALLOW_SUPERUSER` is set for runners that run as root, and the database bootstrap is idempotent, so leftover databases from earlier runs don't break the next one.

### Several runner instances on one machine: isolate them

`shivammathur/setup-php` downloads Composer onto `/usr/local/bin/composer` on every job, installs global tools like Pint into `$HOME/.composer`, and symlinks into the tool cache. Those are all machine-wide paths. Run two or more runner instances on the same host and concurrent jobs overwrite each other mid-run. The failures look random and never point at the real cause:

- `PHP Fatal error: Class "..." not found in phar:///usr/local/bin/composer/...` (one job rewrote the phar while another was executing it)
- `/usr/bin/env: bad interpreter: Text file busy`
- `Unable to find Composer at '.../setup-php/tools/composer'`

The fix is three environment variables in each runner instance's `.env` file (the file next to `run.sh` in the runner directory, injected into every job). setup-php honors `SETUP_PHP_TOOLS_DIR` and `SETUP_PHP_TOOL_CACHE_DIR`, and a per-instance `HOME` separates the Composer home, npm cache, and Playwright browsers:

```
HOME=/opt/runner-homes/runner-1
SETUP_PHP_TOOLS_DIR=/opt/runner-homes/runner-1/tools
SETUP_PHP_TOOL_CACHE_DIR=/opt/runner-homes/runner-1/tool-cache
```

Give each instance its own directory, create the directories up front, and restart the runner services. Disk cost is small. Composer and Pint are a few megabytes per instance, and the per-instance caches warm up after one run each.

Two shared paths remain: the system PHP install (setup-php's per-job ini tweaks are identical and idempotent) and the Node tool cache, which is read-only once a version is cached. When you bump the PHP or Node version, let one job run alone first so the install isn't racing its siblings.

### A prepared machine: tell the tests workflow

On a machine you set up for CI, add `CI_PREPARED_RUNNER=1` to every runner instance's `.env`. The tests workflow then trusts what's installed instead of installing it per job:

- **PHP:** it uses the machine's PHP instead of setup-php, which on a self-hosted runner runs apt on every job and rewrites the shared `php.ini`. The job checks the PHP version and every extension it asks for, fails with a list of what's missing, and writes its ini values to a directory only that job reads (through `PHP_INI_SCAN_DIR`).
- **vendor/:** it stays in the workspace between runs instead of going through the cache service. It's rebuilt when `composer.json`, `composer.lock` or a composer-patches file changes, the same rule the cache key follows. Composer, npm and yarn keep their download caches in the runner's `HOME`.
- **Redis:** each job starts it on a free port and sets `REDIS_PORT`, so two jobs don't fight over 6379.
- **FFmpeg and Playwright:** the FFmpeg action is skipped, and Playwright installs browsers without `--with-deps`, so no job runs apt.

The machine needs PHP with every extension your jobs list (with `php-config`, from the `-dev` package), Composer on `PATH`, `ffmpeg` if a job sets `install_ffmpeg`, and Playwright's system libraries (`npx playwright install-deps chromium`) if one installs Playwright. Set `PLAYWRIGHT_BROWSERS_PATH` in the `.env` too, so every runner instance shares one browser download.

## Tests

Runs [Pest](https://pestphp.com) with Node install + Vite build baked in, plus optional parallel sharding, Playwright browsers, a separate Python test job, FFmpeg, extra apt packages, Redis, and MySQL or PostgreSQL with one or more databases.

### Path

```
.github/workflows/tests.yml
```

### Example caller

```yml
name: Tests

on:
  push:
    paths:
      - '**.php'
      - 'composer.json'
      - 'composer.lock'
      - 'phpunit.xml'
      - 'phpunit.ci.xml'
      - '.github/workflows/tests.yml'
  workflow_dispatch:

jobs:
  tests:
    name: Tests
    uses: mozex/reusable-workflows/.github/workflows/tests.yml@main
    secrets:
      TOKEN: ${{ secrets.KEYMASTER_TOKEN }}
    with:
      php_version: '8.3'
      phpunit_config_file: 'phpunit.xml'
      node_package_manager: 'yarn'
```

### Inputs

| Input | Type | Default | Purpose |
|---|---|---|---|
| `runner` | string | `'ubuntu-latest'` | Runner label: a GitHub-hosted label or your own. See [Self-Hosted Runners](#self-hosted-runners). |
| `php_version` | string | `'8.3'` | PHP version for `shivammathur/setup-php`. |
| `php_extensions` | string | See below | Comma-separated extensions. Trim the list to cut setup time (drop `imagick` and `soap` if you don't use them). |
| `php_ini_values` | string | `''` | Comma-separated php.ini values, applied after the workflow's own. `opcache.enable_cli=0` turns its CLI OPcache back off. |
| `phpunit_config_file` | string | `'phpunit.xml'` | Path to the PHPUnit config. |
| `custom_commands` | string | `''` | Shell commands that run before Composer install. |
| `before_test_commands` | string | `''` | Shell commands that run right before Pest starts, after all other setup. Good spot for `php artisan migrate --force` or seeding. |
| `database_driver` | string | `'mysql'` | `mysql` or `pgsql` starts that service and creates databases. `sqlite` skips DB setup entirely (point your `.env` at sqlite). `none` also skips DB setup. |
| `databases` | string | `'testing'` | Comma-separated database names. Only used when `database_driver` is `mysql` or `pgsql`. |
| `reset_postgres_password` | boolean | `true` | Reset the postgres superuser password to `root` before creating databases. Needed on ephemeral GitHub-hosted runners; set `false` on a persistent self-hosted box whose postgres auth is already configured. |
| `enable_redis` | boolean | `false` | Start the runner's pre-installed Redis server. |
| `enable_sharding` | boolean | `false` | Run Pest across a matrix of parallel shards. |
| `shard_count` | number | `4` | Number of shards when sharding is on, from 2 to 20. Any other value fails the job. |
| `update_shards` | boolean | `false` | Run the whole suite with Pest's `--update-shards` and upload the `tests/.pest/shards.json` it writes as the artifact `shards-<phpunit_config_file>`. Needs `enable_sharding: false`. See [Time-balanced shards](#time-balanced-shards). |
| `shard_variable` | string | `''` | With `update_shards`, the repository variable to save the suite's shard count and timings to, using the `TOKEN` secret. See [Shard settings in a repository variable](#shard-settings-in-a-repository-variable). |
| `shard_reference_workflow` | string | `'checks.yml'` | With `shard_variable`, the workflow whose latest passing push run measures the suite for the shard count. |
| `shard_timings` | string | `''` | The `timings` field of that variable, which a sharded run balances by in place of a committed `tests/.pest/shards.json`. |
| `install_node_dependencies` | boolean | `true` | Run `yarn install` or `npm ci`. Set to `false` for rare apps without a `package.json`. |
| `build_node_assets` | boolean | `true` | Run `yarn build` or `npm run build`. Set to `false` for apps without a frontend build step. |
| `node_version` | string | `'24'` | Node.js version. A bare major uses the build the runner image ships; a full version like `'24.15'` is downloaded on every job, about 7s. |
| `node_package_manager` | string | `'yarn'` | `yarn` or `npm`. |
| `apt_packages` | string | `''` | Space-separated apt packages installed via `awalsh128/cache-apt-pkgs-action`. |
| `install_ffmpeg` | boolean | `false` | Install FFmpeg and FFprobe. |
| `install_playwright` | boolean | `false` | Install Playwright's headless Chromium shell plus OS deps, with cache. |
| `test_processes` | number | `0` | Parallel Pest processes. `0` leaves it to Pest, one per CPU core. |
| `timeout_minutes` | number | `30` | Job timeout in minutes. |

Default `php_extensions`: `dom, curl, libxml, mbstring, zip, pcntl, pdo, sqlite, pdo_sqlite, bcmath, soap, intl, gd, exif, iconv, imagick, fileinfo`.

Required secret: `TOKEN` if `composer.json` pulls private packages, and with `shard_variable`, where it must also be able to write repository variables (a classic token with `repo` scope, or a fine-grained one with Variables read and write).

### Behavior notes

- **Node install and Vite build run by default.** The workflow is designed for Laravel applications, which all have a `package.json` and a frontend build. If you have an edge-case app that doesn't need one of them, set `install_node_dependencies: false` or `build_node_assets: false`.
- **Playwright** installs only Chromium's headless shell (`--only-shell`), which is what Pest's browser plugin runs, and caches it by Playwright version at `~/.cache/ms-playwright`. The OS packages it needs install on every run, cache hit or not, because apt packages aren't cacheable.
- **Sharding** uses Pest's `--shard=X/Y` flag, one matrix job per shard.
- **`vendor` and `node_modules` are cached whole.** Composer's and npm's download caches still leave every package to unpack, about 20s and 15s on a large app. `vendor` is keyed on `composer.json`, `composer.lock` and any composer-patches files, and Composer still runs on a hit to regenerate the autoloader and run your scripts. `node_modules` is keyed on the runner label, the Node version, `package.json` and the lockfile, and Puppeteer's Chrome download (`~/.cache/puppeteer`) is cached with it. Self-hosted runners skip the `node_modules` cache and still run `npm ci`, because a restored `~/.cache/puppeteer` would land in the wrong home on a machine with several runner instances.
- **OPcache is on for the CLI**, JIT off. setup-php enables OPcache for the web SAPIs only, so test processes used to compile every file they loaded. Opt out with `php_ini_values: 'opcache.enable_cli=0'`.
- **The database skips durability work on GitHub-hosted runners.** MySQL keeps its data directory on tmpfs and turns off the binary log, the flush on every commit, the doublewrite buffer and performance_schema. PostgreSQL turns off `fsync`, `synchronous_commit` and `full_page_writes`. The data dies with the runner anyway. On a self-hosted runner the server's configuration is left untouched.
- **The database server starts first**, without waiting, and boots while PHP and the tools install.

### More examples

Parallel run across 8 shards:

```yml
with:
  enable_sharding: true
  shard_count: 8
```

### Time-balanced shards

With `tests/.pest/shards.json` committed, Pest splits `--shard` runs by how long each test class took instead of by file count, so no shard is left running long after the others. The file only comes from a passing whole-suite run with `--update-shards`, and Pest's docs suggest refreshing it from a scheduled workflow. `update_shards: true` is that run: it records the timings and uploads the file as an artifact, and a follow-up job in your workflow downloads and commits it.

```yml
name: Update Shards

on:
  workflow_dispatch:
  schedule:
    - cron: '0 3 * * 1'

jobs:
  tests:
    uses: mozex/reusable-workflows/.github/workflows/tests.yml@main
    with:
      update_shards: true

  commit:
    needs: tests
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
        with:
          name: shards-phpunit.xml
          path: tests/.pest
      - run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add tests/.pest/shards.json
          git diff --cached --quiet || git commit -m "Update test shard timings"
          git push
```

A push made with the default `GITHUB_TOKEN` doesn't trigger other workflows, so that commit doesn't start a test run of its own. If one project runs two suites through two calls (a main config and a browser config), each upload holds only its own suite's classes, and the file has to be the union of both: merge the two `timings` objects before committing.

### Shard settings in a repository variable

Instead of committing the file, a refresh run can save the timings to a repository variable, along with the shard count the suite calls for. Nothing is committed, and the test run reads both at no cost: variables are part of the run's context before any job starts.

```yml
# The refresh, run by hand when the suite has changed.
jobs:
  tests:
    uses: mozex/reusable-workflows/.github/workflows/tests.yml@main
    secrets:
      TOKEN: ${{ secrets.TOKEN_THAT_CAN_WRITE_VARIABLES }}
    with:
      update_shards: true
      shard_variable: 'SHARDS_TESTS'
```

```yml
# The test run.
with:
  enable_sharding: ${{ fromJSON(vars.SHARDS_TESTS || '{"count":1}').count > 1 }}
  shard_count: ${{ fromJSON(vars.SHARDS_TESTS || '{"count":1}').count }}
  shard_timings: ${{ fromJSON(vars.SHARDS_TESTS || '{"timings":""}').timings }}
```

- **The count** is the largest that keeps each shard's tests running for at least three times its setup (dependencies, database, asset build). Each added shard pays for its setup again and saves less waiting than the one before, so past that point it mostly buys setup. A suite under six times its setup runs on one machine.
- **The times behind the count** come from the latest passing push run of `shard_reference_workflow` (default `checks.yml`) on the same branch: the suite's test steps added up, and the median of what each of its jobs spent on everything else. Its jobs are found by the refresh job's caller name, so give the suite's job the same `name` in both workflows. Pest's timing mode runs noticeably slower than a normal run, so the refresh's own time is used only when there is no such run.
- **The refresh call must match the test run's** `runner`, `test_processes`, database and setup commands, since the count and timings only hold for the setup they were measured on.
- **The variable** holds `{"count", "tests_seconds", "setup_seconds", "timings"}`, with the timings gzipped and base64-encoded to stay well under GitHub's 48 KB limit. One variable per suite: two calls (a main and a browser config) each get their own, and need no merging.
- **Notices** say when to refresh: a sharded run whose saved timings are over 30 days old, and a one-machine run whose tests took six times its setup or more.
- Writing a variable needs a token with that permission; the default `GITHUB_TOKEN` can't.

Two MySQL databases (primary and secondary):

```yml
with:
  databases: 'testing,secondary'
```

PostgreSQL with Redis:

```yml
with:
  database_driver: 'pgsql'
  enable_redis: true
```

SQLite in memory instead of MySQL. Set `DB_CONNECTION=sqlite` and `DB_DATABASE=:memory:` in your `.env.example`:

```yml
with:
  database_driver: 'sqlite'
```

Leaner PHP extensions for faster setup:

```yml
with:
  php_extensions: 'dom, curl, libxml, mbstring, zip, pcntl, bcmath, intl, fileinfo, pdo_sqlite'
```

Skip the frontend build (e.g. API-only Laravel app):

```yml
with:
  build_node_assets: false
```

Skip Node entirely (rare; app without a `package.json`):

```yml
with:
  install_node_dependencies: false
  build_node_assets: false
```

Playwright browser tests:

```yml
with:
  install_playwright: true
```

Run migrations and seeders right before tests:

```yml
with:
  before_test_commands: |
    php artisan migrate --force
    php artisan db:seed --class=TestSeeder --force
```

A Python suite has its own workflow, `.github/workflows/python-tests.yml`, called as a separate job next to this one. A job that's never called doesn't show up in the run graph, which an input on this workflow couldn't avoid.

## Type Coverage

Runs [Pest's type coverage](https://pestphp.com/docs/type-coverage) check with an adjustable minimum threshold.

### Path

```
.github/workflows/type-coverage.yml
```

### Example caller

```yml
name: Type Coverage

on:
  push:
    paths:
      - '**.php'
      - 'composer.json'
      - 'composer.lock'
      - 'phpunit.xml'
      - 'phpunit.ci.xml'
      - '.github/workflows/type-coverage.yml'
  workflow_dispatch:

jobs:
  type-coverage:
    name: Type Coverage
    uses: mozex/reusable-workflows/.github/workflows/type-coverage.yml@main
    secrets:
      TOKEN: ${{ secrets.KEYMASTER_TOKEN }}
    with:
      php_version: '8.3'
      phpunit_config_file: 'phpunit.xml'
      min: 100
```

### Inputs

| Input | Type | Default | Purpose |
|---|---|---|---|
| `runner` | string | `'ubuntu-latest'` | Runner label: a GitHub-hosted label or your own. See [Self-Hosted Runners](#self-hosted-runners). |
| `php_version` | string | `'8.3'` | PHP version. |
| `phpunit_config_file` | string | `'phpunit.xml'` | PHPUnit config. If it's not `phpunit.xml`, it's copied to that name before the run. |
| `min` | number | `100` | Minimum type coverage percentage. The job fails below this. |
| `custom_commands` | string | `''` | Shell commands that run before Composer install. |
| `enable_sharding` | boolean | `false` | Split the coverage run across parallel shards. |
| `shard_count` | number | `4` | Shard count when sharding is on. |
| `timeout_minutes` | number | `10` | Job timeout in minutes. |

### More examples

Lower the threshold to 90%:

```yml
with:
  min: 90
```

Split across 4 shards:

```yml
with:
  enable_sharding: true
  shard_count: 4
```

## Code Styling

Runs [Laravel Pint](https://github.com/laravel/pint) and commits style fixes back to the branch. With `test_mode: true`, it only reports violations without committing, which is what you want on PRs from forks.

### Path

```
.github/workflows/code-styling.yml
```

### Example caller

```yml
name: Code Styling

on:
  push:
    paths:
      - '**.php'
      - 'pint.json'
      - '.github/workflows/code-styling.yml'
  workflow_dispatch:

jobs:
  code-styling:
    name: Code Styling
    uses: mozex/reusable-workflows/.github/workflows/code-styling.yml@main
    with:
      php_version: '8.3'
      message: 'Styling'
      test_mode: false
```

### Inputs

| Input | Type | Default | Purpose |
|---|---|---|---|
| `runner` | string | `'ubuntu-latest'` | Runner label: a GitHub-hosted label or your own. See [Self-Hosted Runners](#self-hosted-runners). |
| `php_version` | string | `'8.3'` | PHP version. |
| `message` | string | `'Styling'` | Commit message used when pushing auto-fixed changes. |
| `test_mode` | boolean | `false` | Runs `pint --test` without committing. Use for read-only checks on fork PRs. |
| `timeout_minutes` | number | `5` | Job timeout in minutes. |

## Code Analysis

Runs [Larastan](https://github.com/larastan/larastan) (PHPStan with Laravel rules) with `--memory-limit=-1` and the GitHub error format, so issues show up inline in the PR diff.

### Path

```
.github/workflows/code-analysis.yml
```

### Example caller

```yml
name: Code Analysis

on:
  push:
    paths:
      - '**.php'
      - 'phpstan.neon.dist'
      - '.github/workflows/code-analysis.yml'
  workflow_dispatch:

jobs:
  code-analysis:
    name: Code Analysis
    uses: mozex/reusable-workflows/.github/workflows/code-analysis.yml@main
    secrets:
      TOKEN: ${{ secrets.KEYMASTER_TOKEN }}
    with:
      php_version: '8.3'
      larastan_config_file: 'phpstan.neon.dist'
```

### Inputs

| Input | Type | Default | Purpose |
|---|---|---|---|
| `runner` | string | `'ubuntu-latest'` | Runner label: a GitHub-hosted label or your own. See [Self-Hosted Runners](#self-hosted-runners). |
| `php_version` | string | `'8.3'` | PHP version. |
| `larastan_config_file` | string | `'phpstan.neon.dist'` | Path to the PHPStan config. |
| `custom_commands` | string | `''` | Shell commands that run before Composer install. |
| `timeout_minutes` | number | `5` | Job timeout in minutes. |

Required secret: `TOKEN` if `composer.json` pulls private packages.

## Auto Merge

Automatically merges Dependabot pull requests for minor and patch version bumps once all required checks pass. Major updates stay manual so you can review breaking changes.

### Path

```
.github/workflows/auto-merge.yml
```

### Example caller

```yml
name: Auto Merge

on: pull_request_target

jobs:
  auto-merge:
    name: Auto Merge
    uses: mozex/reusable-workflows/.github/workflows/auto-merge.yml@main
    secrets:
      TOKEN: ${{ secrets.KEYMASTER_TOKEN }}
```

### Requirements

- A `TOKEN` secret holding a PAT (or GitHub App token) with `repo` and `pull-request` write access. The default `GITHUB_TOKEN` can't enable auto-merge on a PR opened by Dependabot.
- Auto-merge switched on under Settings → General → Pull Requests for the repo's default branch.

### Behavior notes

- The job only runs when the PR actor is `dependabot[bot]`.
- It uses `gh pr merge --auto --merge`, so the PR waits for required checks before the merge fires.
- Major version bumps from Dependabot are intentionally skipped. They need human review.

## Support This Project

I maintain this package along with [several other open-source PHP packages](https://mozex.dev/docs) used by thousands of developers every day.

If my packages save you time or help your business, consider supporting my work. Your support lets me keep these packages updated, respond to issues quickly, and ship new features.

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor_on_GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/mozex) [![Buy me a coffee](https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/mozex)

Business sponsors get logo placement in package READMEs. [**See sponsorship tiers →**](https://github.com/sponsors/mozex)

## Contributing & Security

- Development setup and PR guidelines: [CONTRIBUTING.md](CONTRIBUTING.md)
- Reporting security issues: [security policy](../../security/policy)

## License

The MIT License (MIT). See [LICENSE.md](LICENSE.md).
