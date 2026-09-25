> [返回首页](Home.md)

# 安装与兼容性

> 本页介绍 GT-Interesting-Thing（GTIT）的安装环境要求、依赖关系、加载时序与已知兼容性修复，并提供常见安装问题的排查指引。普通玩家只需把 jar 放进 `mods` 目录即可，服主 / 整合包作者请重点关注加载顺序与可选依赖。

---

## 1. 环境要求

| 项目 | 版本 | 说明 |
|------|------|------|
| **GTNH 整合包** | `2.9.0+`（beta-1 及以上） | 必须为 2.9.0 及以上版本，2.8.x 不再适配 |
| **GTIT** | `v1.6.34+` | 方案 B3（`required-before:gregtech` + `sAfterGTPreload` + 懒加载），与 GTSR / GTSWN 对齐 |
| **Minecraft** | `1.7.10` | 标准 GTNH 运行环境 |
| **Forge** | `1.7.10-10.13.4.1614`（GTNH 推荐） | GTNH 标准 Forge 版本 |
| **Java** | `Java 21`（通过 jabel / Angelica 启动） | 与 GTNH 2.9.0 一致；Java 8 字节码兼容 |
| **GregTech5Unofficial** | `5.09.54.20`（beta-2） | GTIT 依赖的 MTE 基类与 MaterialRegistry 接口来源 |

> ⚠️ **GTNH 2.8.x 不再适配**：GTIT v1.6.x 系列基于 2.9.0 适配，2.8.x 缺少 GT5U 新 API 与 Angelica 兼容性。

---

## 2. 依赖关系表

| 依赖 | 必需性 | 说明 |
|------|--------|------|
| **GregTech（GT5U 5.09.54.20）** | 必需 | 核心依赖，`@Mod required-before:gregtech`，提供 MTE 基类、MaterialRegistry、OreDict 统一 |
| **GTNHLib** | 必需 | 团队系统（`TeamManager` / `TeamDataRegistry`）、配置管理、`NekoConfirmationDialog` 复刻来源 |
| **Baubles-Expanded** | 必需 | 戒指栏扩展（2 → 10 槽位），`preInit` 阶段调用 `tryAssignSlotsUpToMinimum("ring", 10)` |
| **VendingMachine mod** | 必需（轻度依赖） | 猫猫售货机使用其 `VendingMachineBlocks.casingBlock` 与 `MTEVendingUplinkHatch`，懒加载避免 `<clinit>` 跨 mod 时序冲突 |
| **IC2** | 必需 | 电力浮空核心的电力物品基础（最大 32,000,000 EU、LV 电压等级） |
| **AE2（rv3-beta-1050-GTNH）** | 可选 | InfinityCell 功能与多通道槽位登记 mixin、猫猫售货机 ME Uplink 连接 |
| **BetterQuesting** | 可选 | 猫猫售货机 BQ 任务门控、猫猫币获取来源（`@Optional.Method(modid="betterquesting")`） |
| **VisualProspecting** | 可选 | 念力共振探矿核心的地图联动（未安装时使用会失败并提示玩家安装） |

> 📌 **可选依赖缺失行为**：
> - **AE2 未安装**：InfinityCell 不注册（`ICellHandler` 注册在 postInit），三枚 AE2 mixin 由 `@LateMixin` 条件施加自动跳过（`getMixins` 收到的是 **FML modId `appliedenergistics2`**，不是包名 `appeng`），旧元件迁移提醒调度器也不注册；猫猫售货机的 ME Uplink 仓门不可用，GUI 中 ME 输出模式开关折叠隐藏。
> - **BetterQuesting 未安装**：BQ 任务门控失效（`@Optional.Method` 不触发），所有交易默认通过 BQ 检查（安全回退，返回 `true`）。
> - **VisualProspecting 未安装**：探矿核心无法扫描，使用时提示玩家安装。

---

## 3. 加载时序说明（方案 B3）

GTIT 采用 **方案 B3**（v1.6.34）确保与 GregTech 的加载顺序正确，避免机器注册时机导致的配方丢失问题。

### 3.1 三步组合修复

| 步骤 | 实现 | 作用 |
|------|------|------|
| **1. `@Mod` 改 `required-before:gregtech`** | `GTInterestingThing.java` 第 29 行 | 保证 GTIT `preInit` 早于 GT `preInit` 执行 |
| **2. 队列改 `sAfterGTPreload`** | `CommonProxy.java` 第 125-152 行 | 机器注册 Runnable 在 GT `preInit` 末尾消费（GT `Init` 阶段尚未开始），GTIT MTE 会被 GT5U `Init` 阶段的 `registerUnificationEntries` / `GTItemIterator` / `FuelLoader` 等统一处理正常覆盖 |
| **3. 保留懒加载** | `MTENekoVendingMachineV2.NEKO_STRUCTURE_DEFINITION` | `static final` 直接初始化 → 懒加载，`<clinit>` 不再访问跨 mod Init 产物（`VendingMachineBlocks.casingBlock`），类加载安全 |

### 3.2 方案 B3 时序图

```
1. GTIT preInit（@Mod required-before:gregtech 保证 GTIT 先于 GT preInit）
   → 注入 Runnable 到 GregTechAPI.sAfterGTPreload 队列
2. GT preInit 内部初始化
3. GT preInit 末尾：执行 sAfterGTPreload 队列（GTMod.java:342-344）
   → GTIT MTE 注册完成（此时 GT5U Init 阶段尚未开始）
4. GT init：registerUnificationEntries / GTItemIterator / FuelLoader 等统一处理
   → GTIT MTE 正常被这些处理覆盖（不再错过）
5. GTIT init
6. GT postInit
7. GTIT postInit：注册配方（机器早已就绪）
```

### 3.3 与 GTSR / GTSWN 对齐

方案 B3 与 **GTSR v1.7.22** / **GTSWN v1.5.19** 完全一致，三个 mod 使用统一修复策略，可放心共存。

### 3.4 历史失败方案（仅作背景了解）

| 版本 | 方案 | 失败原因 |
|------|------|---------|
| `v1.6.31` | B3-修正1（构造函数 + `sAfterGTPreload`） | `MTENekoVendingMachineV2.<clinit>` 硬访问 `VendingMachineBlocks.casingBlock`（VM Init 产物），此时 VM Init 未开始 → NPE |
| `v1.6.32` | C1（`sAfterGTPostload`） | MTE 构造函数检查 `sPostloadStarted` 必须为 false，而 `sAfterGTPostload` 在 PostInit 阶段执行时该值为 true → `IllegalAccessError` |
| `v1.6.33` | D（懒加载 + `sAfterGTLoad`） | 解决了 `<clinit>` NPE，但 MTE 注册时机仍在 GT5U Init 末尾，错过 `registerUnificationEntries` → 部分 OreDict 配方丢失 |

> 📌 **关键认知**：根因 B 的真正解决方案是**懒加载**（避免 `<clinit>` 访问跨 mod Init 产物），而非单纯更换队列。`sAfterGTPreload` 是最佳选择（构造函数检查通过 + 配方注册时机正确 + GT5U Init 统一处理覆盖）。

---

## 4. 已知兼容性修复（用户视角）

GTIT 在历史版本中修复了多个兼容性问题，用户侧表现为"装了就不崩""多方块/物品正常出现"。

### 4.1 AE2 崩溃修复（v1.5.3）

| 项目 | 内容 |
|------|------|
| **崩溃现象** | 打开 AE2 终端（如 `GuiCraftingTerm`）时 `java.lang.AbstractMethodError` |
| **根因链** | Angelica 将 `GuiScreen.drawHoveringText` 改为 `abstract` → AE2 `AEBaseGui` 继承后 `super.drawHoveringText` 调用已 abstract 方法 → 子类 `GuiMEMonitorable` 类链接阶段判定未实现 → CraftingTweaks 触发崩溃 |
| **修复方式** | Mixin 直接拦截 `GuiScreen` 的 3 参数 `func_146283_a` 与 4 参数 `drawHoveringText`，HEAD cancellable，内联 `renderTooltipDirect`（MC 1.7.10 原版逻辑） |
| **用户视角** | 装了 GTIT 后打开 AE2 终端不再崩溃 |
| **Mixin 类** | `MixinAEBaseGuiDrawHoveringTextFix`（仅客户端） |

### 4.2 MDK 基准修复（方案 B3，v1.6.34）

| 项目 | 内容 |
|------|------|
| **现象** | 部分用户游玩中部分配方无法加载（依赖 OreDict 统一的配方极个别丢失） |
| **根因** | GTIT 机器注册时机在 GT5U `Init` 末尾，错过 `registerUnificationEntries` 等统一处理 |
| **修复方式** | 方案 B3：`required-before:gregtech` + `sAfterGTPreload` 队列 + 懒加载（详见第 3 节） |
| **用户视角** | 猫猫售货机、戒指、InfinityCell 等多方块/物品正常出现，所有配方正常加载 |

### 4.3 用户侧表现总览

| 修复项 | 用户视角表现 |
|--------|------------|
| AE2 崩溃修复 | 打开 AE2 终端不崩溃 |
| MDK 基准修复 | 猫猫售货机方块正常出现，所有配方可合成 |
| 懒加载结构定义 | 服务器启动不卡死、不报 NPE |
| AE2 Mixin 兼容 | 与 Angelica 共存无冲突 |

---

## 5. 常见安装问题排查

### 5.1 找不到猫猫售货机？

**现象**：在创造模式物品栏或 NEI 中找不到猫猫售货机方块（`gtit.neko_vending_machine`，metaID=14610）。

**排查步骤**：

1. **检查加载顺序**：确认 GTIT 在 `mods` 目录中，且使用 v1.6.34+（方案 B3）。
2. **确认 VendingMachine mod 已安装**：猫猫售货机的结构外壳（`Tin Item Pipe Casing`）来自 VendingMachine mod 的 `VendingMachineBlocks.casingBlock`。
3. **查看服务器日志**：搜索 `GTIT` 或 `NekoVendingMachine` 关键字，确认 `preInit` / `sAfterGTPreload` 队列消费是否成功。
4. **确认 GTNH 版本**：必须为 2.9.0+，2.8.x 不再适配。

### 5.2 戒指栏没扩展到 10 个？

**现象**：装备戒指时只能装 2 枚，Baubles 栏没有扩展到 10 槽。

**排查步骤**：

1. **确认 Baubles-Expanded 已加载**：检查 `mods` 目录与启动日志。
2. **检查 GTNHLib**：Baubles-Expanded 依赖 GTNHLib 的 API。
3. **preInit 时序**：GTIT 在 `preInit` 阶段调用 `tryAssignSlotsUpToMinimum("ring", 10)`，若 Baubles-Expanded 未就绪则保持原 2 槽（不会崩溃，但扩展失败）。

### 5.3 探矿核心无地图标记？

**现象**：使用念力共振探矿核心右键后，没有生成旅行地图标记。

**排查步骤**：

1. **确认 VisualProspecting 已安装**：探矿核心的扫描结果通过 `VisualProspecting_API` 上传到旅行地图，未安装时使用会失败并提示玩家安装。
2. **检查扫描模式**：默认为矿石模式（`MODE_ORES = 0`），`Shift + 右键` 切换到流体模式（`MODE_FLUIDS = 1`）。
3. **检查饥饿值**：扫描消耗 6 点饥饿值，饥饿不足时无法扫描。

### 5.4 InfinityCell 不工作？

**现象**：将 InfinityCell 插入 ME 网络后无反应，无法存储物品。

**排查步骤**：

1. **确认 AE2 已安装**：InfinityCell 的 `ICellHandler` 注册在 postInit 阶段，依赖 AE2 API。AE2 未安装时 InfinityCell 不注册。
2. **检查 AE2 版本**：编译钉版为 `rv3-beta-1050-GTNH`。
3. **检查多通道 mixin 是否施加**：启动日志需有 `[gtit] LateMixin 引导命中：ae2Present=true，施加 [ae2.MixinTileDrive, ae2.MixinTileChest, ae2.MixinTileIOPort]`。AE2 原生对同一元件槽只登记**第一个非 null 通道**即 `break`，缺这三枚时新单元只会工作在一个通道上。
4. **检查反射依赖**：InfinityCell 通过反射访问 AE2 内部字段（`myPartitionList` / `internal`），AE2 版本升级时需重新核查字段存在性。
5. **旧流体版限制**：`[OLD]` 流体版未实现 `IStorageCell` 接口，通过 `ICellHandler` 注册绕过，部分 AE2 标准流程不适用。

### 5.5 BQ 任务门控不生效？

**现象**：猫猫售货机中绑定了 BQ 任务的交易条目，未完成任务也能购买。

**排查步骤**：

1. **确认 BetterQuesting 已安装**：BQ 集成通过 `@Optional.Method(modid="betterquesting")` 实现，BQ 未加载时所有交易默认通过 BQ 检查（安全回退）。
2. **检查 `bqQuestId` 格式**：BQ 任务 ID 是一串 Base64 字符串（如 `AAAAAAAAAAAAAAAAAAAADw==`），从 BQ 任务编辑界面复制。
3. **热重载配置**：修改 `nekovm_trades.json` 后执行 `/gtit nekovm reload` 使 BQ 触发器重新注册（`NekoBqBridge.clearAllTriggers()` → 重新注册）。

### 5.6 服务器启动报 NPE 或卡死？

**现象**：服务器启动过程中报 `NullPointerException` 或卡在 GTIT 加载阶段。

**排查步骤**：

1. **检查 GTIT 版本**：必须为 v1.6.34+（方案 B3），早期版本（v1.6.31 / v1.6.32）存在 `<clinit>` NPE 或 `IllegalAccessError` 问题。
2. **检查 VM mod**：确认 VendingMachine mod 已安装且版本正确（懒加载结构定义在运行时访问 `casingBlock`，若 VM 未加载则 NPE）。
3. **查看完整堆栈**：搜索 `MTENekoVendingMachineV2` 或 `NEKO_STRUCTURE_DEFINITION` 关键字，定位 NPE 来源。

---

## 6. 配置文件位置总览

GTIT 在 `config/gtit/` 目录下维护 4 个 JSON 配置文件，首次启动时自动生成默认配置：

| 配置文件 | 路径 | 用途 | 读写类 | 修改后生效方式 |
|---------|------|------|--------|-------------|
| `nekovm_trades.json` | `config/gtit/nekovm_trades.json` | 猫猫售货机交易配置（交易条目、需求、产物、冷却、BQ 绑定） | `NekoTradeConfig` | `/gtit nekovm reload` 热重载 |
| `nekovm_pages.json` | `config/gtit/nekovm_pages.json` | 标签页配置（默认 5 页：猫猫币/闪烁猫猫币/GTIT/周期领取/基础） | `NekoPageConfig` | `/gtit nekovm reload` 热重载 |
| `gift_config.json` | `config/gtit/gift_config.json` | 新手礼包配置（必中物品 + 随机物品池 + 抽取数量） | `GiftConfig` | `/gtit gift certain/random/reset` 修改；下次玩家登录发放 |
| `gtit_mute.json` | `config/gtit/gtit_mute.json` | 静音配置（`mute_machine_working_sounds` / `extra_mute`） | `MuteConfig` | 修改后**重启服务器**（Mixin 需要重启生效） |

> 📌 详细字段说明见 [配置文件详解](NekoVM-Config.md)。

---

## 7. 相关页面

- [Home](Home.md) — 模组简介、版本矩阵、模块速览
- [架构预览](Architecture-Overview.md) — 包结构、Mixin 清单、方案 B3 完整技术细节（开发向）
- [配置文件详解](NekoVM-Config.md) — 4 个 JSON 配置文件字段说明
- [猫猫售货机总览](Neko-Vending-Machine.md) — 机器结构、货币系统、ME 连接
- [InfinityCell](Infinity-Cell.md) — AE2 集成细节与反射依赖
- [静音系统](Sound-Mute.md) — Mixin 行为与覆盖范围
- [FAQ](FAQ.md) — 常见问题与故障排查

---

*最后更新：v1.6.34 · 数值核查基准：v1.6.35 核查修正（InfinityCell 一节按 v1.8.26 重新核查）*
