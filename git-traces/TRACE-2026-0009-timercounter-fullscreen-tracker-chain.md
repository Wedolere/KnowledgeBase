# TRACE-2026-0009 - timercounter 全屏识别下降触发链路

## Metadata

- Status: recorded
- Project: timercounter
- Created: 2026-07-07
- Updated: 2026-07-07

## Related Records

- Requirements: REQ-2026-0001
- Bugs: unlinked
- Changes: unlinked
- Decisions: unlinked

## Repository References

- Repository Path: `D:\AIProject\timercounter`
- Branch: `main`
- Commit: `638682d`
- PR / Issue: none

## Change Summary

- Added a full-screen detector-to-tracker regression in `FullScreenUltimatePointDetectorTest`.
- The test uses valid full-screen samples to produce real low-power `PointObservation` values, then feeds them into `PointDecreaseTracker`.
- It verifies that the first stable full-screen count only establishes a baseline, a decrease triggers only on the third consecutive stable frame, and an increase never triggers but becomes the new baseline for later decreases.
- Updated Chinese PRD, algorithm archive, and changelog to record this full-screen end-to-end timing semantics check.

## Validation Evidence

- Command: `$env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest --tests com.example.timercounter.capture.FullScreenUltimatePointDetectorTest`
- Result: Passed on 2026-07-07. Full-screen detector test class passed with detector-to-tracker chain checks.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-07. RGB fixtures unchanged; `testDebugUnitTest` 41 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.

## Notes

- Original tag: `backup/fullscreen-tracker-chain/original`
- Final tag: `backup/fullscreen-tracker-chain/final`
- This validates the detector-to-tracker interface using static full-screen observations plus synthetic count transitions. Real video-based point-decrease samples are still needed before claiming real-device accuracy.
