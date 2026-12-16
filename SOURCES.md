# Sources

The source repository these docs are written from, and the releases they have been checked
against. The Classic docs refresh in smatechnologies/landing-page (`automation/run-refresh.sh`)
reads this file, and the refresh (`automation/refresh-prompt.md` there) writes it. Nothing here is
published: the site mirrors `docs/`, `static/` and `sidebars.js` only.

## Source repository

- **Product:** Java Agent
- **Source:** a copy of `Agent-Java`'s released code (its master branch), kept by hand because the repository is in Azure DevOps. Each new copy is recorded and tagged with the version it declares
- **Integration branch:** `master`. Code there is not documented until a release contains it.
- **A release is** a tag matching `^[0-9]+\.[0-9]+\.[0-9]+(\.[0-9]+)?$`.
- **Clone:** the automation's own, at `~/src/classic-sources/Agent-Java` unless `REFRESH_SOURCE`
  says otherwise. Cloned without a checkout and never written to. Never a developer's working clone.

## Release ledger

Every release listed here has been handled: documented by the refresh, or already covered by the
docs when the automation was installed. A release in the source that is **not** listed is a new
release, and the next run documents it. The refresh adds each version it documents, newest first.
**Never remove one**: the run would document that release again.

<!-- release-ledger:start -->
21.0.0
<!-- release-ledger:end -->

## Baseline (2026-12-16)

The automation was installed on 2026-12-16. The newest release in the release notes is **21.0.0**. Releases up to it are in the ledger.

Nothing released is missing from the release notes.

The pages were **not** re-verified against the latest release at install; the first weekly full
check does that.

**Setup note:** Source is in Azure DevOps. Roy copies its master branch (the released code) into the GitHub folder as Agent-Java; each run records a new copy and tags it with the version in its variables.yml. Refresh the copy after each release (weekly reminder).

## Upcoming on `master`

Rewritten by each weekly full check: doc-impacting changes on `master` that no release
contains yet. Early warning for writers, not documentation.

*None recorded yet.*

## Delta history

Newest first. One entry per release documented: the release, its previous release, the pages
changed and the tickets behind them, and the tickets judged to have no doc impact.

*None yet.*

## Coverage

What the released product has that no page documents yet. Rewritten by each coverage check (weekly full check, or `--backfill`).

_No coverage check has run yet._

## Full-check history

Newest first. One line per weekly full check, even when nothing was wrong.

*None yet.*
