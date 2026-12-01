# Patch Dash

A dashboard for the patch, fronted by a Google Apps Script proxy.
`handover.md` and `SETUP.md` are the detail; these are the traps.

## Pushing is NOT deploying — this project's worst time-waster

`clasp push` updates the script's HEAD. The live web app serves a **pinned
deployment**, which does not move. The repo's history includes `Code.gs`
committed but never deployed, leaving production several versions behind with
none of the new routes, while everything on disk looked correct.

Before debugging any proxy behaviour, **verify what is actually live**:

```bash
clasp list-versions        # highest version number
clasp list-deployments     # which version production points at
```

`clasp pull` fetches HEAD, **not** the pinned deployment, so matching content
after a pull proves nothing. Pull into a temp dir if you want to compare.

## clasp is installed and already authenticated

v3.4.1 under nvm, as **charliefayers@gmail.com**, which owns the Apps Script
project. Credentials are `~/.clasprc.json`, mode 600 — never read, print or
copy that file. `apps-script/.clasp.json` is already v3 format, so the v2-era
syntax in older notes is not needed.

## Line endings

This clone came from a Windows machine where `core.autocrlf=true`. That
setting did not come with it, so git once read all 8 CRLF files as fully
rewritten — a 720-line diff that was purely line endings. Fixed on 11 Sep 2026
by setting `core.autocrlf input` on this clone (local config, nothing
committed). If you see a diff that is suspiciously whole-file, check that
before believing it.

## The site

Public GitHub Pages at **https://dusky-nembrotha.github.io/Patch-Dash/**, from
the public `Patch-Dash` repo. Everything committed here is world-readable.
