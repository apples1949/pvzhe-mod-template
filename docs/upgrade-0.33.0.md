# 0.33.0 模板适配记录

日期：2026-11-21。模板起点 `3c85175`，工作树干净，旧默认 Windows C# 0.32.0。本轮使用用户提供的 0.33 发行目录，源码 main `d7545d3f39` 仅辅助分析；源码目录已有未提交工程/导出设置等修改，未切分支、修改或编译宿主。发行身份以实际 PCK、DLL 与 project.binary 为准，不用源码配置或目录名称代替。

## 输入与影响

| 项目 | 0.32 → 0.33 | 模板处理 |
| --- | --- | --- |
| 发行版本 | project.binary 0.33.0.0；PCK/DLL 摘要见[增量 Wiki](wiki/updates/0.33.0.md) | game-compatibility.json 新增准确摘要；0.32/0.31/0.30 声明保留 |
| 引擎与入口 | Godot 4.7.0、.NET 9、schema/API v3；api.json 与旧版相同 | 默认 Hello World 入口与清单无需改动 |
| 导出组织 | 条目 28,386 → 22,669；新增6,861/删除12,578/变化132，大量内部导出/映射改为逻辑路径文本资源 | PCK/缓存工具已支持直接路径；PCK Skill 补定位规则，不复制宿主资源 |
| 复用目录 | 6 组件、28 类型仍存在；DialogManager/Base 新增预备/保留/激活成员 | 重新 catalog，既有提示框配方不变；预备分支静态记录 |
| 公开方法 | GetPacketSprite/GetPacketSpriteScene 增加 bool builtInOnly=false | 记录旧二进制需重编译；模板/示例编译成功，无需兼容反射分支 |
| 加载失败 | 旧字段预检；失败 Mod 及必需依赖方可自动停用 | 排障参考提醒核对报告/启用状态，不重复启动失败包 |
| UI 占位 | 主按钮、CoinBank、战斗控制与种子栏场景摘要未变，但 CoexistHud 新增 ShovelBottomRight 独立铲子开关 | Wiki/scene-fit 补新动态条件，不把右下当空区；完整布局 GUI 另验 |
| 战斗结束 | 失败演出/战场冻结与生命周期取消；胜利仍允许原战场行为继续 | Wiki 记录语义，FeatureLab 胜利实测；失败专项未测 |
| 动画 | RegisterPlaybackFollower 新公开接口，同步播放与空间跟随不同 | reanim 参考链接到增量；不在升级中重写旧角色 |
| 弹药 | blockedEventList、静态 projectileTexture 与保存恢复路径 | projectile 参考优先评估宿主能力，实际拦截/读档待验 |
| 社区更新 | 启动提示限游戏本体，Mod 管理收集已安装包并按 postId/version 检查 | community-updates 补说明；不伪造在线更新通知 |
| 设置 | ConfigInit 新增铲子配置，Backgrounder 规则不变 | test-session 更新沿用依据，不以整个配置摘要改变推断后台策略改变 |
| 攻击预设 | 五种参考植物30份发行资源与0.32源码基线换行规范化后相同；重新采集单发豌豆/普通僵尸 | origins.json 添加0.33身份；旧素材不沿用，新会话校验通过 |

Wiki 只新增一份简短增量入口，当前索引直接路由到有效旧正文及本轮覆盖说明；没有复制整套版本 Wiki，旧实测标签保持原范围。源码新增花园场景/玩法属于宿主内容增量，本轮未将其包装成已验收的 Mod 花园 SDK。

## 验证结果

| 检查 | 结果与边界 |
| --- | --- |
| 环境 | 未支持发行先 analyze-only，旧报告另存；实际 prepare 后 current=0.33、old=0.32，重复 prepare 复用当前槽 |
| 工具测试 | origins 更新后全套187项通过；7份相关Skill格式检查、变更文档160个本地链接与git diff --check通过 |
| Hello World | prepare/catalog/build/check 通过，0警告0错误；真实隔离启动、宿主 applied、三个 HELLO 标记及当前 DLL 摘要一致，截图可见横幅及0.33.0.0版本 |
| FeatureLab | build/check及12项运行标记通过，原版提示框、设置、Mod关卡、阳光350、两次真实死亡/击杀2及胜利；第二进程 bool=false、int=75 恢复，settingsRestartVerified=true |
| 示例编译 | DragLayout、SuperGatling、AttackLab 对0.33引用重新编译，0警告0错误；这三者没有专项运行结论 |
| 攻击参考 | 豌豆速度300、配置间隔1.5秒、5次出弹平均间隔约1.4083秒；网格(260,75)、9×5、单元80×98；普通僵尸受击矩形(-18,-37,44,70)。新素材与 attack_recipe new-session 校验通过，无玩家确认/采用 |
| 干净玩家流程 | 272份跟踪模板文件复制到独立工作目录，不给源码或旧.work；只提供发行目录，prepare/build/check/真实runtime_test通过 |
| 打包 | 默认仅 mod.json 与 Runtime/ModAssembly.dll；FeatureLab另含自己的关卡JSON，不含游戏DLL、PCK或原版素材 |

本轮 Hello World 包摘要 `fb03dd7252bd8f4c939bf663c5a9aab0d52a57e028d836b304a7c5c194736a38`；FeatureLab `178d5101cf266ea63e884d964e1331188760c4510559ba94433ed7ba943966b3`；干净副本 `780a49704479f7b9a7a65feaf0638bc8801a205ce6164e7b5f7415b868e1e041`。各自运行日志与各自包/DLL绑定，不跨副本套用摘要。

退出阶段仍记录宿主冻结扩展点清理“需要重启”警告，不包装为无诊断运行。测试按既有驱动使用程序化按钮事件与宿主命令，不证明系统鼠标、音效或自然通关。

## 本地证据与边界

证据留在忽略提交的 `.work/migrations/20261121-0.33/`，包含旧报告before、独立发行分析、PCK差异、资源对照、catalog成员差异、构建/工具测试、采集会话及clean-player。运行轮次为 `.work/runtime/423dfe9af0e9`、`.work/runtime-feature-lab/ac4c2816a25f`、`.work/attack-preview/capture-cda76b55/runtime` 和干净副本 `.work/runtime/834a7c7a95fd`。图片与宿主内容不进入Git。

四份本轮隔离用户目录按各轮 identity.json/userdata-path.txt 登记，结束后逐项核对、归档与清理，记录见迁移目录的 userdata-preview.json/cleanup-result.json；没有按Test前缀批量删除，未操作日常存档。干净副本另经 runtime_storage preview/clean 检查，没有额外的.work发行副本可回收；其单槽.game保留作本轮复现环境，日志、截图和pmod保留。

未验证：完整横/竖UI与铲子/金币/卡槽组合、失败演出、花园制作、外部动画完整往返、新弹药拦截/保存恢复、所有攻击组合、社区联网更新、联机与完整存档。0.32/0.31/0.30 支持保留原摘要及历史证据，本轮没有重跑旧版，也不宣传新编译包自动跨版兼容。
