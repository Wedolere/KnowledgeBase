# TRACE-2026-0008 - timercounter 全屏素材抗扰动回归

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
- Commit: `e71b81b`
- PR / Issue: none

## Change Summary

- Added full-screen runtime perturbation regression for valid manifest samples.
- The new regression runs at the same low-power capture size selected by runtime rules and checks slight ROI padding, darker image, lower contrast, and deterministic light noise.
- Added a manifest diversity check requiring at least two full-screen sources, both left and right valid samples, and at least one unreadable negative sample.
- Updated Chinese PRD, algorithm archive, and changelog to make perturbation regression part of the full-screen acceptance path.

## Validation Evidence

- Command: `$env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest --tests com.example.timercounter.capture.FullScreenUltimatePointDetectorTest`
- Result: Passed on 2026-07-06. Full-screen detector test class passed with perturbation and diversity checks.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06. RGB fixtures unchanged; `testDebugUnitTest` 39 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.

## Notes

- Original tag: `backup/fullscreen-perturbation-regression/original`
- Final tag: `backup/fullscreen-perturbation-regression/final`
- This strengthens automated evidence on existing full-screen samples. It still does not prove real-device 95% accuracy across more scenes, 4/6 slot variants, point-decrease sequences, and device-specific capture scaling.
