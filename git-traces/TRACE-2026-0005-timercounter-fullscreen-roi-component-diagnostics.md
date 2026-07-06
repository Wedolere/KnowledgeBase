# TRACE-2026-0005 - timercounter 全屏 ROI 组件诊断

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
- Commit: `a503cc5`
- PR / Issue: none

## Change Summary

- Updated `tools/检测全屏奥义点候选.ps1` to emit a component TSV beside the candidate TSV and preview image.
- Lowered the component collection floor so small low-contrast point fragments can be inspected instead of being silently discarded.
- Updated tool documentation to explain that the component TSV is for diagnosing why empty or special points did not form ROI candidates.

## Validation Evidence

- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检测全屏奥义点候选.ps1 -MaxCandidates 20; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06. RGB fixture check unchanged; ROI helper produced candidates, components TSV, and preview; `testDebugUnitTest` 37 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.

## Notes

- Original tag: `backup/fullscreen-roi-right-recall/original`
- Final tag: `backup/fullscreen-roi-right-recall/final`
- This improves diagnosis but does not yet prove robust right-side empty-point ROI recall; further algorithm work remains.
