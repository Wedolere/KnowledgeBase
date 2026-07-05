# TRACE-2026-0002 - timercounter 全屏素材标注表驱动回归

## Metadata

- Status: recorded
- Project: timercounter
- Created: 2026-07-06
- Updated: 2026-07-06

## Related Records

- Requirements: REQ-2026-0001
- Bugs: unlinked
- Changes: unlinked
- Decisions: unlinked

## Repository References

- Repository Path: `D:\AIProject\timercounter`
- Branch: `main`
- Commit: `81b82b6`
- PR / Issue: none

## Change Summary

- Added `materials/naruto_substitution/奥义点素材/全屏素材标注.tsv` as the durable annotation source for full-screen fixtures.
- Refactored full-screen unit tests to read valid and unreadable ROI cases from the annotation table instead of hard-coded Kotlin lists.
- Added manifest consistency checks for original material files, RGB fixture dimensions, capacity, side, ROI bounds, and expected-count rules.
- Updated Chinese PRD, algorithm archive, material source notes, and changelog to document the annotation-driven workflow.

## Validation Evidence

- Command: `$env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06. `testDebugUnitTest` 37 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.

## Notes

- Original tag: `backup/fullscreen-fixture-manifest/original`
- Final tag: `backup/fullscreen-fixture-manifest/final`
- This improves regression scalability but does not by itself prove real-device accuracy; more labeled full-screen recordings are still required.
