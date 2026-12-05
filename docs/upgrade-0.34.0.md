# 0.34.0 模板适配记录

日期：2026-12-05。模板起点 `e2dd200`（0.33.0，工作树干净），旧默认发行 0.33.0。目标是用户提供的 Windows C# 0.34.0 发行目录；本轮未使用源码做适配，未修改或编译宿主。发行身份以实际 PCK、DLL 与 `project.binary` 为准。

## 目标与输入

| 项目 | 0.33.0（旧） | 0.34.0（新） |
| --- | --- | --- |
| PCK SHA-256 | `20cc46993c3d49cb76b03d9b357c9088f817fcc340c7405e562fb9cf5c5cc677` | `6f856ff27e538a6d290737a5743a973f76c589b8aa5532013a0cd9ab58d2e8fa` |
| PlantsVsZombies.dll | `11c100f6e51cfa809a8f929109b8e0fc709fe21f86c61216763ea7b7b918d7ec` | `e79463fa9b9c564067ba28d3283fe574e7949a2bd6d1a43261bec928b06b92c1` |
| GodotSharp.dll | `c09b4a1b…c7f787e` | 同左（未变） |
| 引擎 / PCK / 条目 | 4.7.0 / v4 / 22,669 | 4.7.0 / v4 / 23,281 |
| 清单 schema / Mod API | v3 / v3 | v3 / v3（入口三方法不变） |
| `project.binary` 版本 | 0.33.0.0 | 0.34.0.0 |

PCK 差异：新增 631、删除 19、内容变化 934。删除不是下线：PeaGuardian 资源由 `Other/` 移到 `Gold/`，SlotMachine 纹理与两份 MagicBubble 效果脚本被替换/移除。新增集中在 Chapter11/HybridPark 植物、Challenge/Chapter1/Chapter5 僵尸、60 份关卡配置与 HypnoPult 等投射物。注册键与资源清单见[0.34 增量入口](wiki/updates/0.34.0.md)。

## 影响与改动

| 能力/机制 | 旧证据 | 新证据 | 影响与修改位置 | 验证结果 |
| --- | --- | --- | --- | --- |
| 发行身份 | 0.33 摘要 | 新 PCK/DLL 摘要；GodotSharp 未变 | `game-compatibility.json` 新增 0.34 条目，保留 0.33/0.32/0.31/0.30 声明 | 实际 `prepare` 通过，current=0.34、old=0.33 |
| 清单与入口 | schema/API v3 | `api.json` 与 0.33 逐个字段相同 | 无需修改 | 反射 + 构建入口检查 + 真实加载 |
| 公开成员 | 0.33 成员 | 复用目录 28 类型与 ModSystem 195 类型成员级比较：仅 `TowerDefenseManager` 增加可选参数与 6 个新方法，ModSystem 无增删 | 记录“旧二进制需重编译”；本轮未发现字段↔属性变化 | 比较覆盖范围内的静态证据；4 个示例工程重新编译 |
| 主菜单与 UI | 按钮/弹窗/主题/战斗控制/种子/金币场景摘要 | 上述场景摘要与 0.33 相同；截图可见右侧 Mod 入口与左下水壶入口（是否本版新增未比较画面） | 无模板改动；不据此宣布布局安全 | Hello World 与 FeatureLab 截图 |
| 设置 | ConfigInit 摘要 | 与 0.33 相同（Backgrounder/铲子设置不变），FeatureInit 新增 5 项 | 无需修改 | 未重跑失焦；FeatureLab 设置跨进程实测 |
| 内容与注册 | 旧注册表 | 新增 30 个包键、60 份关卡配置、新植物/僵尸/道具 | 仅记录事实，默认模板不加入 | 注册表与索引事实，未逐项运行 |
| 发射预设 | 0.33 采集 | 0.34 重新采集：速度 300、配置 1.5 秒、采样 1.425 秒、受击矩形 (-18,-37,44,70) | `origins.json` 增加 0.34；新会话校验通过 | 真实捕获 + `attack_recipe new-session` |
| 资源引用 | 7 个 `res://` 字面量 | 5 个具体资源存在、1 个目录前缀存在、1 个文档占位 | 无代码改动 | 索引比对 + 运行时加载 |

## 本轮验证

| 检查 | 结果及覆盖 |
| --- | --- |
| 工具测试 | `python -m unittest discover -s tests`：187 项通过 |
| 最小模板 | `prepare` → `catalog` → `build` → `check` 通过；包摘要 `ef619f40…b49a745`，仅 `mod.json` 与 `Runtime/ModAssembly.dll` |
| Hello World 实际运行 | 隔离用户下真实启动：`package applied`、三个 `HELLO_*` 标记、包/DLL 身份一致、退出码 0；截图可见左上角横幅与 0.34.0.0 版本 |
| FeatureLab | 12 个场景标记通过；第二进程读回 bool=false、int=75，`settingsRestartVerified=true`；包摘要 `13471b9d…99ae3f` |
| 示例编译 | FeatureLab、DragLayout、SuperGatling、AttackLab 对 0.34 引用重新编译，0 警告 0 错误 |
| 攻击采集 | 单发豌豆/普通僵尸真实采集并生成会话；`origins.json` 绑定 0.34 后 `new-session` 通过；未在浏览器确认方案 |
| 资源引用 | 7 个字面量逐个核对当前索引；PeaGuardian 移动不在模板引用内 |
| 干净玩家流程 | 见下节 |

真实运行仍保留宿主退出阶段“冻结扩展点清理需要重启”的警告（发生在 `HELLO_SHUTDOWN` 之后），不包装为无诊断运行。

## 干净玩家流程

将 274 个参与版本控制的模板文件复制到 `.work/migrations/20261205-0.34/clean-player`，排除 `.game`、`.work`、`dist`、`bin`、`obj`、`__pycache__` 与 `.git`，只提供 0.34 发行目录：

| 步骤 | 结果 |
| --- | --- |
| `prepare --game-dir <0.34 发行目录>` | 通过，23,281 条目 |
| `build` / `check` | 通过；包只含 `mod.json` 与 `Runtime/ModAssembly.dll` |
| `extract --path Asset/Config/Save/ConfigInit.json` | MD5 校验通过 |
| `runtime_test.py` | 通过：三个 `HELLO_*` 标记与包/DLL 身份一致 |

## 测试用户数据

本轮四个隔离目录分别来自 Hello World、FeatureLab、素材采集与干净副本的 `runtime_test`，路径取自各自 `identity.json`；处理后结果见迁移目录的 `test-userdata-cleanup.txt`，不按前缀批量删除、不触碰玩家日常 profile。

## 未完成与边界

- 新增的 19 个植物、6 个僵尸、4 个道具、1 个小推车与 60 份关卡只有注册表与资源事实，没有玩法、数值或平衡验收。
- 主菜单 Mod/花园入口只做截图观察，未测命中、开关条件、横竖布局或多分辨率；横幅与它们的共存未做完整布局测量。
- SuperGatling、AttackLab、DragLayout 只编译（DragLayout 另出包），未运行；FeatureLab 设置持久化只覆盖示例键。
- 未验证联机、完整存档兼容、Android、失败演出、花园制作、外部动画完整往返与所有攻击组合；`plant-placement-audio-v1` 等旧能力未重跑。
- 0.33/0.32/0.31/0.30 支持只保留已声明摘要，本轮未用对应发行重跑旧流程。

## 本地证据

原始对比在忽略提交的 `.work/migrations/20261205-0.34`（`before/` 旧基线、`pck-delta.json`、`member-diff.txt`、`analyze-prepare.log`、`prepare-0.34.log`、`catalog.log`、`build-*`/`check-*`、`runtime-*.log`、`attack-capture.log`/`attack-session-0.34*.json`、`clean-player/`）；运行轮次在 `.work/runtime/c7ca3c86e827`、`.work/runtime-feature-lab/dc67a4a4abc1`、`.work/attack-preview/capture-24a502d8` 与干净副本 `.work/runtime/c5f9eece4133`。报告与模板不包含可分发宿主内容。
