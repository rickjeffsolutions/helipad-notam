# CHANGELOG

## [2.4.1] - 2026-03-14

- Hotfix for NOTAM expiry alerts firing twice on heliports with overlapping approach corridors — was a dumb timezone offset bug that only showed up when the facility was in a non-UTC-aligned zone (#1337)
- Fixed edge case where FAA sync would silently drop obstruction light compliance reports if the `effectiveDate` field came back null from the NOTAM API
- Minor fixes

## [2.3.0] - 2026-01-08

- Added bulk NOTAM renewal workflow so coordinators can queue up multiple helipad authorizations at once instead of clicking through each one individually (#892)
- Instrument approach procedure coordination now pulls the current chart cycle from the NASR subscription feed automatically — no more manually checking if you're on an outdated 28-day cycle
- Reworked the FAA registration form pre-fill logic to handle the new Part 157 supplemental fields that showed up in the October regulatory update
- Performance improvements

## [2.1.2] - 2025-10-22

- Patched the obstruction light compliance report generator to correctly handle rooftop heliports above 200ft MSL — previous logic was using AGL when it should've been MSL for the threshold calculation, which was causing some hospitals to get flagged incorrectly (#441)
- Dashboard NOTAM status badges now refresh without a full page reload; was embarrassing that coordinators had to manually refresh to see if a filing went through
- Tweaked alert thresholds for expiry notifications — default lead time is now 72 hours instead of 24 based on feedback from a few hospital flight ops teams

## [2.0.0] - 2025-07-03

- Major release: direct FAA NOTAM system integration is live, replacing the old manual submission workaround that involved exporting a PDF and emailing it to the regional office like it was 2004
- Unified dashboard now consolidates FAA registration status, active NOTAMs, and obstruction lighting compliance into a single view — the whole reason I built this thing in the first place
- Approach procedure coordination module added; handles the back-and-forth with TERPS specialists and keeps a timestamped audit trail so you have something to point to when they claim they never got your request
- Dropped support for the legacy XML export format that approximately three people were using