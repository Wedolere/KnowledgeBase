# TRACE-2026-0010 - timercounter 全屏素材覆盖审计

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
- Commit: `acf475e`
- PR / Issue: none

## Change Summary

- Added `tools/检查全屏素材覆盖.ps1`.
- The tool reads `materials\naruto_substitution\奥义点素材\全屏素材标注.tsv` and emits a Markdown report plus TSV under `build\fullscreen-coverage`.
- It audits full-screen source count, left/right side coverage, 4-slot and 6-slot capacity coverage, per-capacity count coverage, unreadable negative samples, and real decrease-sequence coverage.
- Updated Chinese PRD, algorithm archive, changelog, and tools README to explain the coverage audit and current gaps.

## Validation Evidence

- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检查全屏素材覆盖.ps1`
- Result: Passed on 2026-07-07. The report showed current coverage passes source count, left/right sides, 4-slot capacity, and unreadable negative sample; it still misses 6-slot full-screen, 4-slot counts 0/2/4, 6-slot counts 0..6, and real decrease sequences.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-07. RGB fixtures unchanged; `testDebugUnitTest` 41 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.

## Notes

- Original tag: `backup/fullscreen-coverage-audit/original`
- Final tag: `backup/fullscreen-coverage-audit/final`
- This does not add new gameplay evidence. It makes the remaining evidence gaps explicit and repeatable so the project cannot accidentally declare full-screen accuracy from the current static sample set.
