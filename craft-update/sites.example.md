# Craft sites we maintain

Copy to `~/.config/craft-update/sites.md` (or point `$CRAFT_UPDATE_SITES` at it) and keep it out of every repo.

One row per live Craft 4 or Craft 5 site. List retired sites and Craft 3 or older under **Excluded** so nobody adds them back by mistake.

- **Label:** a short name, used in reports and as site arguments to `/craft-update`.
- **Repo:** a local path or a git URL. `none` for a site that lives only on its server.
- **Deployment doc:** `DEPLOYMENT.md` for a repo site. For a `none` site, the private path where its document lives (created on the first run).
- **Notes:** optional, for example "pre-launch, no production".

| Label | Repo | Deployment doc | Notes |
|---|---|---|---|
| acme | git@github.com:example-org/acme-site.git | DEPLOYMENT.md | |
| widgets | ~/code/widgets-site | DEPLOYMENT.md | pre-launch, no production yet |
| old-brochure | none | ~/.config/craft-update/docs/old-brochure.md | production only |

## Excluded

- legacy-site: Craft 3, end of life.
- retired-site: retired, no longer served.
