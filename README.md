# ECOSYSTEM-0661619230

The public account website for **ECOSYSTEM-0661619230** is available at
[ecosystem-0661619230.github.io](https://ecosystem-0661619230.github.io/).

The site presents public account status and ECO and GitHub contribution
information when available.

## Source and publishing

The Vite and React source project is maintained in the
[HYPERSCALE-ecosystem repository](https://github.com/simoouahbiGHALINOA/HYPERSCALE-ecosystem),
under `.submodule/ECOSYSTEM-0661619230.github.io`. This repository contains the
static files published by GitHub Pages from the root of its `main` branch.

To update the site or this README, make changes in the source project and run
the publisher from `C:\ECO-SYS-master`:

```powershell
.\scripts\publish-ecosystem-account-site.ps1 `
  -Execute `
  -MergeMode Fast `
  -CommitMessage 'docs: update account site' `
  -PrTitle 'docs: update account site' `
  -PrBody 'Update the account site and README. Validation: npm run build passed.'
```

The publisher builds the site, copies the generated files and this README into
the Pages repository, opens a pull request, and attempts a squash merge. It
then checks the Pages build and verifies the live site and its assets. It does
not create a commit when there are no changes.

ECOSYSTEM recommends learning all languages and starters.
