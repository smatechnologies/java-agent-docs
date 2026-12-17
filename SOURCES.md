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

- 2026-12-17: none. `master` is at the 21.0.0 tag; no unreleased commits.

## Delta history

Newest first. One entry per release documented: the release, its previous release, the pages
changed and the tickets behind them, and the tickets judged to have no doc impact.

*None yet.*

## Coverage

What the released product has that no page documents yet. Rewritten by each coverage check (weekly full check, or `--backfill`).

- **2026-12-17 at 21.0.0:** 44 items inventoried, 31 covered, 8 written this run, 5 still missing.
- Written: JAR operation (new page `operations/jar-files.md`), JAR job fields and file name patterns, JVM Arguments, Environment Variables, Alternate JVM (`operations/java-classes.md`), job return codes, agent log file name and location (`reference/machine-messages.md`), Embedded Java Runtime Engine (`installation/installation.md`).
- Still missing:
  - Data directory location (`SMACommon.ini` `[Output Settings]` `RootPathForOutputFiles`, set by the installer's output-files step) — `administration/configuration-file.md`
  - Trace log `AgentTrace_<yyyy-MM-dd>.<n>.log` (what writes to it is in the shared agent framework, not in this source) — `reference/machine-messages.md`
  - Windows service log (`<install dir>\Log`, prefix `service`) — `installation/installation.md`
  - FileMon utility installed with the agent (purpose not shown in source) — `installation/installation.md`
  - `JAVA_JVM_ARGS` and `JAVA_ENV_VARS` global property definitions (named in the 17.0.0 release notes; the agent strips the prefix, but the value format is set by Enterprise Manager) — `operations/java-classes.md`
- Not gaps: the `UseRootForData` startup argument (the service never passes it); the User and exit-condition job fields (the agent does not read them).

## Full-check history

Newest first. One line per weekly full check, even when nothing was wrong.

- 2026-12-17 at 21.0.0: 14 pages checked, 7 corrected.
