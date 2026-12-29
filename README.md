# N-01 功能提交包（仅新功能代码）

> 打包日期：2026-12-29
> 用途：交给 BF2OE 原作者，与最新 BF2OE 版本整合；**整合、冲突处理、重新构建和发布由原作者完成**。
> 基线：上游 **R180** `a7596bf904b7ea3c31b9741cca27d7186cda917c`
> 打包时上游最新：`origin/main` = **R188** `faceb6a818edf9da969cbe53b141331c90cc16c7`（未在本提交中整合）
> 本地构建标识：`BF2OE_R180S1`（仅本地使用；不占用上游 R 编号，也不包含在本补丁中）
> 已提交：Fork `xacte2/BF2OE` → Draft PR [CrazyDaifu/BF2OE#2](https://github.com/CrazyDaifu/BF2OE/pull/2)；交接文档在 Fork 的 `n01-handoff` 分支。

## 1. 提交内容

| 文件 | 说明 |
|---|---|
| [`N01.patch`](N01.patch) | 基于 R180 的纯 N-01 补丁，38 个文件；`git diff a7596bf..c99479c` |
| [`manifest.json`](manifest.json) | 机器可读清单：38 个纳入文件、类别、排除项、重叠文件、验证记录与哈希 |
| [`PR_BODY.md`](PR_BODY.md) | 已提交 Draft PR 的正文（含 `n01-handoff` 交接文档链接） |
| [`extraction-report.md`](extraction-report.md) | 提取过程、F-00 重叠处理、洁净度证据、验证结果与 R188 整合风险 |
| `README.md` | 本说明 |

提交信息：

- Fork：`xacte2/BF2OE`；分支：`feature/n01-thermal-optics`（已推送）
- 提交：`c99479c3785482cee913c3f9c82dac63521a25e7`
- 提交标题：`Add per-weapon thermal palettes, ADS toggle and full-screen fallback`
- 补丁 SHA-256：`34d37cb3d47661f55ce18640a210d4e566988c80cabd2c3f3a45ef0c5b452f41`（204,237 字节）
- 文件数：38；`+1181 / -87`
- Draft PR：[CrazyDaifu/BF2OE#2](https://github.com/CrazyDaifu/BF2OE/pull/2)（base `main`，head `xacte2:feature/n01-thermal-optics`）
- 交接文档：Fork 的 `n01-handoff` 分支（本 README、manifest、extraction-report、N01.patch、PR_BODY；不在代码 PR 中）

> 说明：`BF2OE_R180S1` 是本地的功能构建标识（见 `../../docs/LOCAL_BUILD_VERSIONING.md`）。本提交树仍使用上游 `BuildOutputSubdirectory: "BF2OE_R180"`，`CHANGELOG.md` 仍为 `## R180`；请按上游的正常贡献流程决定整合后的轮次。

## 2. 功能范围

N-01 包含以下相互关联的改动：

1. **逐武器热成像色板**
   - 新增武器 INI 键 `Lens.ThermalPalette`：`0` 白热 / `1` 黑热 / `2` 铁红；省略或整行留空使用修改器默认色板。
   - 保留现有 `lens.thermal-palette` 作为默认/回退色板；新增白热、黑热各自独立的对比度、热源强度、细节强度设置，旧三项参数继续作为铁红参数。
   - 现有 `Lens.PostProcess`（`0` 关闭、`1` 热成像、`2` 敌人高亮）语义不变；色板只影响 `Lens.PostProcess=1`。
2. **可开关后处理与 T 键输入**
   - 配置了 `Lens.PostProcess=1` 或 `2` 的武器默认开启对应后处理；ADS 下双击 `T` 切换开/关；退出 ADS 或切换槽位后保持当前槽位记忆，死亡/换人/换图重置为开启。
   - 长按 `T`（350 ms）仍放行原工具提示/战术通信动作，不切换；短按单击被吞掉；第二击按住达长按阈值时转为长按放行、不切换。
   - `T` 键默认 84（VK_T），可由修改器配置为其他安全键；键码列表、UI 与英文提示已同步。
   - 记忆覆盖 1..9 武器槽位；拾取/无法映射槽位的特殊装备按默认开启处理。
3. **无实体镜片武器的全屏热成像兜底**
   - 新增武器 INI 键 `Lens.FullScreenThermal`：`1` 开启，`0`/省略/留空关闭；仅对 `Lens.PostProcess=1`、ADS、当前 T 槽位开启时生效。
   - 仅在本帧尚未由实体镜片路径成功合成（`!frameComposited`）时，于 **HUD 前阶段** 以现有世界热源纹理或中性热源回退做全屏热成像；之后绘制的 HUD/UI 不受影响。
   - 实体镜片正常时仍优先镜内热成像；`Lens.PostProcess=2` 的敌人高亮不受该选项影响。
4. **空白模板、教程、示例与界面**
   - 双向更新 `ProfileTemplates/weapon-template.ini` / `.en.ini`、`ProfileTemplates/README.md`，并同步 MCX/MK47 源 INI、`WeaponOverlay` 导出、教程源/生成物与 `WeaponActions2` 示例。
   - 修改器后处理页新增三套热成像参数、T 键选择器与全屏热成像说明；`EnglishText.cs` 同步。
   - `docs/github-development/feature-overview.md`、`native-and-rendering.md` 同步；`current-state.md`、`settings-map.md` 在干净树上重新生成。

## 3. 配置与 ABI 变更

- 原生配置版本：**CV146 → CV147**；配置从 197 words / 788 字节追加到 **204 words / 816 字节**；持久设置键 **208 → 215**；`SettingsSemanticsVersion` 保持 31。
- 新增 7 个字段，追加在当前 CV147 尾部、旧偏移不变：

  | 偏移 | 名称 | 默认 | 范围 |
  |---:|---|---:|---|
  | 788 | `LensThermalWhiteHotContrastPercent` | 100 | 50–150 |
  | 792 | `LensThermalWhiteHotStrengthPercent` | 100 | 50–150 |
  | 796 | `LensThermalWhiteHotDetailPercent` | 35 | 0–100 |
  | 800 | `LensThermalBlackHotContrastPercent` | 100 | 50–150 |
  | 804 | `LensThermalBlackHotStrengthPercent` | 100 | 50–150 |
  | 808 | `LensThermalBlackHotDetailPercent` | 35 | 0–100 |
  | 812 | `LensThermalToggleKey` | 84（VK_T） | 允许的按键列表 |

- 旧记录迁移：缺失字段按默认回填；非法/缺失值沿用既有当前记录重建规则。需要在上游整合后的完整宿主/旧记录测试中复核。
- 武器 INI：`Lens.ThermalPalette` 省略或空值继承默认；显式非法/重复声明按现有解析器规则拒绝。`Lens.FullScreenThermal` 省略/空值为 0。两键均计入 `lensDeclarations`。

## 4. 纳入与排除

**纳入（38 个文件，详见 `manifest.json` 与 `extraction-report.md`）：**

- 原生解析/运行时/镜片渲染 9 个；修改器 UI/本地化 2 个；
- 配置与关系表 3 个；派生投影 5 个；
- 模板/教程/示例 14 个；产品文档 4 个；关系测试 1 个。

**未纳入：**

- **F-00 COOP 255 BOT**：`work/native/assemble.py`、`coop-bot-cap` shared group、F-00 的 native/组件指纹与生成元数据全部排除；提交树中 `coop-bot-cap`/`COOP 255`/`F-00` 命中数为 0。
- **本地 R180S1 构建命名/管理改动**：`BuildOutputSubdirectory` 仍为 `BF2OE_R180`；`release_metadata.py` / `source_preflight.py` / `build.py` / `release_gate.py` / `source_package.py` 的 S 后缀兼容与对应测试不在补丁中。
- **构建指纹与产物**：4 个组件描述文件（`lens-mvp-component.json`、`hud-product-component.json`、`ai-enhancement-component.json`、`native-error-wrapper.json`）未纳入；`project.json` 的 `NativeSHA256` 保留 R180 基线值。`dist/`、`build-logs/`、`temp/`、`work/artifacts/`、EXE/DLL/ZIP 与日志均未纳入。
- **内部文档**：`BF2OE/docs/N01_IMPLEMENTATION.md`、`N01_FULLSCREEN_THERMAL.md`、`PLAN_R180.md`、`README.md`、更新记录、提交管理文档等不属于源码仓库提交。

## 5. 如何应用/交接

### 在 R180 基线上查看或应用补丁

```powershell
git checkout -b n01-review a7596bf904b7ea3c31b9741cca27d7186cda917c
git apply --index <path-to>/N01.patch
# 或本地分支可用：git cherry-pick c99479c3785482cee913c3f9c82dac63521a25e7
```

`N01.patch` 是纯 unified diff；提交信息见本 README。补丁基线是上游 R180，不是本地含 F-00 的历史。

### 已提交到 GitHub（Fork + Draft PR）

- Fork：`xacte2/BF2OE`；功能分支 `feature/n01-thermal-optics` 已推送至该 Fork（提交 `c99479c`），未推送本地 `main`。
- Draft PR：[CrazyDaifu/BF2OE#2](https://github.com/CrazyDaifu/BF2OE/pull/2)，base 为上游 `main`，head 为 `xacte2:feature/n01-thermal-optics`。
- 交接文档放在 Fork 的 `n01-handoff` 分支（`README.md`、`manifest.json`、`extraction-report.md`、`N01.patch`、`PR_BODY.md`）；**不在代码 PR 差异内**。PR 正文已链接这些文档。
- 由于上游已是 R188，PR 存在预期冲突；**不要自行合并**，由原作者整合。流程参考 `../../docs/GITHUB_SUBMISSION.md` 第 7 节。

### 与最新主线整合（由原作者）

当前上游 main 为 R188，与 N-01 有 **19 个重合路径**，请**不要**直接把 R180 补丁套到 R188。重点：

1. `work/native/runtime.cpp`（高）：R188 引入 `LensActorFor` / `LensLocalActor` 并修改了 `LensSelectedContext`、`LensWeaponSettings`、FOV episode 等 owner 判定；N-01 新增 `LensThermalKeyDown`、`ThermalSlotTable`、`ThermalToggleInput`、`HoldInput` 调用、request 49 等。需把 N-01 逻辑移植到 R188 的 actor 语义上。
2. `work/native/action_core/LensFovCouplingRuntime.h`（高）：R188 的 owner 校验与 `LensHudSight` 分支有改动；在其基础上叠加 request 49 与逐武器样式查询。N-01 的 request 49 当前与 R188 已有请求号未见冲突（R188 的 `lens_effect_policy.hpp` 与 R180 相同）。
3. `lens-mvp/source/component.cpp`（高）：R188 累计 206 行改动，主题包含 thermal optics 与 HUD；还改动了 `world_thermal_mask.hpp`、`lens_thermal_grade.hlsli`、`soldier_cooling.hpp`、`R6BridgeX86.*` 等。N-01 的全屏热成像 HUD 前阶段、`worldHeat` 目标与 `frameComposited` 兜底需与 R188 的手工合并后实机验证。
4. R188 已有全局 `lens.thermal-palette` 设置与热成像/HUD 更新；N-01 在此之上增加逐武器色板、7 个新设置、T 开关与全屏兜底。R188 当前仍为 CV146 / 197 words / 208 keys；N-01 的 CV147 追加预计可叠加，但合并后必须重新运行设置/合同生成器并核对 ABI。
5. 生成投影（`feature-contracts.json`、`native-config-generated.json`、`runtime_config.generated.hpp`、`runtime_adapter.generated.hpp`、`runtime_abi.hpp`、`current-state.md`、`settings-map.md`）与教程/示例在 R188 上也已变化，**不要手工整文件覆盖**；合并注册表/关系/模板后重新运行生成器与 `source_package.py sync`。
6. `project.json`：保留 R188 轮次，叠加 N-01 的 ABI 字段；`NativeSHA256` 与 4 个组件描述文件由整合后的完整构建刷新。

更完整的 19 个路径清单与风险说明见 [`extraction-report.md`](extraction-report.md) §5 与 `manifest.json`。

### 整合后建议重新生成/验证

- 重新生成：`feature-contracts.json`、`native-config-generated.json`、`runtime_config.generated.hpp`、`runtime_adapter.generated.hpp`、`runtime_abi.hpp`、`current-state.md`、`settings-map.md`；教程/HTML 生成物；`project.json` 的 `NativeSHA256`；4 个 `*-component.json`。
- 运行：`source_preflight`、`feature_relations.py`、`check_development.py source`（可用部分）、完整 `BUILD.cmd`，然后在游戏内按 N-01 检查清单验证。
- 需要实机重点核对：白热/黑热/铁红三套色板与参数生效；ADS 双击 T 开关与槽位记忆；长按 T 原动作；`Lens.FullScreenThermal` 全屏热成像与 HUD/UI 边界；实体镜片优先级。

## 6. 已执行验证（本提交树）

以下均在**干净的 R180 功能树**上执行，未含本地 F-00 与 R180S1 命名：

- `source_preflight`：**`SOURCE_PREFLIGHT_PASSED`**，58 checks、relations PASS、`warnings=[]`。
- `feature_relations.py`：PASS（nodes=33、reviewedLayoutAppend=39、settingsSlots=202、resourceAssets=19）。
- `source_package.py check`：`3849 files, 925 local links`；`git diff --check` 通过。
- `build-tools/test_feature_relations.py` 34/34；`test_source_package.py` 15/15；`test_release_gate.py` 14/14；`tests-495/test_build_release_report.py` 3/3；`test_weapon_native_settings.py` 4/4；`test_transition_retirement.py` 4/4；`test_ui495_source.py` 12/12；`test_weapon_mainform_draft.py` 7/7；`test_default_projection.py` 通过。
- 教程生成检查（6 个文件）通过；教程测试 11/11；`test_weapon_profile_text.py` 既有基线夹具 `PASS 16001 checks`（不专门覆盖 N-01 新键）；`test_weapon_profile_load_reads.py` 25 项 OK（跳过 2）；`test_weapon_profile_registration.py` 15 项 OK（跳过 2）。

**未运行/限制：**

- 未运行完整 `BUILD.cmd`、安装回读或游戏内验证；干净 R180 功能树不是已构建产物。
- 未做 R188 整合；整合后的构建/实机由原作者或后续会话完成。
- `test_git_update.py`、`test_host_row_policy.py`、`test_hud_companion_reads.py`、`test_ammo_profile.py`、`test_weapon_action_native.py` 在本机受限环境因 Git 克隆权限、PowerShell 夹具加载、缺少构建生成物、缺少 `g++`/GNU `as` 未通过或未运行；`check_development.py source` 整组未运行。
- 用户已确认 N-01 主实现与 T 长按兼容在本地 R180 构建（含 F-00）编译/实机通过；**无实体镜片全屏热成像补充尚未完整 BUILD/实机验证**，需在整合后重新验证。

详细记录见 [`extraction-report.md`](extraction-report.md) 与 `manifest.json` 的 `verification` 字段。

## 7. 后续可选事项

- N-01 的解析器新键、T 手势与全屏 HUD 前路径目前依赖开发期临时夹具/源码检查；本提交没有新增可持久运行的定向测试。若原作者要求更高测试覆盖，可在功能分支补充测试后再提交。
- 若上游要求 PR 内带构建指纹，需要在整合后的基线上实际完整构建后补齐；不能沿用本地含 F-00 的指纹。
- 本地 `feature/n01-thermal-optics` 分支与 `c99479c` 提交保留在源码仓库中；已推送至 Fork `xacte2/BF2OE` 并创建 Draft PR #2。约 1GB 的临时干净工作树已在打包后移除（需要时用 `git worktree add <path> feature/n01-thermal-optics` 重建）。
