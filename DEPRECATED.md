# DEPRECATED — moved to `dgroch/skills`

The Conversion Intelligence Programme skill **no longer lives here.**

It has moved to the centralised skills repo:

> **https://github.com/dgroch/skills/tree/main/analytics/conversion-intelligence**

The current canonical version is on the `main` branch of that repo.
This repo is preserved as the historical home (commit `dccbe40` is the
last meaningful one), but **all future changes, issues, and PRs should
go to the new location.**

## How to migrate a local clone

```bash
# 1. Remove this repo from your local checkout
cd /path/to/my-conversion-rate-optimiser
git remote remove origin
rm -rf .git

# 2. Pull the canonical version from dgroch/skills
git clone https://github.com/dgroch/skills.git
# The skill lives at: analytics/conversion-intelligence/
```

If you had a local `config/.env` with real secrets, **do not commit it
back to the new repo** — the new package's `.gitignore` already
excludes `runtime/config/.env`. Copy it across manually if you need it.

## Why

The skill was originally published as a standalone repo, but that made
it invisible to the agent layer (Hermes / Paperclip) that discovers
skills by listing the central skills repo. Consolidating into
`dgroch/skills` means the CRO loop is reachable from any agent
session, alongside the other Fig & Bloom skills.

## What to do with this repo

- **Read-only from here on.** No new work.
- Optional cleanup: in GitHub repo settings, mark this repo as
  `archived` (visibility stays public; no further commits accepted).

Last meaningful commit: `dccbe40` — _Add Conversion Intelligence
Programme CRO skill._
