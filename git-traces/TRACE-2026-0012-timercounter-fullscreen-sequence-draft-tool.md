# TRACE-2026-0012 - timercounter 全屏序列标注草稿工具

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
- Commit: `e190457`
- PR / Issue: none

## Change Summary

- Added `tools\生成全屏序列标注草稿.ps1`.
- The tool extracts continuous frames from a local recording with ffmpeg and generates a `pending` sequence annotation draft using matching full-screen ROI templates from `全屏素材标注.tsv`.
- Updated `tools\生成全屏素材RGB.ps1` with `-IncludeSequences` so future confirmed rows in `全屏序列标注.tsv` can generate RGB fixtures together with static full-screen rows.
- Updated Chinese PRD, algorithm archive, tool README, material source notes, and changelog to explain the draft-to-formal sequence flow.

## Validation Evidence

- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏序列标注草稿.ps1 -FrameRate 10 -MaxFrames 8 -SequenceId validation_short_clip`
- Result: Passed on 2026-07-07. The existing 0.67s local MP4 produced 6 frames and a pending left/right four-slot draft based on the 1920×880 ROI templates; this clip did not provide real decrease evidence.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -SequenceManifestPath build\sequence-rgb-check\seq.tsv -IncludeSequences -OutputDir build\sequence-rgb-check\resources`
- Result: Passed on 2026-07-07. A temporary confirmed sequence row generated `resources\sequences\tmp_seq\frame_0001.rgb`, proving nested sequence resources are handled.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检查全屏素材覆盖.ps1; powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly -IncludeSequences; powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏序列标注草稿.ps1 -FrameRate 10 -MaxFrames 8 -SequenceId validation_short_clip; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-07. Coverage audit still reports 4 evidence gaps: 6-slot capacity, 4-slot counts 0/2/4, 6-slot counts 0..6, and real decrease sequences. RGB fixtures unchanged; Android unit tests, assemble, and lint successful.

## Notes

- Original tag: `backup/fullscreen-sequence-draft-tool/original`
- Final tag: `backup/fullscreen-sequence-draft-tool/final`
- This change improves material intake throughput. It does not add a confirmed real decrease sequence; pending rows remain non-evidence until manually labeled.
