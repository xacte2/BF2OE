# N-01：逐武器热成像色板、ADS 开关与全屏热成像兜底

> Draft PR：`xacte2/BF2OE` 的 `feature/n01-thermal-optics` → `CrazyDaifu/BF2OE` 的 `main`。
> 提交：`c99479c3785482cee913c3f9c82dac63521a25e7`；基线：R180 `a7596bf`；打包时上游 main 为 R188 `faceb6a8`。本 PR 不做 R188 整合，整合与冲突处理由原作者完成。

## 目的与范围 / Scope

本改动为镜片后处理增加以下能力（独立功能编号 N-01）：

- **逐武器热成像色板**：新增武器 INI 键 `Lens.ThermalPalette`（`0` 白热 / `1` 黑热 / `2` 铁红；省略或空值使用默认色板）；保留现有全局 `lens.thermal-palette` 作为默认/回退；白热、黑热各有独立的对比度/热源强度/细节强度设置，旧三项参数继续控制铁红。
- **可开关后处理与 T 键输入**：`Lens.PostProcess=1`/`2` 默认开启；ADS 下双击 `T` 切换开/关，按 1..9 槽位记忆，死亡/换人/换图重置；长按 `T`（350 ms）放行原工具提示/战术通信，短按单击不触发；`T` 键可由修改器配置。
- **无实体镜片武器的全屏热成像兜底**：新增 `Lens.FullScreenThermal`（0/1，默认关）；仅对 `Lens.PostProcess=1`、ADS、T 槽位开启且本帧尚未由实体镜片合成（`!frameComposited`）时，在 HUD 前阶段使用世界热源纹理（或中性热源回退）做全屏热成像，HUD/UI 保持原样。
- **同步内容**：配置/ABI/关系投影、空白武器模板、MCX/MK47 示例、教程源与生成物、修改器 UI 与英文提示、功能文档。

**不包含**：F-00 COOP 255 BOT、本地 R*S* 构建命名/工具、构建产物/日志、4 个组件指纹文件和 `NativeSHA256` 更新、内部任务文档。清单见提交包 `manifest.json`（38 个文件）。

## 如何验证 / Verification

在干净的 R180 功能树（补丁基线 `a7596bf`）上执行：

- `source_preflight`：`SOURCE_PREFLIGHT_PASSED`（58 checks，relations PASS，warnings=[]）。
- `feature_relations.py`：PASS（nodes=33，reviewedLayoutAppend=39，settingsSlots=202，resourceAssets=19）。
- `source_package.py check`：`3849 files, 925 local links`；`git diff --check` 通过。
- 测试通过：`test_feature_relations` 34/34、`test_source_package` 15/15、`test_release_gate` 14/14、`test_build_release_report` 3/3、`test_weapon_native_settings` 4/4、`test_transition_retirement` 4/4、`test_ui495_source` 12/12、`test_weapon_mainform_draft` 7/7、`test_default_projection`；教程生成检查与 11/11 教程测试；既有 `weapon_profile_text_fixture` `PASS 16001 checks`；`test_weapon_profile_load_reads` 25 项 OK、`test_weapon_profile_registration` 15 项 OK。

**未运行/未验证：**

- 未在本提交树上运行完整 `BUILD.cmd`、安装回读或游戏内测试；未做 R188 整合。合并后需要重新生成投影、完整构建并实机验证。
- 本机受限环境未运行或未通过：`test_git_update.py`、`test_host_row_policy.py`、`test_hud_companion_reads.py`、`test_ammo_profile.py`、`test_weapon_action_native.py`；完整的 `check_development.py source` 未运行。
- N-01 主实现与 T 长按兼容已在本地 R180 构建（含 F-00）由用户编译/实机通过；无实体镜片全屏热成像补充与本地 `R180S1` 命名尚未完整 BUILD/实机验证。
- N-01 新解析键、T 手势和全屏 HUD 前路径目前主要靠开发期临时夹具/源码检查；本提交没有新增可持久运行的定向测试。

## 兼容性与数据 / Compatibility

- 配置 ABI：CV146 → **CV147**，197 words/788 字节 → **204 words/816 字节**，持久键 208 → **215**；7 个新字段追加在尾部（偏移 788–812），旧偏移不变；`SettingsSemanticsVersion` 保持 31。缺失字段按默认回填；请按上游合并后的记录重建流程复核迁移。
- 武器 INI：`Lens.PostProcess` 既有 0/1/2 语义不变；`Lens.ThermalPalette`、`Lens.FullScreenThermal` 省略/空值保持旧行为/默认值。新增键与空白模板/教程同步。
- 当前上游 R188 与 R180 之间有 310 个文件改动，本提交 38 个文件中有 19 个路径重合；高风险整合点为 `work/native/runtime.cpp`、`work/native/action_core/LensFovCouplingRuntime.h`、`lens-mvp/source/component.cpp`。R188 已有热成像/HUD 更新与全局 `lens.thermal-palette`；R188 的 `lens_effect_policy.hpp` 未变，N-01 的 request 49 当前与现有请求号未见冲突。详细清单、整合顺序与建议见提交包 `README.md`、`extraction-report.md` §5、`manifest.json`。
- 提交树保持上游 `BuildOutputSubdirectory: "BF2OE_R180"` 与 `CHANGELOG.md` 的 `## R180`，未占用新 R 编号；本地功能构建标识 `BF2OE_R180S1` 的命名改动不在本提交中。

## 提交包

本 PR 的 Files changed 只包含 38 个功能文件（补丁基线 R180 `a7596bf`，提交 `c99479c`）。文件清单、排除项、补丁哈希、验证记录与 R188 整合注意事项放在本 Fork 的 `n01-handoff` 分支（**不在本 PR 的代码差异内**）：

- [README.md](https://github.com/xacte2/BF2OE/blob/n01-handoff/README.md)
- [manifest.json](https://github.com/xacte2/BF2OE/blob/n01-handoff/manifest.json)
- [extraction-report.md](https://github.com/xacte2/BF2OE/blob/n01-handoff/extraction-report.md)
- [N01.patch](https://github.com/xacte2/BF2OE/blob/n01-handoff/N01.patch)

本 PR 为 Draft，基于 R180、当前上游为 R188；冲突处理和最终整合由原作者完成。
