# TRACE-2026-0001 - timercounter 全屏素材回归与过宽 ROI 拒判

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
- Commit: `7cad5fc`
- PR / Issue: none

## Change Summary

- Added the first full-screen duel fixture as a tracked material and generated an RGB unit-test fixture from it.
- Added full-screen ROI tests for left `3/4` and right `1/4` recognition on original 1243×568 and low-power 720-long-edge scaled frames.
- Added a detector test entry for pixel-coordinate ROI analysis so full-screen fixtures can validate the same region logic without Android `RectF` JVM stubs.
- Changed ambiguous mid-band slot scores to return unreadable instead of confidently guessing all-empty, preventing over-wide ROI false `0/4` results.
- Updated Chinese PRD, algorithm archive, material source notes, and changelog.

## Validation Evidence

- Command: `$env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06. `testDebugUnitTest` 36 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.

## Notes

- Original tag: `backup/fullscreen-material-readability/original`
- Final tag: `backup/fullscreen-material-readability/final`
- Real-device accuracy remains unproven until more labeled full-screen recordings cover both sides, 4/6 slots, and actual point decreases.
