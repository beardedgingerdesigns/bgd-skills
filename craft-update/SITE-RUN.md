# Craft update: one site

The per-site unit of `/craft-update`. Run it alone, as a worker or in a single session. Inputs: the site's entry from the sites list (label, repo, doc location) and, if given, the target versions found by the driver.

**Rules for the whole run**

- Production is read-only until the owner says yes for this site.
- Secrets: read only by name. Never print, log, commit or paste a value. Pass database credentials through a temporary `600` options file that is deleted on exit.
- When the doc says a step needs a person (a dashboard button, `sudo` you lack), ask for that step and wait.
- Never submit a form on a live site. Rendering the form is the check.

## 1. Deployment document

1. Find the doc: `DEPLOYMENT.md` at the repo root. For a site with no repo, use the path the sites list gives.
2. **Missing or stale** (rules in `DEPLOYMENT-TEMPLATE.md`): write or update it before anything else. Sources: the repo's wiki and agent docs (`AGENTS.md`, `CLAUDE.md`), `.github/workflows/`, deploy scripts, `.ddev/`, `composer.json`, and read-only looks at the servers. Mark every fact you could not confirm as `unverified`. For a repo site, the doc ships in the update PR. For a no-repo site, write it at the listed path and name that path in the report.
3. **Read it fully.** Every later step follows it. If it contradicts what you find (a branch, a path, a version), believe what you find, correct the doc in the PR, and say so.

## 2. Plan the update

1. **Live version.** Read the installed version on production, read-only: the `'version' =>` line in `vendor/craftcms/cms/src/config/app.php`, or the database `info` table. Do not trust the lockfile or the wiki; production may have been updated by hand.
2. **Targets.** Core: the newest stable release in the site's major. Plugins: each installed package with a published advisory (`composer audit --locked`), plus same-major updates the core target requires. A plugin update with no security fix and no requirement is optional: take it only when it is a patch or minor release in the same major.
3. **Licences.** Run `php craft update/info` on production. `EXPIRED` marks a lapsed licence. Check Craft's own edition too. Apply the expired-licence rule from the skill: security fixes only, flagged for renewal.
4. **Breaking changes.** Grep `config/project` for any field handle the target release reserves. Check the PHP floor against each environment's PHP version in the doc.

## 3. Update and test locally

1. **Throwaway environment.** Create a new local environment with a unique name (for example a DDEV project `<label>-craftupd-<date>`, or a `php:<version>-cli` container). Match production's PHP minor. Load a fresh copy of the production database. Never reuse or restart a shared or long-running local environment.
2. **Targeted update** on a new branch from the doc's base branch:
   - `composer update craftcms/cms <the planned plugins> -W` (edit `composer.json` first where constraints are pinned exactly).
   - Read the lock diff. Report any major version Composer pulled in on its own (a transitive library going from 2.x to 3.x, for example).
   - If Composer refuses a package that the target Craft release pins, because of an advisory block, rerun once with `--no-blocking` and report the package and advisory.
3. **Test:** `php craft up --interactive=0` exits 0; `php craft project-config/diff` shows nothing pending; the front-end home page and a page using a form render styled; the CP login page loads; the doc's project checks pass. Record the migrations applied.
4. **Tear down** the throwaway environment and delete the local database copy.

## 4. PR and staging

1. Open the PR against the doc's base branch. Body: before → after versions, packages changed, forced majors, migrations, licence notes, and the doc change if any.
2. Merge it and deploy staging exactly as the doc's **Staging deploy** section says, carrying the change through every branch the **Branch flow** section names, so no branch falls behind.
3. Verify staging with the doc's **Verification** list.
4. **No staging** (production-only or no-repo sites): the local test from step 3 stands in for it; say so in the production ask.

## 5. Production gate

Stop and report:

- site, live version → target version;
- PR URL, staging result;
- the production plan from the doc, in one line;
- licence notes and anything you would want to know first.

Continue only on the owner's explicit yes for this site.

## 6. Production (after the yes)

1. **Drift check, read-only.** Compare live production with what the deploy will put there.
   - Git checkout on the server: `GIT_OPTIONAL_LOCKS=0 git status --porcelain`, plus `HEAD` against the deploy branch. Do not fetch.
   - No git, or files changed by hand: hash the deployable files (`templates`, `config`, `modules`, `web` minus uploads, `composer.json`, `composer.lock`) with `git hash-object --stdin-paths` (no `-w`) or `sha256sum`. Compare against the deploy branch's `git ls-tree -r` blob ids.
   - **Downgrade check:** if production's installed Craft or plugin versions are newer than the deploy branch's lock, the deploy would downgrade under a newer database. Stop.
   - Each difference is either listed in the doc's **Known drift** section, matched exactly to a commit, or unexplained. **Stop on any unexplained difference** and report it.
2. **Backup**, into a new mode-`700` folder on the server, named with the site and a UTC timestamp. Use the doc's commands. Without them:
   - Code: `tar -czpf` of the whole site folder, including `vendor/` and `.env`.
   - Database: `mysqldump --single-transaction --quick --routines --no-tablespaces`, gzipped, with credentials from `.env` through a temp options file. `pg_dump` for Postgres.
   - Prove both: `gzip -t`, the dump ends with `Dump completed`, and the tar lists `.env` and `vendor/autoload.php`.
3. **Deploy** exactly as the doc's **Production deploy** section says. On the server, run `composer` and `craft` as the user that owns `vendor/`, so file ownership stays the same. Hand uploads send only changed files (`rsync -c`, with the doc's excludes) and never touch `.env`, `storage/`, uploads or the licence key.
4. **Verify.** All of these must pass:
   - installed Craft version reads the target;
   - every home page returns 200 and renders styled (screenshot it);
   - the CP login page loads;
   - an anonymous GraphQL query is refused (`POST /actions/graphql/api` with no token returns 400);
   - a page with a form renders the form;
   - no new errors in the web log after the deploy, apart from 503s during the migration window and your own probes;
   - `php craft clear-caches/all` has run, plus any page cache the doc names.
5. **On failure, restore**: put the code backup back, load the database dump, clear caches, and verify again. Report what failed and what was restored.

## 7. Report

One block per site:

- before → after versions, PR URL, staging result, production result;
- backup location and its restore command;
- licences to renew;
- drift found, and whether the doc needs a change in a follow-up PR;
- decisions needed from the owner.
