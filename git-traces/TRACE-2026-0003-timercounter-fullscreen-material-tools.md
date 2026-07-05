# TRACE-2026-0003 - timercounter 全屏素材处理工具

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
- Commit: `09564e6`
- PR / Issue: none

## Change Summary

- Added `tools/生成全屏素材RGB.ps1` to generate or check full-screen RGB fixtures from `全屏素材标注.tsv`.
- Added `tools/提取全屏候选帧.ps1` to extract candidate full-screen frames from local recordings when ffmpeg is available.
- Added `tools/README.md` and updated Chinese PRD, algorithm archive, material source notes, and changelog with the new fixture workflow.

## Validation Evidence

- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06. RGB fixture check unchanged; `testDebugUnitTest` 37 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.

## Notes

- Original tag: `backup/fullscreen-material-tools/original`
- Final tag: `backup/fullscreen-material-tools/final`
- `ffmpeg` / `ffprobe` were not available in the current environment, so candidate-frame extraction was syntax/expected-failure checked only. Actual extraction requires installing ffmpeg and then manually labeling frames before they enter the acceptance set.
