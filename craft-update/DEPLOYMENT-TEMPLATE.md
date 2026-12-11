# Deployment document contract

Every site keeps one deployment document. `/craft-update` reads nothing else about how a site is hosted or deployed.

**Name and place:** `DEPLOYMENT.md` at the repo root. It sits beside `README.md`, where people and agents both look first, and it does not depend on a wiki, a tool or an agent's config file. A site with no repo keeps the same document at the path its sites-list entry gives.

**Fixed headings:** use the `##` headings below, spelled exactly as shown and in this order. Write `none` under a heading that does not apply; never delete one.

**Secrets:** names only (`CRAFT_DB_PASSWORD`, `DEPLOY_SSH_KEY`). Never a value.

**Stale** means any of these:

- `Last reviewed` is more than 6 months old;
- a deploy workflow, deploy script, `.ddev/` config or `composer.json` platform setting changed after `Last reviewed`;
- the document disagrees with what you find.

Fix a stale document before updating the site.

---

```markdown
# Deployment

Last reviewed: YYYY-MM-DD

## Environments

| Environment | URLs | Server or platform | Path on server | Deploys from |
|---|---|---|---|---|
| local | https://site.ddev.site | DDEV | n/a | any branch |
| staging | https://staging.example.com | <host or platform> | /srv/site/staging | `develop` |
| production | https://www.example.com | <host or platform> | /srv/site/production | `main` |

Craft root in the repo: `.` (or the subfolder holding `composer.json` and `craft`).
Craft major: 5. PHP per environment: local 8.4, staging 8.4, production 8.4. Database: MySQL 8.0.
Commands on the server run as: <user that owns vendor/>.

## Hosting type

One of: `git-deploy workflow` | `platform bundle` | `hand upload` | `production-only (no git)`.
One sentence on how code reaches production.

## Branch flow

Which branch takes the update PR, how it moves to the staging and production branches, and any branches that must receive it too so they never fall behind.

## Local build and test

How to build a throwaway copy: environment, PHP version, how to load a production database copy, and the project's checks (tests, lint, build).

## Staging deploy

Exact steps or the workflow that runs, what triggers it, and how long it takes. `none` if there is no staging.

## Production deploy

Exact steps: the workflow and its inputs (dry run first, if it has one), or the upload commands with their excludes, or the platform's dashboard steps. Who presses the button.

## Backup and restore

Commands that back up code and database before a deploy, where the backups go, and the exact restore commands. Note anything a restore needs (`sudo`, file owners).

## Verification

- Home pages that must return 200 and render styled: <URLs>
- CP login: <URL>
- GraphQL endpoint (anonymous must be refused): <URL>
- A page with a form: <URL>
- Logs to read after a deploy: <paths>
- Caches to clear: `php craft clear-caches/all` plus <page cache, CDN>

## Licences

Craft edition and each paid plugin, where licence status is checked, and renewal status as of a date.

## Known drift

Every known difference between production and git: the file, since when, and why. `none` if production matches git.

## Secrets

Names of the environment variables and CI secrets a deploy needs, and where each is kept. Never the values.
```
