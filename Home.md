# GT-Interesting-Thing Wiki

> 欢迎来到 **GT-Interesting-Thing**（简称 **GTIT**）Wiki。本 Wiki 是面向用户的扩展 README，侧重功能说明与参数细节，必要时提供架构信息供快速预览。

---

## 模组简介

**GT-Interesting-Thing（GTIT）** 是一款 **GTNH（GregTech: New Horizons）** 整合包扩展模组，由玩家社区开发，**非官方模组**。

GTIT 围绕 GTNH 生态打造了一系列"趣味 + 实用"的内容，核心模块是 **猫猫售货机 V2**（Neko Vending Machine V2），玩家通过完成 BetterQuesting 任务获取猫猫币，再到售货机中兑换物品。模组还提供了周目轮回系统、戒指系统、浮空核心、新手礼包、InfinityCell 无限存储元件（含自有多通道「猫猫无限存储单元」）、机器静音系统等配套功能。

> ⚠️ **非官方提示**：本模组不属于 GTNH 官方推荐模组列表，使用前请确认你的整合包作者是否允许引入。本模组以 GTNH 2.9.0+ 为适配基准，向下兼容性不做保证。

---

## 版本适用矩阵

| 项目 | 版本 | 说明 |
|------|------|------|
| **GTIT 当前版本** | `v1.8.45`（文档核查基准；★R100 已发号——六项需求八片落地：插件面板 UI 整改（文字 0.8 档 / 排版修正 / 描述悬浮化）/ 通道频率档位可调（默认 5s，1~600s 档）+ 免开背包自动恢复 + 保守跳过 + 开启即首批 / 魔法使插件 Tooltip 十行全功能 / 口袋 Tooltip 描述三行化 / 全 mod 品牌尾行（GTSR 同款）/ common→gui import 归零双桥解耦；用例 243→254、lang 410→424、三条翻案入台账 §R100；★交付态 = **待实机验收**（检查表 §二十四 Z-1..Z-8 全部未做，历史 W/X/Y 挂账仍在）；★下表 GT5U / AE2 等依赖行的版本矩阵仍是 v1.8.14 期旧读数，未随本轮重核） | 方案 B3（`required-before:gregtech` + `sAfterGTPreload` + 懒加载），与 GTSR / GTSWN 对齐 |
| ★R96 交付态 | `gradle.properties:7` 已进 **1.8.41**、Tag **`v1.8.41`** 已打（Tag 提交 = HEAD = `b9c61ff`） | ★19 枚 R96 实现片提交落在 `master`（`9540a98` → `0777bda`），加发号提交 `b9c61ff` 共 20 枚；`master` 领先 `origin/master` **28** 枚 ⇒ **仍未 push**；★收束态 = 「**交付待实机验收**」（15 项实机项一项未跑，判据见仓内检查表 §二十）⇒ 本页升级插件与口袋各节按 R96 口径书写。**★无头冒烟结论已闭合（S14c 2026-09-27，取代同日「结论未闭合」的读数）**：TC **在场**与 **缺席**两条启动腿各自跑到 `Done (`、零 crash-report、零 gtit/thaumcraft NCDFE；缺席轮 `fml-server-latest.log:2187` 读得 `LateMixin 引导命中：tcPresent=false，施加 无`，且 `Loading [mixins.gtit.thaum.json]` 恰 0 行 ⇒ 「TC 不在则整 mod 不加载」这一类 S11 原始缺陷已运行期证否。**未闭合的是功能生效面**（启动绿 ≠ 吸晶/护盾/充能真生效，仍全压在那 15 项实机项上）。**★一处读数落差已同批翻新**（主代理执行，取代 S13c 登记的「仍停在 R95 / v1.8.40」）：上一行核查基准与 `plan/_taskpack/verify-pocket.sh` 的四处「本轮号 / 本轮版本」钉值（`:1940`、`:1947`、`:1948`、`:1978`）一并进到 R96 / v1.8.41；★翻新的只是这一族 token，R94/R95 各节自身判据与其覆盖链/原位作废读数未动，详见台账 §R96 ⑭ 第 8 条 |
| **GTNH 整合包** | `2.9.0+` | 必须为 2.9.0 及以上版本，2.8.x 不再适配 |
| **GregTech5Unofficial** | `5.09.54.20`（beta-2） | GTIT 依赖的 MTE 基类与 MaterialRegistry 接口来源 |
| **Minecraft** | `1.7.10` | 标准 GTNH 运行环境 |
| **Forge** | `1.7.10-10.13.4.1614`（GTNH 推荐） | GTNH 标准 Forge 版本 |
| **Java** | `Java 8+`（推荐 Java 21 通过 Angelica 启动） | 与 GTNH 一致 |

### 硬依赖

| 依赖 | 用途 | 加载顺序约束 |
|------|------|-------------|
| `gregtech` | MTE 基类、MaterialRegistry、OreDict 统一 | `@Mod(required-before:gregtech)` 保证 GTIT preInit 早于 GT preInit |
| `Baubles-Expanded` | 戒指栏扩展（2 → 10 槽位） | preInit 阶段调用 `tryAssignSlotsUpToMinimum("ring", 10)` |
| `VendingMachine` | 仅 `VendingMachineBlocks.casingBlock` 与 `MTEVendingUplinkHatch`（轻度依赖） | 懒加载避免 `<clinit>` 跨 mod 时序冲突 |
| `AppliedEnergistics2`（GTNH，rv3-beta-1050-GTNH） | InfinityCell 注册、多通道槽位登记 mixin、猫猫机 ME Uplink 连接 | postInit 注册 `ICellHandler`；`@LateMixin` 条件施加 AE2 mixin |
| `BetterQuesting`（GTNH） | 猫猫币获取来源、交易 BQ 锁定 | `@Optional.Method(modid="betterquesting")` |
| `GTNHLib` | 团队数据 API（TeamManager / TeamDataRegistry） | init 阶段注册 `NekoTeamData` |

---

## 模块速览

| 模块 | 一句话简介 | 关键物品/方块 | Wiki 页面 |
|------|-----------|--------------|----------|
| 🐱 **猫猫售货机 V2** | 通过 BQ 完成获取猫猫币、兑换物品的多方块机器 | Neko Vending Machine V2（metaID=14610） | [Neko-Vending-Machine](Neko-Vending-Machine.md) |
| 💰 **交易系统** | 独立交易数据库、团队钱包、BQ 条件锁定 | NekoTradeDatabase / NekoWallet | [NekoVM-Trades](NekoVM-Trades.md) |
| 🖥️ **界面与标签页** | 5 个默认标签页、搜索/排序/收藏、动态显示 | NekoVMGuiV2 | [NekoVM-GUI](NekoVM-GUI.md) |
| 🔒 **BQ 集成与冷却** | 任务完成解锁交易、冷却时间团队播报 | NekoBqBridge / NekoNotificationScheduler | [NekoVM-BQ-and-Cooldown](NekoVM-BQ-and-Cooldown.md) |
| ⚙️ **配置文件** | 4 个 JSON 配置文件，支持热重载 | `config/gtit/*.json` | [NekoVM-Config](NekoVM-Config.md) |
| 💍 **戒指系统** | 8 枚功能戒指，扩展 Baubles 栏到 10 槽 | RingDistantGrasp 等 8 个子类 | [Rings](Rings.md) |
| ☁️ **浮空核心** | 创造飞行（饥饿/电力消耗）、探矿核心 | FloatCore / ElectricFloatCore / TelekinesisOreScannerCore | [Float-Cores](Float-Cores.md) |
| 🎁 **新手礼包** | 首次登录发放宝箱，必中 + 随机物品 | StarterGift | [Starter-Gift](Starter-Gift.md) |
| 📦 **InfinityCell** | AE2 无限存储元件：自有多通道「猫猫无限存储单元」+ 两枚 `[OLD]` 旧元件 | ItemNekoInfinityStorageUnit / ItemInfinityStorageCell / ItemInfinityStorageFluidCell | [Infinity-Cell](Infinity-Cell.md) |
| 👝 **猫猫次元口袋** | 束口袋随身容器：135 格库存（★9 列 × 15 行）+ 18 流体槽 + TC4 蒸馏 + 72 格源质盘 + 跨维度灌仓（内容全在物品 NBT）+ ★R95 五格升级插件 + ★★R96 开关层与配置面板（五型左键开同一面；光泽只表达「有插件开着 ∨ 正在作业」）、20M/**2G** 双轨、堆叠 ×16（★五条手势腿不对称：放得进 1024、取出仍是 64/趟）、磁力三态名单 72 格、通道常开、★第五型改名「魔法使」（1 秒蒸馏 + 六元始各 500 元素容量 + 四模式 + ★六枚条件 mixin 接神秘时代）、★可穿戴 bauble（UNIVERSAL）+ B 键 + 穿戴后潜行空手右击抽液| ItemNekoDimensionPocket | [Neko-Dimensional-Pocket](Neko-Dimensional-Pocket.md) |
| 🔇 **静音系统** | GT5 机器工作音静音，含额外静音锅炉/管道 | MuteConfig + 6 个 Mixin | [Sound-Mute](Sound-Mute.md) |
| 🛠️ **指令系统** | `/gtit gift` 与 `/gtit nekovm` 两个子命令组 | GTITGiftCommand | [Commands](Commands.md) |
| 🔌 **整合资产 API** | 三方 mod 注册贸易组/抽奖组资产（Java 直调 / IMC / jar 清单） | NekoTradeIntegrationAPI / LotteryIntegrationAPI | [integration-assets-api](integration-assets-api.md) |
| 🔁 **周目轮回** | 寄存物品 → 确认轮回 → 升天删档 → 新世界逐件发放奖励（仅单机） | ReincarnationCrystal | [Reincarnation](Reincarnation.md) |

---

## 快速导航（按身份分组）

### 🎮 普通玩家

如果你只想在服务器/整合包中游玩，按以下顺序阅读：

1. **[安装与兼容](Installation-and-Compatibility.md)** — 把 jar 放对位置就行
2. **[新手礼包](Starter-Gift.md)** — 第一次进服会自动获得什么
3. **[猫猫售货机总览](Neko-Vending-Machine.md)** — 怎么造一台售货机
4. **[交易系统](NekoVM-Trades.md)** — 怎么用猫猫币换东西
5. **[界面与标签页](NekoVM-GUI.md)** — 售货机 GUI 怎么操作
6. **[戒指系统](Rings.md)** — 8 枚戒指都有什么效果
7. **[浮空核心](Float-Cores.md)** — 飞行饰品怎么用
8. **[周目轮回](Reincarnation.md)** — 寄存、删档开新周目与奖励发放
9. **[猫猫次元口袋](Neko-Dimensional-Pocket.md)** — 三个功能键（中键绑定 / alt+左 记忆 / alt+右 阻拦上传）与随身灌仓
10. **[FAQ](FAQ.md)** — 遇到问题先看这里

### 🛡️ OP / 服主

如果你要管理服务器上的 GTIT 配置，重点关注：

1. **[安装与兼容](Installation-and-Compatibility.md)** — 服务端配置
2. **[指令系统](Commands.md)** — `/gtit gift` 与 `/gtit nekovm` 全套指令
3. **[配置文件详解](NekoVM-Config.md)** — 4 个 JSON 配置文件的字段说明
4. **[BQ 集成与冷却](NekoVM-BQ-and-Cooldown.md)** — 如何用 BQ 任务锁定交易
5. **[新手礼包](Starter-Gift.md)** — 如何修改必中/随机物品、重置玩家领取状态
6. **[静音系统](Sound-Mute.md)** — 减轻服务器玩家机器噪音困扰
7. **[猫猫次元口袋](Neko-Dimensional-Pocket.md)** — 口袋的通道前置与「背包任意格都工作（★R95 摘掉主手门控）」「升级插件放入即固化、不可取出」「★★R96：**关掉某一型不退回插件**、★**图标光泽分不出是哪几型**（要看状态必须左键开配置面板）」「★**堆叠 ×16 放得进但取出一趟只有 64**（设计裁定，不是 bug）」「★**没装神秘时代则魔法使接 TC 的三条腿自然不存在**」「★穿戴后落盘位置变成三处（`.dat` / `.baub` / 区块）」这类玩家咨询高频项
8. **[FAQ](FAQ.md)** — 常见运维问题

### 📦 整合包作者

如果你要把 GTIT 加入自己的整合包，重点关注：

1. **[安装与兼容](Installation-and-Compatibility.md)** — 依赖检查、加载顺序
2. **[架构预览](Architecture-Overview.md)** — 包结构、Mixin 清单、数据流（开发向）
3. **[配置文件详解](NekoVM-Config.md)** — 默认配置与定制
4. **[交易系统](NekoVM-Trades.md)** — 如何设计交易条目
5. **[BQ 集成与冷却](NekoVM-BQ-and-Cooldown.md)** — 与 BQ 任务联动
6. **[InfinityCell](Infinity-Cell.md)** — 是否引入（影响 AE2 经济）
7. **[指令系统](Commands.md)** — 自动化脚本可调用的指令
8. **[整合资产 API](integration-assets-api.md)** — 为三方 mod 注册贸易组/抽奖组资产
9. **[周目轮回](Reincarnation.md)** — 删档机制提示与任务书"新周目"体验配合
10. **[猫猫次元口袋](Neko-Dimensional-Pocket.md)** — 与无限元件配套；★蒸馏依赖 TC4 在场、源质通道依赖 AE2 容器契约实现

---

## 完整文档目录

共 **18 篇** Wiki 文档，按阅读顺序排列：

| # | 文档 | 内容定位 |
|---|------|---------|
| 1 | **Home.md**（本页） | 首页导航 |
| 2 | [Installation-and-Compatibility.md](Installation-and-Compatibility.md) | 安装步骤、依赖矩阵、加载顺序、与 GTNH 子模组兼容性 |
| 3 | [Neko-Vending-Machine.md](Neko-Vending-Machine.md) | 售货机方块、多方块结构、合成配方、激活条件 |
| 4 | [NekoVM-Trades.md](NekoVM-Trades.md) | 交易条目模型、猫猫币/闪烁猫猫币、钱包（个人/团队）、配置示例 |
| 5 | [NekoVM-GUI.md](NekoVM-GUI.md) | GUI 布局、5 标签页、搜索/排序/收藏、ME Uplink 连接、BGM |
| 6 | [NekoVM-BQ-and-Cooldown.md](NekoVM-BQ-and-Cooldown.md) | BQ 任务解锁、冷却时间、团队播报、收藏追踪 |
| 7 | [NekoVM-Config.md](NekoVM-Config.md) | `nekovm_trades.json` / `nekovm_pages.json` / `gift_config.json` / `gtit_mute.json` 字段详解 |
| 8 | [Rings.md](Rings.md) | 8 枚戒指效果、叠加规则、Baubles 栏扩展 |
| 9 | [Float-Cores.md](Float-Cores.md) | 浮空核心 / 电力浮空核心 / 念力共振探矿核心 |
| 10 | [Starter-Gift.md](Starter-Gift.md) | 新手宝箱、登录发放、配置修改、领取状态重置 |
| 11 | [Reincarnation.md](Reincarnation.md) | 周目轮回：寄存/确认/删档流程、奖励逐件拾取、行与列进度解锁 |
| 12 | [Infinity-Cell.md](Infinity-Cell.md) | 多通道「猫猫无限存储单元」+ 两枚 [OLD] 旧元件、参数、(UUID,通道) 外部化存储、AE2 单槽限制与 mixin |
| 13 | [Sound-Mute.md](Sound-Mute.md) | 静音配置、机器覆盖范围、Mixin 行为 |
| 14 | [Commands.md](Commands.md) | `/gtit gift` / `/gtit nekovm` 子命令、Tab 补全 |
| 15 | [Architecture-Overview.md](Architecture-Overview.md) | 包结构、关键类索引、Mixin 清单、数据流（开发向，给 agent 读） |
| 16 | [FAQ.md](FAQ.md) | 常见问题与故障排查 |
| 17 | [integration-assets-api.md](integration-assets-api.md) | 三方 mod 注册贸易组/抽奖组资产（Java 直调 / IMC / jar 清单三通道） |
| 18 | [Neko-Dimensional-Pocket.md](Neko-Dimensional-Pocket.md) | 猫猫次元口袋：三栏布局、三个功能键与角标口径、源质两档粒度（通道 1 点 / 取瓶 8 点）、256 与 64 的两条常量、放置即配置、常驻文字像素账（两档字号）、★Shift 只搬一格、★流体出格单向门、★元件+维度在右栏常驻行、★左段 112×96（按钮压底 + 说明块 60px）、★R95 五型升级插件与五效果 + 背包任意格续作、真实槽 225、★★R96 重写：开关层（`upgradesOff` off-mask + 两条关闭守卫）、五型左键共用的配置面板与「光泽分不出型」、20M/**2G**（★撤销 16G 与「超 int 顶收 0」）、堆叠**五条手势腿的逐条定性**（★不承诺全手势 1024）、磁力**三态名单 72 格**、★第五型改名「魔法使」（**1 秒**蒸馏 + 六元始各 500 的元素容量 + 四模式 + ★结晶模式改判「只读不产」的一半）、★六枚条件 mixin 接神秘时代（缺席即不施加）、★可穿戴 bauble + B 键 + 九行被动双挂 + 穿戴抽液 |

---

## 参考资源链接

### 模组内部资源

| 资源 | 路径 | 用途 |
|------|------|------|
| 模组源码 | `src/main/java/com/miaokatze/gtit/` | 主源码目录 |
| Mixin 源码 | `src/mixin/java/com/miaokatze/gtit/mixin/` | Mixin 实现 |
| 资源文件 | `src/main/resources/assets/gtit/` | 材质、语言文件、声音 |
| Mixin 配置 | `src/main/resources/mixins.gtit.json` | ★被 jar manifest **无条件施加**的那一份（★手写了 12 条类名：`mixins` 3 + `client` 9） |
| Mixin 配置（条件） | `src/main/resources/mixins.gtit.ae2.json` / ★`mixins.gtit.thaum.json`（R96 新增） | ★两份都**只声明 package**、类清单住在 loader 的**代码**里（`GtitLateMixinLoader` / `GtitThaumLateMixinLoader`），走 `@LateMixin` 按已加载 mod **条件施加** ⇒ ★神秘时代缺席时 TC 那六枚一条都不注入、也不报错 |
| 模组元数据 | `src/main/resources/mcmod.info` | 模组依赖声明 |

### 项目内开发文档

| 文档 | 路径 | 内容 |
|------|------|------|
| 模块总结 | `plan/sum/00_VM_Original_sum.md` ~ `13_MDK_Fix_sum.md` | 各模块开发细节总结（v1.6.35 核查修正） |
| 可复用方法签名 | `plan/method/方法类群.md` | 跨模块复用的通用方法签名 |
| 版本变更目录 | `plan/UpdateCatalog/1.5.13.md` ~ `1.6.34.md` | 每个版本的变更说明 |
| MDK 修复调研 | `plan/MDK_FIX.md` | 基准 MDK 配置问题与修复方案 |
| Workflow 记录 | `plan/workflow/v*.md` | 跨会话状态记录 |

### 外部参考库

| 库 | 本地路径 | 用途 |
|----|---------|------|
| GT5-Unofficial | `D:\CodeMIAO\Source_Code_Reference_Collection\GT5-Unofficial-5.09.54.20` | GT5U 源码参考（beta-2，以此为准） |
| Nuclear-Control-2 | `D:\CodeMIAO\Source_Code_Reference_Collection\Nuclear-Control-2.7.10` | GTNH 子模组参考 |
| Applied-Energistics-2-Unofficial | `D:\CodeMIAO\Source_Code_Reference_Collection\Applied-Energistics-2-Unofficial-rv3-beta-1000-GTNH` | AE2 GTNH 源码参考 |
| BetterQuesting | `D:\CodeMIAO\Source_Code_Reference_Collection\BetterQuesting-3.8.72-GTNH` | BQ GTNH 源码参考 |
| BuildCraft | `D:\CodeMIAO\Source_Code_Reference_Collection\BuildCraft-7.1.61` | BuildCraft 源码参考 |
| GTNHLib | `D:\CodeMIAO\Source_Code_Reference_Collection\GTNHLib-0.11.24` | GTNHLib 团队 API 参考 |
| OpenModularTurrets | `D:\CodeMIAO\Source_Code_Reference_Collection\OpenModularTurrets-2.4.5` | OT 源码参考 |
| VendingMachine | `D:\CodeMIAO\Source_Code_Reference_Collection\VendingMachine-0.4.95` | VM 模组源码参考（轻度依赖） |

---

## 版本历史要点

GTIT 经过多个版本迭代，关键里程碑：

| 版本 | 重要变更 |
|------|---------|
| `v1.5.x` | 猫猫售货机 V1（继承 VM mod）、新手礼包、戒指系统初版 |
| `v1.6.0` | 骨架功能（签到/抽奖/成就） |
| `v1.6.4~1.6.5` | V2 主题冲突修复、材质修复 |
| `v1.6.6~1.6.9` | V2 完整 GUI 重构、outputBuffer 队列架构 |
| `v1.6.19` | V1 代码彻底删除，V2 独立运行 |
| `v1.6.20` | metaID 继承、配方改为无序合成 |
| `v1.6.21~1.6.23` | ME Uplink 连接功能、粒子动画 |
| `v1.6.24~1.6.29` | ME 粒子动画 5 次迭代修复与优化 |
| `v1.6.28` | 物品下落时序分档 + 冷却完毕团队播报 |
| `v1.6.30` | MDK 基准修复（根因 A/C/E/F） |
| `v1.6.33` | 方案 D：NEKO_STRUCTURE_DEFINITION 懒加载 |
| `v1.6.34` | **方案 B3**：`required-before:gregtech` + `sAfterGTPreload` + 懒加载，与 GTSR/GTSWN 对齐 |
| `v1.8.x` | 周目轮回系统持续演进（跨存档奖励、GUI 贴图化、连掷解锁）；`v1.8.13/14` 奖励逐件拾取演出（末段 15% 拾取、末段 20% 停拖尾） |

> 完整版本历史见 `plan/UpdateCatalog/` 目录下对应版本号的 md 文件。

---

## 反馈与贡献

- 发现 Bug 或有功能建议：请通过 GTNH 社区渠道反馈
- 开发者文档：参考 [Architecture-Overview.md](Architecture-Overview.md) 与 `plan/sum/` 目录
- 本 Wiki 由 agent 维护，数值以代码核查为准（v1.8.14）

---

*最后更新：v1.8.14 · 文档核查基准：v1.8.14（InfinityCell 一节已按 v1.8.26 重新核查，其余页面基准未变）*
