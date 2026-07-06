# TRACE-2026-0007 - timercounter 第二张全屏素材回归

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
- Commit: `9e8a703`
- PR / Issue: none

## Change Summary

- Extracted `全屏_左边3颗_右边1颗_1920x880.png` from the local MP4 and added it as the second full-screen ultimate-point fixture.
- Added manifest rows for left `3/4` and right `1/4` four-slot ROI labels, plus the generated RGB fixture `fullscreen_left3_right1_1920.rgb`.
- Updated full-screen low-power regression to mirror runtime capture selection: default longest edge 720, fallback to 960 when the scaled template height is below 12 px.
- Updated the frame extraction script to support `-FfmpegPath`, `FFMPEG_PATH`, and a local `imageio-ffmpeg` runtime under `build\python-video-tools`.
- Updated Chinese PRD, algorithm archive, changelog, source notes, and tool README.

## Validation Evidence

- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly`
- Result: Passed on 2026-07-06. Both full-screen RGB fixtures were unchanged.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检测全屏奥义点候选.ps1 -ImagePath 'materials\naruto_substitution\奥义点素材\全屏_左边3颗_右边1颗_1920x880.png' -MaxCandidates 20`
- Result: Passed on 2026-07-06. ROI helper produced candidates, components TSV, manifest diagnostics TSV, and preview for the 1920×880 sample.
- Command: `Import-Csv -LiteralPath "build\fullscreen-roi-candidates\全屏_左边3颗_右边1颗_1920x880.manifest-diagnostics.tsv" -Delimiter "`t"`
- Result: Passed on 2026-07-06. Left ROI slot evidence was about `0.592/0.676/0.749/0`; right ROI slot evidence was `0/0/0/0.68`, matching the `3/4` and `1/4` labels.
- Command: `$env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06. `testDebugUnitTest`, `assembleDebug`, and `lintDebug` successful.

## Notes

- Original tag: `backup/fullscreen-second-sample/original`
- Final tag: `backup/fullscreen-second-sample/final`
- This improves full-screen fixture coverage, but does not yet prove real-device 95% accuracy across both sides, 4/6 slots, point decreases, effects, and device scaling variants.
