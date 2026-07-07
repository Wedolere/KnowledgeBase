# REQ-2026-0001 - timercounter 全屏素材驱动的替身计时器可用性改造

## Metadata

- Status: draft
- Project: timercounter
- Created: 2026-07-06
- Updated: 2026-07-07
- Source: user-stated

## Current Understanding

用户指出 `D:\AIProject\timercounter\materials\naruto_substitution\奥义点素材` 缺少全屏素材，导致应用在真实游戏画面中识别奥义点数量偏差较大。当前目标是用全屏决斗场素材补齐验收基线，并继续改造识别算法，最终形成准确可用的本地替身计时器。

本轮已纳入两张全屏样本：`左边3颗_右边1颗(四豆模式).png`，尺寸为 1243×568；`全屏_左边3颗_右边1颗_1920x880.png`，尺寸为 1920×880。两张样本标签均为左侧 `3/4`、右侧 `1/4`。

## Acceptance Criteria

- 全屏决斗场素材应纳入自动化验收，不只依赖裁剪后的小 ROI 素材。
- 同一张全屏素材在原始分辨率和低功耗缩放分辨率下，使用紧贴槽位的 ROI 应精确识别左右奥义点数量。
- 全屏有效样本应覆盖运行时低功耗采集下的轻微外扩、偏暗、低对比和小噪声，避免只在精确静态截图坐标上通过。
- 全屏识别得到的有效 `PointObservation` 应进入下降追踪回归，证明首个稳定点数只建立基准、连续3帧减少才触发、增加不触发但更新基准。
- 全屏素材覆盖缺口应能由自动化工具审计，至少输出来源数量、左右视角、4/6槽、点数分布、不可读负样本和真实下降序列状态。
- 明显包含血条、背景或文字的过宽 ROI 不应被强行猜测为有效点数，应返回不可读以阻止错误校准或误触发。
- 既有裁剪素材、颜色调色板、4/6 槽容量选择和下降触发逻辑不能回退。
- PRD、算法归档、素材来源说明和 Git trace 应记录全屏素材验收策略与验证结果。

## Non-Goals

- 本轮不声明真实设备 95% 准确率已经达成；该结论仍需要双方视角、4/6槽、带标签录像验证。
- 不读取游戏进程、内存、网络或使用无障碍服务。
- 不把业务源码、素材或构建产物复制到 `D:\KnowledgeBase`。

## Timeline

- 2026-07-06: Created. 用户提出缺少全屏素材并要求结合本地知识库架构继续完成准确可用的替身计时器。
- 2026-07-06: repo-observed. 在业务仓库观察到全屏样本 `左边3颗_右边1颗(四豆模式).png`，并将其作为首个全屏 ROI 自动化验收来源。
- 2026-07-06: repo-observed. 新增全屏 RGB 测试夹具、全屏 ROI 回归测试和亮暗中间态拒判逻辑；全量 Android 验证通过。
- 2026-07-06: repo-observed. 新增 `全屏素材标注.tsv`，将全屏素材验收从硬编码单测改为素材目录标注驱动；全量 Android 验证通过。
- 2026-07-06: repo-observed. 新增全屏 PNG 转 RGB 夹具脚本与 ffmpeg 候选帧提取脚本；当前环境未安装 ffmpeg，候选帧提取需安装后运行。
- 2026-07-06: repo-observed. 新增全屏奥义点 ROI 候选检测脚本，可输出候选 TSV 和预览图，并叠加现有标注辅助人工校验。
- 2026-07-06: repo-observed. ROI 候选工具新增组件 TSV 诊断；当前样本显示右侧空豆没有形成候选组件，后续需继续优化空豆召回或序列评分。
- 2026-07-06: repo-observed. ROI 候选工具新增标注诊断 TSV 和可选固定槽位序列搜索；当前样本进一步确认右侧有效 ROI 只有最后一颗亮豆颜色证据强，前三个空豆证据为 0，候选工具仍只能辅助人工标注。
- 2026-07-06: repo-observed. 从本地 MP4 抽取并标注第二张 1920×880 全屏样本；全屏低功耗测试改为与运行时一致的720/960自适应采集分辨率，完整 Android 验证通过。
- 2026-07-06: repo-observed. 全屏回归增加运行时扰动测试，覆盖轻微外扩、偏暗、低对比和确定性小噪声；完整 Android 验证通过。
- 2026-07-07: repo-observed. 全屏回归增加检测结果到下降追踪链路测试，确认真实全屏 `PointObservation` 建立基准后，合成下降连续3帧才触发，合成增加不触发并更新基准；完整 Android 验证通过。
- 2026-07-07: repo-observed. 新增全屏素材覆盖审计工具；当前自动报告显示已覆盖2个全屏来源、左右视角、4槽和不可读负样本，仍缺6槽全屏、4槽0/2/4点、6槽0..6点和真实下降序列。
- 2026-07-07: repo-observed. 新增 `全屏序列标注.tsv` 和真实下降序列审计逻辑；当前序列表有效帧为0，审计会继续报告真实 `4槽:4→3`、`4槽:4→2`、`6槽:6→5`、`6槽:6→4` 转场缺口，防止把合成链路测试误当作真实录像验收。
- 2026-07-07: repo-observed. 新增全屏连续帧序列标注草稿工具，可从录屏抽取连续帧并按同分辨率 ROI 模板生成 `pending` 草稿；现有 0.67 秒本地 MP4 可抽出6帧但未发现真实下降，仍不纳入正式验收。

## Related Records

- Bugs: unlinked
- Changes: unlinked
- Decisions: unlinked
- Git Traces: TRACE-2026-0001, TRACE-2026-0002, TRACE-2026-0003, TRACE-2026-0004, TRACE-2026-0005, TRACE-2026-0006, TRACE-2026-0007, TRACE-2026-0008, TRACE-2026-0009, TRACE-2026-0010, TRACE-2026-0011, TRACE-2026-0012

## Git Trace

- Repository: `D:\AIProject\timercounter`
- Branch: `main`
- Commit: `7cad5fc`, `81b82b6`, `09564e6`, `2a121d0`, `a503cc5`, `e007b69`, `9e8a703`, `e71b81b`, `638682d`, `acf475e`, `1f27127`, `e190457`
- PR / Issue: none

## Validation Evidence

- Command: `$env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06 for commit `7cad5fc`. `testDebugUnitTest` 36 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.
- Command: `$env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06 for commit `81b82b6`. `testDebugUnitTest` 37 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06 for commit `09564e6`. RGB fixture check unchanged; `testDebugUnitTest` 37 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检测全屏奥义点候选.ps1 -MaxCandidates 12; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06 for commit `2a121d0`. RGB fixture check unchanged; ROI helper produced 12 candidates plus preview; `testDebugUnitTest` 37 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检测全屏奥义点候选.ps1 -MaxCandidates 20; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06 for commit `a503cc5`. RGB fixture check unchanged; ROI helper produced candidates, components TSV, and preview; `testDebugUnitTest` 37 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检测全屏奥义点候选.ps1 -MaxCandidates 20; Import-Csv -LiteralPath "build\fullscreen-roi-candidates\左边3颗_右边1颗(四豆模式).manifest-diagnostics.tsv" -Delimiter "`t"; powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06 for commit `e007b69`. ROI helper produced candidates, components TSV, manifest diagnostics TSV, and preview in about 25s; manifest diagnostics showed left slot evidence about `0.673/0.801/0.796/0.785`, right valid ROI evidence `0/0/0/0.791`; RGB fixture check unchanged; `testDebugUnitTest`, `assembleDebug`, and `lintDebug` successful.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检测全屏奥义点候选.ps1 -ImagePath 'materials\naruto_substitution\奥义点素材\全屏_左边3颗_右边1颗_1920x880.png' -MaxCandidates 20; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06 for commit `9e8a703`. RGB fixtures unchanged; 1920×880 sample ROI helper produced candidates, components TSV, manifest diagnostics TSV, and preview; manifest diagnostics showed left evidence about `0.592/0.676/0.749/0`, right evidence `0/0/0/0.68`; `testDebugUnitTest`, `assembleDebug`, and `lintDebug` successful.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-06 for commit `e71b81b`. RGB fixtures unchanged; full-screen tests now include low-power perturbation variants and coverage diversity checks; `testDebugUnitTest` 39 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-07 for commit `638682d`. RGB fixtures unchanged; full-screen tests now include detector-to-tracker decrease and increase semantics; `testDebugUnitTest` 41 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检查全屏素材覆盖.ps1; powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-07 for commit `acf475e`. Coverage audit produced report and TSV; reported 4 gaps: 6-slot capacity, 4-slot 0/2/4 counts, 6-slot 0..6 counts, and real decrease sequence; RGB fixtures unchanged; `testDebugUnitTest` 41 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检查全屏素材覆盖.ps1; powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-07 for commit `1f27127`. Coverage audit now reads `全屏序列标注.tsv` and reports sequence status as `有效帧=0，序列=0，转场=无`; remaining gaps are 6-slot capacity, 4-slot 0/2/4 counts, 6-slot 0..6 counts, and real decrease sequence; RGB fixtures unchanged; `testDebugUnitTest` 42 tests, 0 failures, 0 errors; `assembleDebug` and `lintDebug` successful.
- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\检查全屏素材覆盖.ps1; powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏素材RGB.ps1 -CheckOnly -IncludeSequences; powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\生成全屏序列标注草稿.ps1 -FrameRate 10 -MaxFrames 8 -SequenceId validation_short_clip; $env:JAVA_HOME='D:\Android\Android Studio\jbr'; .\gradlew.bat testDebugUnitTest assembleDebug lintDebug`
- Result: Passed on 2026-07-07 for commit `e190457`. Coverage audit still reports the same 4 evidence gaps; RGB fixture check with `-IncludeSequences` unchanged; sequence draft tool extracted 6 frames from the local 0.67s MP4 and generated pending left/right four-slot rows; Android unit tests, assemble, and lint successful.

## Open Questions

- 仍需要用户补充更多全屏素材或录像：左右视角、4槽/6槽、点数减少前后、不同特效颜色和不同机型缩放比例。
- 是否需要在校准界面增加“过宽/偏移风险”的明确中文提示或保存前原因展示，待后续真机体验确认。
