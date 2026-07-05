# TRACE-2026-0004 - timercounter 全屏奥义点 ROI 候选辅助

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
- Commit: `2a121d0`
- PR / Issue: none

## Change Summary

- Added `tools/检测全屏奥义点候选.ps1` to scan full-screen PNGs for candidate ultimate-point ROI regions using the existing active/empty color palette.
- The tool writes candidate TSV and preview PNG files under `build/fullscreen-roi-candidates/`.
- Existing annotation rows from `全屏素材标注.tsv` are drawn in blue on the preview image so candidates can be compared with accepted labels.
- Updated tool README, material source notes, PRD, algorithm archive, and changelog.

## Validation Evidence

- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检测全屏奥义点候选.ps1 -MaxCandidates 12; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06. RGB fixture check unchanged; ROI helper produced 12 candidates and a preview image; `testDebugUnitTest` 37 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.

## Notes

- Original tag: `backup/fullscreen-roi-helper/original`
- Final tag: `backup/fullscreen-roi-helper/final`
- The ROI helper assists manual labeling only; it does not automatically modify the acceptance manifest.
