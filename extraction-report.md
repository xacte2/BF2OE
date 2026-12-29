# N-01 提交树提取报告（供主代理审查和生成提交）

- 提取时间：2026-12-29（Asia/Shanghai）
- 功能分支：`feature/n01-thermal-optics`
- 基线：上游 R180 `a7596bf`（`R180 weapon transitions and optic aperture recovery`）
- 上游最新观测：`origin/main` = `faceb6a8`（R188）；未做任何 R188 整合
- 干净工作树（提取时，临时工作树已移除；分支与提交保留）
- 工作树状态：**提取时 38 个已跟踪文件修改，0 个未跟踪文件，未 commit；主代理审查后已提交 `c99479c`，临时工作树已移除，分支保留**
- 汇总：`38 files changed, 1181 insertions(+), 87 deletions(-)`
- 当前提交基线（未提交）：`HEAD` 仍为 `a7596bf`，分支仅在工作树有改动
- 主代理可直接审阅/取用：`temp/n01-final.diff`（完整 38 文件 diff，204237 字节；不属于 Git 跟踪文件）

> 说明：提取时冻结的原始 N-01 快照 `n01-vs-local-head.patch`（相对本地 `f4a80d8`，含构建指纹且基线带 F-00）**不要直接作为提交补丁**；该临时快照与工作备注已在打包后删除。最终提交请使用本包的 `N01.patch` 或 `feature/n01-thermal-optics` 分支提交 `c99479c`。

---

## 1. 纳入的 N-01 文件（38 个）

### 1.1 配置 / ABI / 生成投影（9）

- `build-tools/feature-relations.json`
- `build-tools/test_feature_relations.py`
- `work/bf2-native/feature-contracts.json`
- `work/bf2-native/native-config-generated.json`
- `work/bf2-native/project.json`
- `work/bf2-native/settings-registry.json`
- `work/crawl/runtime_abi.hpp`
- `work/drop/runtime_adapter.generated.hpp`
- `work/native/runtime_config.generated.hpp`

### 1.2 原生解析 / 运行时 / 镜片渲染（9）

- `work/native/action_core/WeaponProfileParser.h`
- `work/native/action_core/AmmoProfilePolicy.h`
- `work/native/action_core/LensProfilePolicy.h`
- `work/native/action_core/LensFovCouplingRuntime.h`
- `work/native/runtime.cpp`
- `lens-mvp/source/component.cpp`
- `lens-mvp/source/delegates.hpp`
- `lens-mvp/source/lens_effect_policy.hpp`
- `lens-mvp/source/masked_zoom.hpp`

### 1.3 修改器 UI / 本地化（2）

- `work/bf2-native/LensEffectsDialog.cs`
- `work/bf2-native/Host/Localization/EnglishText.cs`

### 1.4 空白模板 / 示例 INI / 教程生成物（14）

- `ProfileTemplates/README.md`
- `ProfileTemplates/weapon-template.ini`
- `ProfileTemplates/weapon-template.en.ini`
- `ProfileTemplates/WeaponOverlay/Objects/Weapons/Handheld/RIF_MCX_MULTI/BF2OE/RIF_MCX_MULTI.ini`
- `ProfileTemplates/WeaponOverlay/Objects/Weapons/Handheld/usrif_mk47/BF2OE/usrif_mk47.ini`
- `build-tools/weapon-profile-sources/RIF_MCX_MULTI/BF2OE/RIF_MCX_MULTI.ini`
- `build-tools/weapon-profile-sources/usrif_mk47/BF2OE/usrif_mk47.ini`
- `work/bf2-native/Tutorials/Source/weapon-actions.manual.json`
- `work/bf2-native/Tutorials/Source/weapon-actions.en.json`
- `work/bf2-native/Tutorials/weapon-actions-codes.json`
- `work/bf2-native/Tutorials/weapon-actions.html`
- `work/bf2-native/Tutorials/weapon-actions.en.html`
- `work/bf2-native/Tutorials/Examples/WeaponActions2/weapon-template.ini`
- `work/bf2-native/Tutorials/Examples/WeaponActions2/MCX_weapon.ini`

### 1.5 产品文档（4，均为源码仓库内的文档；内部任务书不在仓库内）

- `docs/github-development/current-state.md`
- `docs/github-development/settings-map.md`
- `docs/github-development/feature-overview.md`
- `docs/github-development/native-and-rendering.md`

### 1.6 关键功能标记抽查（均存在）

- `lens_effect_policy.hpp`：`FullScreenThermalRequest` ×1
- `WeaponProfileParser.h`：`FullScreenThermal` ×6、`ThermalPalette` ×8
- `runtime.cpp`：`ThermalToggleInput` ×3、`LensThermalKeyDown` ×4
- `component.cpp`：`draw_fullscreen_thermal` ×3
- `masked_zoom.hpp`：`render_fullscreen_thermal` ×1
- `LensEffectsDialog.cs`：`LensThermalWhiteHotContrastPercent` ×4
- `CHANGELOG.md` 顶部仍为 `## R180`；`project.json` 仍为 `"BuildOutputSubdirectory": "BF2OE_R180"`

---

## 2. 排除项及理由

### 2.1 F-00 / 本地历史

未纳入任何 F-00 改动，也未把本地 `main` 的两个 F-00 提交（`024fb5b`、`f4a80d8`）或其历史带入分支。具体排除：

- `work/native/assemble.py`（F-00 COOP 255 BOT clamps）——未在本分支修改
- `settings-registry.json` / `feature-contracts.json` 中的 `coop-bot-cap` shared group 与 F-00 `MandatoryInfrastructure` 字段——未带入；最终文件检查见 §3
- F-00 重新构建产生的原生/组件指纹、`current-catalog-definition.json`、`runtime-abi-check.json` 等——未带入
- 本地 `main` 上已有的 F-00 generated metadata 差异——未带入

### 2.2 本地构建命名 `R180S1`（本次主代理正在实现）

本分支保持上游 R180 语义，不包含 S 后缀命名/构建管理改动：

- `project.json` 保持 `"BuildOutputSubdirectory": "BF2OE_R180"` 与 `"DevelopmentStage": "V520_R180_CANDIDATE"`
- `CHANGELOG.md` 仍为 `## R180`
- 未改 `build-tools/release_metadata.py`、`source_preflight.py`、`build.py`、`release_gate.py`、`test_build_release_report.py`、`test_release_gate.py`、`test_source_package.py` 等构建命名/发布工具
- 对最终 diff 搜索 `R180S1`：0 处

### 2.3 构建产物、日志与本地指纹（默认不带入）

未带入构建输出/日志/存档/临时目录：`build-logs/`、`dist/`、`temp/`、`work/artifacts/`、`work/ai-service/prepared/` 等（且均被 `.gitignore` 忽略）。

以下 **4 个纯构建描述文件** 未带入（本地 N-01 构建刷新过它们的 SHA/偏移，但无法仅凭 R180 源码得到干净 N-01-only 值；它们会在完整构建中重新生成）：

- `work/bf2-native/lens-mvp-component.json`（`build.py:650-658` 在 Lens 编译后写回）
- `work/bf2-native/hud-product-component.json`（`work/hud-product/package_product.py:103-105` 写回）
- `work/bf2-native/ai-enhancement-component.json`（`build.py:953-962` 写回）
- `work/bf2-native/native-error-wrapper.json`（原生/HUD 打包绑定链更新；`release_gate.GENERATED` 也将其列为构建刷新项）

同时：

- `project.json` 的 `NativeSHA256` 保留**上游 R180 基线值** `fa59a65f49ee0b2a3e068cf837600588ce7dfd43fcdf708e086341afa723dae7`，`NativeBuildPending` 保持 `false`。完整构建的 `build_native`/`bind_native` 会按实际 N-01 原生镜像刷新；本分支的源码检查不要求它与 N-01 新镜像一致。
- `native-config-generated.json` 的 `RegistryDigest` 已由干净树重建为 N-01-only 值 `3606046f3b32d35c4a2a620e627135a7090fc182cc76b96534542076bc1fc004`（基线为 `30224ad0...`；本地 main 含 F-00 时的 `7e211014...` **未带入**）。

> 建议在给作者的说明中写明：合并/完整构建后请重新生成上述 4 个组件描述和 `project.json` 的 `NativeSHA256`，不要沿用本地 F-00 构建的指纹。

### 2.4 内部文档 / 本地文件管理

- `BF2OE/docs/N01_IMPLEMENTATION.md`、`N01_FULLSCREEN_THERMAL.md`、`PLAN_R180.md`、`README.md`、`BF2OE_R180_更新记录.md`、`submission/` 等均位于 `source` 仓库外，不属于本次提交。
- 原始 `n01-vs-local-head.patch`、构建命名规则文档等不进入功能分支。

---

## 3. F-00 重叠文件处理与洁净度证据

从上游 R180 `a7596bf` 出发；`settings-registry.json` 仅应用 N-01-only 差异，其余 3 个文件由干净树自己的生成器/编辑得到：

| 文件 | 处理方式 | 最终校验 |
|---|---|---|
| `work/bf2-native/settings-registry.json` | 在 R180 基线上仅应用 N-01 差异 | `allRows=219`、`persistedCanonicalKeys=215`、`nativeConfigFields=204`；`runtimeAbi.configVersion=147/configWords=204/configBytes=816`；7 个新热成像字段存在；`coop-bot-cap`/`COOP 255` = 0 命中 |
| `work/bf2-native/feature-contracts.json` | 用干净树的 `work/bf2-native/generate_settings.py` 从 N-01-only registry 重新生成 | `ConfigVersion=147`、`ConfigBytes=816`；仅追加 7 个 `LensThermal*` 字段；6 个 `coop-bot-cap`/F-00 标记 = 0 命中；与基线相比正好 60 行改动 |
| `work/bf2-native/native-config-generated.json` | 同一生成器重新生成 | `ConfigVersion=147`、`ConfigWords=204`、`ConfigBytes=816`；`Defaults` 末尾按顺序追加 `100,100,35,100,100,35,84`；`RegistryDigest=3606046f...`；F-00 命中 0 |
| `work/bf2-native/project.json` | 在 R180 基线上仅修改 N-01 ABI 字段 | `BuildOutputSubdirectory=BF2OE_R180`、`NativeConfigVersion=147`、`NativeConfigWords=204`、`NativeConfigBytes=816`、`SettingsKeys=215`；`NativeSHA256` 仍为 R180 基线值；`NativeBuildPending=false`；无 F-00 / R180S1 |
| `work/native/assemble.py` | 未修改 | 不在 status 列表 |
| `docs/github-development/current-state.md` / `settings-map.md` | 干净树运行 `build-tools/source_package.py sync` 重新生成 | current-state 写 R180 / CV147 / 204 DWORD / 816 字节 / 215 键；settings-map 写 215 键、CV147，并新增 7 个热成像键 |

其他洁净度检查：

- 最终 diff 中 `coop-bot-cap`、`COOP 255`、`F-00`、`R180S1`、`build-logs` 均 0 命中。
- 最终 diff 中 `NativeSHA256` 只出现 1 次，且是 `project.json` 的**未改动上下文行**（见 §2.3）。
- `git status --short --untracked-files=all`：仅 38 个 `M`，无未跟踪文件。
- `git diff --check`（`core.whitespace=cr-at-eol`）：通过（exit 0）。
- `source_package.py check`：`Working sources OK: 3849 files, 925 local links`。

---

## 4. 验证命令与结果

本地运行环境：BF2OE 离线构建用 Python，工作目录/源码根指向干净工作树。未运行完整 BUILD、未启动游戏、未修改桌面副本。

### 4.1 通过项

| 检查 | 结果 |
|---|---|
| `source_preflight.check_sources(<worktree>)` | `SOURCE_PREFLIGHT_PASSED`；`checks=58`；`relations=PASS`；`warnings=[]` |
| `build-tools/feature_relations.py` | `status=PASS`；`nodes=33`；`reviewedLayoutAppend=39`；`settingsSlots=202`；`resourceAssets=19` |
| `build-tools/source_package.py check` | pass：`3849 files, 925 local links` |
| `git diff --check` | exit 0 |
| `work/bf2-native/Tutorials/Source/build_weapon_actions_manual.py --check` | `Checked 6 current tutorial files and templates.` |
| `work/bf2-native/Tutorials/Source/test_weapon_actions_manual.py` | 11/11 通过 |
| `tests-495/test_transition_retirement.py` | 4/4 通过 |
| `tests-495/test_ui495_source.py` | 12/12 通过 |
| `tests-495/test_weapon_mainform_draft.py` | 7/7 通过 |
| `build-tools/test_feature_relations.py` | 34/34 通过 |
| `tests-495/test_weapon_native_settings.py` | 4/4 通过 |
| `build-tools/test_default_projection.py` | exit 0（生成器投影/默认值测试） |
| `build-tools/test_source_package.py`（Git 在 PATH） | 15/15 通过 |
| `build-tools/test_release_gate.py` | 14/14 通过 |
| `tests-495/test_build_release_report.py` | 3/3 通过（见 §4.2 沙箱临时目录说明） |
| `tests-495/test_weapon_profile_text.py` | `PASS 16001 checks: production strict parser/policy and combined animation/sound declarations`（MSVC 夹具；既有基线夹具，不专门覆盖 N-01 新键） |
| `tests-495/test_weapon_profile_load_reads.py` | exit 0；`Ran 25 tests ... OK (skipped=2)` |
| `tests-495/test_weapon_profile_registration.py` | exit 0；`Ran 15 tests ... OK (skipped=2)` |

### 4.2 沙箱环境限制与未运行项

- **临时目录 ACL 限制**：子代理沙箱下 Python `tempfile.mkdtemp` 生成的目录只有 `OWNER RIGHTS` ACL，当前受限令牌无法写入其中；`test_build_release_report.py` 首次直接运行出现 `PermissionError`（非断言失败）。为完成验证，在 `temp/verify-site/sitecustomize.py` 放了**仅本地验证用**的 `tempfile.mkdtemp` 替换（改用普通 `os.mkdir`，不改变任何项目代码/测试断言），随后上述测试通过。该文件位于被忽略的 `temp/`，不在 diff/提交中。
- `tests-495/test_host_row_policy.py`：设置生成器输出 `Status: PASS, MappedRows: 219, ...`，但测试调用 Windows PowerShell `[Reflection.Assembly]::LoadFrom` 加载临时夹具 DLL 时报 `HRESULT 0x80131515 / Operation is not supported`（环境限制，非 N-01 断言失败）；需在桌面/常规会话复跑。
- `tests-495/test_hud_companion_reads.py`：需要 `work/artifacts/architecture-current/build/*.g.cs` 等宿主构建生成物，干净源码树没有这些文件，`csc.exe` 报找不到源文件；源码级无法验证，需完整构建。
- `build-tools/test_git_update.py`：6 个集成用例在沙箱中对临时路径执行 `git clone --no-local` 返回 128；非 N-01 改动，需桌面/常规 Git 环境复跑。
- `tests-495/test_ammo_profile.py`：需要 `g++`，当前环境未提供，失败。
- `tests-495/test_weapon_action_native.py`：需要 GNU `as --32`，当前环境未提供，失败。
- 未运行完整 `BUILD.cmd`、未运行 `check_development.py source` 整组（其包含上述受环境限制的 `test_git_update.py`）；其核心组成拆开验证（`source_package.py check`、`test_source_package.py`、`test_release_gate.py` 已通过，`test_git_update.py` 见上）。
- 未进行任何完整编译、安装回读或游戏内验证；N-01 的全屏热成像补充本身在本地 R180 上也**尚未完成完整 BUILD/实机验收**，上游 R188 整合后更需实机复测。

### 4.3 工作树中的验证/临时残留（均为 gitignore 的 `temp/` 内容，不影响提交）

- 可保留供主代理复查：`temp/n01-final.diff`（最终 diff）、`temp/verify-site/sitecustomize.py`（验证辅助）、`temp/generated/`、`temp/patch-sections/`、`temp/r188-key.diff`、`temp/r188-overlap.txt`
- 沙箱创建但受限令牌无法删除的空目录（不影响 `git status`，也不在提交中）：`temp/release-report-byeljc78/`、`temp/smoke-mzg562ml/`、工作树根 `smoke-b2laqjkb/`；主代理可在收尾时用更高权限清理。

---

## 5. 与上游最新版 R188 的重合风险和整合提示

上游 `origin/main` 在 2026-12-29 观测为 `faceb6a8`（`R188 ... thermal optics and HUD`），`a7596bf` 是 R180，R180→R188 共改 310 个文件；本分支 38 个文件中有 **19 个路径** 也被上游改过：

1. `ProfileTemplates/WeaponOverlay/Objects/Weapons/Handheld/RIF_MCX_MULTI/BF2OE/RIF_MCX_MULTI.ini`
2. `build-tools/weapon-profile-sources/RIF_MCX_MULTI/BF2OE/RIF_MCX_MULTI.ini`
3. `docs/github-development/current-state.md`
4. `docs/github-development/feature-overview.md`
5. `docs/github-development/native-and-rendering.md`
6. `docs/github-development/settings-map.md`
7. `lens-mvp/source/component.cpp`
8. `lens-mvp/source/delegates.hpp`
9. `work/bf2-native/Host/Localization/EnglishText.cs`
10. `work/bf2-native/Tutorials/Examples/WeaponActions2/MCX_weapon.ini`
11. `work/bf2-native/Tutorials/weapon-actions-codes.json`
12. `work/bf2-native/Tutorials/weapon-actions.en.html`
13. `work/bf2-native/Tutorials/weapon-actions.html`
14. `work/bf2-native/native-config-generated.json`
15. `work/bf2-native/project.json`
16. `work/bf2-native/settings-registry.json`
17. `work/native/action_core/LensFovCouplingRuntime.h`
18. `work/native/runtime.cpp`
19. `work/native/runtime_config.generated.hpp`

### 5.1 重点冲突/整合提示（按风险排序）

1. **`work/native/runtime.cpp`（高）**：R188 引入了新的镜头所有权/选择逻辑 `LensActorFor` / `LensLocalActor`，改写了 `LensSelectedContext`、`LensWeaponSettings`、`BF2OELensFovProbeRead`、FOV episode 等函数中的 actor 判定；N-01 在同一文件新增了 `LensThermalKeyDown`、`ThermalSlotTable`、`ThermalToggleInput`、`HoldInput` 调用、request 49 处理等。**不能直接套用 R180 补丁**；应把 N-01 逻辑移植到 R188 的 `LensLocalActor()`/`LensActorFor()` 语义上。
2. **`work/native/action_core/LensFovCouplingRuntime.h`（高）**：R188 将若干 `local_actor()` 调用替换为 `LensLocalActor()`，并修改 `LensHudSight` 分支逻辑；N-01 新增 request 49 和热成像样式请求。整合时以 R188 的 owner 校验为基准，再叠加 N-01 分支。**请求号核对**：R188 的 `lens_effect_policy.hpp` 与 R180 相同（`WeaponSettingsRequest=35`、`AdsHudReferenceRequest=37`、`AdsReticleSightRequest=39`、`Mk47MainSightRequest=40`、`ScarMainSightRequest=41`、`Xm4SortScopeRequest=42`、`EnemyTeamRequest=43`、`EnemyColorRequest=44`、`WaitingGlassRequest=45`、`FirstGlassRequest=46`、`ThermalEnemyOnlyRequest=47`；样式请求 36 在 `lens_thermal_style.hpp`）。N-01 新增 request 49，当前未见编号冲突，整合后仍建议全局核对。
3. **`lens-mvp/source/component.cpp`（高）**：R180→R188 期间该文件累计改动 206 行，且 R188 提交主题包含 thermal optics / HUD；R188 还改了 N-01 未触碰但相关的 `lens-mvp/source/world_thermal_mask.hpp`（24 行）、`lens_thermal_grade.hlsli`、`soldier_cooling.hpp`、`R6BridgeX86.*`、`tests-unified/thermal_native_capture.cpp` 等。N-01 的全屏热成像（HUD 前阶段、`worldHeat` 目标、`frameComposited` 兜底）必须与 R188 的镜头/热成像/HUD 改动手工合并后实机验证。`delegates.hpp` 同样被上游修改过。
4. **`settings-registry.json`（中）**：R188 只调整了 `RadialGestureExitPercent`（默认 22→30，单位 percent→centiseconds）与 `RadialGestureEnterPercent`（18→20）等径向手势字段，**未新增原生配置字**，`project.json` 仍为 CV146 / 197 words（需以原作者合并时为准）。N-01 的 CV147 / 204 words / 偏移 788–812 追加在 R180 基线上；预计可叠加，但合并后必须重新运行 `generate_settings.py` 并核对 ABI、RegistryDigest 和 `source_preflight`。
5. **生成投影**（`native-config-generated.json`、`runtime_config.generated.hpp`、`feature-contracts.json`、`docs/github-development/current-state.md`、`settings-map.md`）：R188 因设置默认值变化也刷新过它们；**不要手工合并这些文件**，应把注册表和关系表合并后运行生成器/`source_package.py sync` 重建。
6. **`project.json`（低）**：R188 仅把 `BuildOutputSubdirectory`/`DevelopmentStage` 改为 R188；合并时保留 R188 轮次，并叠加 N-01 的 `NativeConfigVersion=147`、`NativeConfigWords=204`、`NativeConfigBytes=816`、`SettingsKeys=215`；`NativeSHA256` 由完整构建刷新。
7. **MCX 示例 / 教程 / 本地化 / 文档（中）**：R188 修改了 MCX INI 与教程/多语言文本、4 份产品文档；本分支基于 R180 的版本**不可整文件覆盖** R188 版本；应逐项合并 N-01 的 `Lens.ThermalPalette` / `Lens.FullScreenThermal` 段落、教程块和译文。
8. **未重合的 N-01 核心文件**（解析器/策略/`masked_zoom.hpp`/`lens_effect_policy.hpp`/`LensEffectsDialog.cs` 等）不在 R180→R188 改动列表内，冲突概率较低；但它们与上述被改文件交互，不能据此推断整合后运行正常。

**结论**：本提取严格按要求停在 R180 功能树，没有尝试解决 R188 冲突。原作者合并时建议先把 R188 相关文件与 N-01 语义逐项对齐（尤其 §5.1 第 1–3 项），再重新生成投影并完整构建/实机验证。

---

## 6. 需要主代理裁决/注意的事项

1. **是否补充 N-01 专用自动化测试**：本分支只带入了原 N-01 会话中已有的 `test_feature_relations.py` 期望更新；`Lens.ThermalPalette` 空值、`Lens.FullScreenThermal` 解析、T 长按/双击和全屏 HUD 前路径的定向夹具在 N-01 开发中为临时夹具，未提交源码。若希望 PR 更容易被原作者接受，建议在提交前决定是否补充持久化测试（需额外开发，未擅自添加）。
2. **构建指纹处理策略**：本报告按“只提交新功能代码”排除 4 个组件描述和 `project.json` 的 `NativeSHA256` 更新；若原作者要求 PR 内包含完整构建指纹，需要在其 R180/R188 基线上实际构建后补齐，不能用本地含 F-00 的指纹。
3. **基线选择**：按用户口径“整合交给原作者”，本分支基于 R180；若主代理后续决定直接在 R188 上开分支，需要做一次移植（至少上述 19 个重合路径及 R188 相关热成像逻辑）。
4. **内部设计文档是否另附**：`BF2OE/docs/N01_IMPLEMENTATION.md`、`N01_FULLSCREEN_THERMAL.md` 不在 `source` 仓库内、未进入分支；可作为给作者的说明附件单独提供，但不属于提交 diff。
5. **全屏热成像验证状态**：N-01 主实现与 T 长按兼容已在 R180 本地编译/实机通过（用户确认）；无实体镜片全屏热成像补充在本次提取前尚未完整 BUILD/实机验证。提交说明中应如实区分已验证和待验证范围。
6. **临时残留清理**：工作树根 `smoke-b2laqjkb/` 和 `temp/` 下 2 个空目录为受限令牌无法删除的测试残留，建议主代理收尾时清理；它们未进入 git 状态/补丁。

---

## 7. 复核命令（干净工作树）

```powershell
$wt = '<clean-worktree>'
$py = '<offline-build-python>'
# 将 Git 的 cmd 目录加入 PATH 后运行下面的检查

# 工作树改动
git -C $wt status --short --untracked-files=all
git -C $wt diff --stat

# 源码预检与关系表
& $py -X utf8 -B -c "import sys; sys.path.insert(0, r'$wt\build-tools'); import source_preflight as s; r=s.check_sources(r'$wt'); print(r['status'], len(r['checks']), r['relations']['status'], r['warnings'])"
& $py -X utf8 -B "$wt\build-tools\feature_relations.py"

# 教程与关键回归（如需绕开沙箱 tempfile ACL，可设置 PYTHONPATH=$wt\temp\verify-site）
& $py -X utf8 -B "$wt\work\bf2-native\Tutorials\Source\build_weapon_actions_manual.py" --check
& $py -X utf8 -B "$wt\work\bf2-native\Tutorials\Source\test_weapon_actions_manual.py"
& $py -X utf8 -B "$wt\tests-495\test_weapon_profile_text.py"
```

最终状态（主代理提交后）：**N-01 功能提交 `c99479c3785482cee913c3f9c82dac63521a25e7` 在分支 `feature/n01-thermal-optics`，已推送到 Fork `xacte2/BF2OE`，并向上游 `main` 提交 Draft PR [CrazyDaifu/BF2OE#2](https://github.com/CrazyDaifu/BF2OE/pull/2)；补丁 `N01.patch`、`manifest.json`、`README.md`、`PR_BODY.md`、本报告放在 Fork 的 `n01-handoff` 分支。临时干净工作树已移除；本地 main 工作树、桌面副本和游戏目录未因提交而改动。**
