---
name: craft-update
description: Update every maintained Craft CMS site in a list — security patch, test, PR, staging — and ask before each production deploy.
disable-model-invocation: true
argument-hint: "[sites-file] [site-label ...]"
---

# /craft-update

Patch every Craft 4 and Craft 5 site you maintain: write or refresh each repo's `DEPLOYMENT.md`, update Craft and the plugins that need it, test in a throwaway copy, open a PR, deploy staging, then ask the owner before each production deploy.

Everything site-specific comes from two places, never from this skill:

- **The sites list**, a private file (format: [sites.example.md](sites.example.md)).
- **Each site's deployment document**, `DEPLOYMENT.md` at the repo root (contract: [DEPLOYMENT-TEMPLATE.md](DEPLOYMENT-TEMPLATE.md)).

## Authority

- **Without asking:** read, update locally, test, open and merge the update PR, and deploy staging as the site's `DEPLOYMENT.md` describes.
- **Ask first, per site:** production. Get an explicit yes from the owner for that site. One yes covers one site.
- **Expired paid licence** (a plugin or Craft's own edition): take its update only when the update fixes a security advisory. That runs as a trial until renewal, so flag the licence for renewal. Hold that package's other updates.

## Steps

1. **Load the list.** Path, first match wins: the first argument when it names a file; `$CRAFT_UPDATE_SITES`; `~/.config/craft-update/sites.md`. Any remaining arguments are site labels: run only those. If no list exists, stop and print the format from `sites.example.md` and the path to create it at.
2. **Find the targets once.** For each Craft major in play (4, 5), find the open advisories and the newest stable release in that major. Sources: `gh api repos/craftcms/cms/security-advisories` and `gh api repos/craftcms/cms/releases`. Read that release's notes for changes that can break a deploy (reserved handles, removed config, PHP floor). Pass these targets to every site run. A site run re-checks them if it starts on a later day.
3. **Run each site.** The per-site unit is [SITE-RUN.md](SITE-RUN.md). It is self-contained: hand a worker the file, the site's list entry and the targets from step 2.
   - **If you can delegate** (an orchestrator with worker sessions, a terminal multiplexer with agent panes, or subagents), start one worker per site, in parallel.
   - **If you cannot delegate**, run the sites one at a time in this session.
   - **Sites that share a production server** run their server-side steps (backup, composer, `craft up`) one at a time, so one small server is never running two at once.
   - **The production yes always comes from the owner.** A worker stops at its production gate and reports. Collect those asks and put them to the owner together, one line per site. Send each yes back to the worker for that site only.
4. **Report.** End with one table, one row per site in the list, including skipped and failed sites:

   | Site | Before → after | PR | Staging | Production | Licences to renew | Decisions needed |
   |---|---|---|---|---|---|---|

   Write every PR as its full URL. "Production" is one of: deployed and verified, waiting for yes, restored after failure, not run (why).

Done when every site in the run has a row and every waiting production ask has reached the owner.
