# TRACE-2026-0011 - timercounter 全屏真实下降序列审计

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
- Commit: `1f27127`
- PR / Issue: none

## Change Summary

- Added `materials\naruto_substitution\奥义点素材\全屏序列标注.tsv` as the durable manifest for future real full-screen decrease sequences.
- Updated `tools\检查全屏素材覆盖.ps1` to read the sequence manifest and count adjacent real-frame decrease transitions.
- The coverage target now explicitly checks `4槽:4→3`, `4槽:4→2`, `6槽:6→5`, and `6槽:6→4`.
- Added a unit test that verifies the sequence manifest schema and validates any future rows for side, capacity, ROI bounds, expected count, source PNG, and RGB fixture references.
- Updated Chinese PRD, algorithm archive, changelog, and tool README to separate static full-screen fixtures from real decrease-sequence evidence.

## Validation Evidence

- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检查全屏素材覆盖.ps1`
- Result: Passed on 2026-07-07. The report now reads `全屏序列标注.tsv` and shows real sequence coverage as `有效帧=0，序列=0，转场=无`; remaining gaps are 6-slot full-screen samples, 4-slot counts 0/2/4, 6-slot counts 0..6, and real decrease sequences.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly`
- Result: Passed on 2026-07-07. Existing RGB fixtures were unchanged.
- Command: `$env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-07. `testDebugUnitTest` now includes sequence manifest schema coverage; `assembleDebug` and `lintDebug` successful.

## Notes

- Original tag: `backup/fullscreen-sequence-audit/original`
- Final tag: `backup/fullscreen-sequence-audit/final`
- This change does not add new gameplay frames. It prevents the project from treating synthetic decrease-chain tests as proof of real full-screen decrease recognition.
