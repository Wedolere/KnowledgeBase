# TRACE-2026-0006 - timercounter 全屏 ROI 标注诊断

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
- Commit: `e007b69`
- PR / Issue: none

## Change Summary

- Updated `tools/检测全屏奥义点候选.ps1` to emit `*.manifest-diagnostics.tsv` for every existing manifest ROI.
- Added per-slot color evidence diagnostics so a full-screen sample can distinguish candidate-location failure from weak slot-level evidence.
- Kept fixed-slot sequence search behind explicit `-UseSequenceSearch` and narrowed the default component threshold to reduce noisy evidence.
- Updated Chinese tool docs, PRD, algorithm archive, and changelog to state that ROI candidates remain an annotation aid, not an automatic source of truth.

## Validation Evidence

- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检测全屏奥义点候选.ps1 -MaxCandidates 20`
- Result: Passed on 2026-07-06. ROI helper produced candidates, components TSV, manifest diagnostics TSV, and preview in about 25s.
- Command: `Import-Csv -LiteralPath "build\fullscreen-roi-candidates\左边3颗_右边1颗(四豆模式).manifest-diagnostics.tsv" -Delimiter "`t"`
- Result: Passed on 2026-07-06. Left valid ROI slot evidence was about `0.673/0.801/0.796/0.785`; right valid ROI evidence was `0/0/0/0.791`, confirming right-side empty slots have almost no palette evidence in this sample.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06. RGB fixture check unchanged; `testDebugUnitTest`, `assembleDebug`, and `lintDebug` successful.

## Notes

- Original tag: `backup/fullscreen-roi-sequence/original`
- Final tag: `backup/fullscreen-roi-sequence/final`
- This trace records a diagnostic improvement. It does not close the overall requirement because real-device, multi-sample accuracy and robust right-side ROI discovery remain unproven.
