# 验证记录

更新时间：2026-11-29（Asia/Shanghai）。上一轮记录见下方“历史”章节，验证于 2026-10-26 完成。

基线：`dev4harmony/PiliPlus` 的 `2.2.1-ohos-3`，SHA `070fdfe1bea9774d1898c9e1bca8f6e5a298f6e7`。

## 本轮：重新适配到 2.2.1-ohos-3

上游 `2.2.1` 改了三处与补丁直接相关的实现，旧补丁在 `prepare` 阶段 `git am` 冲突、无法继续：

- 鸿蒙滚动物理从 `BouncingScrollPhysics + RangeMaintainingScrollPhysics` 换成 `ArkuiScrollPhysics`（`scroll_behavior.dart`、`scroll_physics.dart`）。快速起步改为在 `ArkuiScrollPhysics` 上派生 `HarmonyArkuiScrollPhysics`，只覆盖 `dragStartDistanceMotionThreshold`，摩擦、回弹和越界行为沿用上游。
- 设置页模型拆成 `play_settings` / `style_settings` / `video_settings` 等多个文件（`extra_settings.dart` 从 39 KB 降到 19 KB）。刷新设置项仍留在 `extra_settings.dart`，因此只保留 `refresh_settings` 与 `refresh_settings_dialog` 两个 import。
- 刷新指示器进入拖动状态的判定改为只认带拖动方向的越界/更新通知；`material_ui` 的 `Text` / `TextFormField` 是同名但不继承 SDK 类型的实现。测试夹具因此补了一条会被 `_shouldStart` 直接消费的启动通知，文本与输入框改用类型谓词查找。

验证结果：

- 干净的 `2.2.1-ohos-3` 检出上按顺序 `git am --3way` 应用两个补丁，无冲突；HEAD 树 `01bdf4a411e42f35914ebe05b87965896b8008c8` 与本地测试工程逐字节一致。
- Flutter 3.44.9 / Dart 3.12.2 的隔离工程中 **42 项测试全部通过**（刷新组件 11、设置对话框 7、设置模型 6、快速起步 18），失败数为 0。
- 构建脚本的 Python 单元测试 **26 项通过**，新增覆盖“已隔离版本不再被定时任务选中”和“手动指定 tag 仍可重试”。
- 未在本地执行 HAP 构建：本机没有鸿蒙 SDK。HAP 编译仍以 Actions 运行为准。

## 历史：刷新设置补丁（2.1.6.2-ohos）

本节记录的是 `0001-independent-refresh-settings.patch`，不代表新增 `0002-quick-scroll-start.patch` 已通过相同检查。

- 从 GitHub 重新获取原始发布版后，`git am --3way` 完整应用补丁成功；得到的 Git tree 与已实现版本完全相同（`9bb39f38355e0d89a250d3aa1c16ad71f71f4235`），且包含全部 3 个回归测试文件。
- Dart 3.12.2 解析并格式化新增源码及测试；保持上游既有文件无关部分的格式不变。
- Flutter 3.44.9 / Dart 3.12.2 的隔离测试工程中，**24 项回归测试全部通过**：刷新组件 11 项、设置对话框 7 项、设置模型 6 项。
- 同一隔离工程 `flutter analyze --no-pub lib test` 返回 `No issues found`。
- 测试工程使用的 11 个实际源码与测试文件，和交付补丁中的对应文件逐字节校验一致。
- 自动构建脚本 **21 项 Python 测试通过**，覆盖分页、版本筛选、重试、工具链提取、上传失败及最后才发布成功标记等。
- 使用真实基线的 `release.yml` 与 `build-profile.json5`，成功提取 Harmony SDK `26.0.0.821`、Java `17`、Flutter OHOS `oh-3.44.9-dev`。
- `actionlint 1.7.12` 的工作流语法与 GitHub 表达式检查通过；未启用本机未安装的 ShellCheck/Pyflakes 附加检查。
- 用户仓库 [GitHub Actions 运行 40164981188](https://github.com/nadila-0228/PiliPlus-custom/actions/runs/40164981188) 端到端成功：上游完整依赖解析、24 项 Flutter 回归测试、主项目编译与未签名 HAP 生成通过。实际构建命令使用 `--no-codesign`，未跳过测试或忽略构建失败。

## Flutter 隔离工程范围

使用真实的刷新组件、布局、滚动物理、手势、设置模型、设置对话框和测试源码；真实 Hive Box、os_type 包，以及上游的 material_ui shim 和 extended_nested_scroll_view/refresh.dart。

为了避免加载整套应用与鸿蒙插件，替代了 3 个应用入口：

- `platform_utils.dart`：固定为 Windows / 非 Darwin。
- `storage_pref.dart`：提供初始设置及无关物理参数；测试在挂载前设置刷新高度和距离。新增快速起步测试提供 `Pref.quickScrollStart` 默认值，并保存、切换和恢复真实的 `quickScrollStart` 全局值。
- `storage.dart`：仅声明 `GStorage.setting`，数据仍使用真实临时 Hive Box。

因此，测试确认的是刷新组件、设置对话框和滚动物理的行为，包括精确阈值、取消、透明色、回弹通知、顶栏偏移、动态高度与起步过滤；不等同于整套鸿蒙应用已完成实机验证。

## 历史：快速滑动起步（2.1.6.2-ohos）

`0002-quick-scroll-start.patch` 在鸿蒙端默认开启“快速响应滑动起步”，把回弹滚动的二级起步门槛由 3.5 调为 1；关闭后恢复上游值，并在下次滑动生效。原有方向识别的 8/12 阈值保持不变。

- 从 GitHub 重新以 `--depth 1` 获取原始 tag，依次 `git am --3way` 应用 `0001`、`0002` 成功；得到的完整 Git tree 与实现仓库一致：`c756ea08acba91040385183c7a29df3950bc8071`。此次浅克隆仅验证补丁重放；发布工作流仍获取完整历史，以正确计算版本号。
- Flutter 3.44.9 / Dart 3.12.2 的隔离测试工程中，**42 项回归测试全部通过**：新增快速起步 18 项、既有刷新相关 24 项，失败数为 0。
- 隔离工程 `flutter analyze --no-pub lib test` 返回 `No issues found`。
- 隔离工程使用的 12 个实际源码与测试文件，和实现仓库中的对应文件逐字节一致。
- 起步测试使用真实 `ScrollPosition.drag`、滚动控制器与带时间戳的指针事件，验证 1.0/3.5 起步门槛、小步连续滚动、停顿后重新起步、关闭时与原生 Bouncing 的轨迹一致、开关下次拖动生效及 `applyTo` 保留类型和父链。
- 横向分页物理链、竖向指针起步、7 像素轻微抖动仍可点击且不滚动、边界限制及回弹阻力均有回归覆盖。未修改原有方向识别阈值。

部分 `NestedScrollView` 协调器自行创建拖动控制器，不读取该二级起步门槛。这些嵌套滚动区域可能不受补丁影响；上述测试不能用来承诺所有页面的起步手感都得到改善。

## 历史：2.1.6.2-ohos 的 GitHub 构建

用户仓库 [GitHub Actions 运行 40279655237](https://github.com/nadila-0228/PiliPlus-custom/actions/runs/40279655237) 已成功完成两个补丁下的完整依赖解析、**42 项 Flutter 回归测试**、主项目编译、未签名 HAP 生成与发布。

- 本次构建所用工具包提交：`ef641650408300cd1c7d142ff124ddc1a7895a49`。
- HAP 大小：`31,105,048` 字节；`versionCode`：`6335`。
- 已核验 HAP SHA-256：`52968680a317f8e81a9f226aa74301e65827b49461961cfc2769eaeec0e62153`。
- 构建使用 `--no-codesign`，仍需用户用自己的签名工具签名后安装。文档提交晚于上述构建提交，未改变该 HAP 对应的两个补丁或构建脚本。

## 仍需设备验证

- 设置页到实际持久化存储的整条接线；快速起步开关关闭后立即开始新滑动、重启后的设置保留。
- 鸿蒙原生顶栏、实际触摸阻尼、设备尺寸与系统版本差异。
- 快速起步在列表、横向分页或滑动区域、播放器手势中的实际响应，确认方向判断与触发刷新没有回归。
- 用户签名、覆盖安装及重启后刷新设置保留。
- 未来上游版本的补丁与工具链兼容性。

工具包 ZIP 保存源码补丁、脚本和说明；HAP 从对应的成功 Release 下载。两个补丁已在用户仓库完成真实构建，但构建成功不能替代设备上的实际触摸、签名安装和设置持久化验证。
