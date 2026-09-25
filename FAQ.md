> [返回首页](Home.md)

# 常见问题（FAQ）

> 本页汇总 GTIT 用户在使用过程中最常遇到的问题与排查方法。按"安装与运行 / 猫猫售货机 / 戒指 / InfinityCell / 静音系统 / 指令"六大主题分组，每个问题附简明排查步骤。遇到问题先看本页，再查阅对应模块的详细 Wiki。

---

## 1. 安装与运行

### Q1.1：猫猫售货机找不到？

**A**：检查 MDK 加载顺序（方案 B3），确认 VendingMachine mod 已安装。

**详细排查**：

1. 确认 GTIT 版本为 `v1.6.34+`（采用方案 B3：`required-before:gregtech` + `sAfterGTPreload` + 懒加载）。
2. 确认 `mods` 目录中存在 VendingMachine mod——猫猫售货机的结构外壳 `Tin Item Pipe Casing` 来自该 mod 的 `VendingMachineBlocks.casingBlock`。
3. 确认 GTNH 整合包版本为 `2.9.0+`，2.8.x 不再适配。
4. 查看服务器日志搜索 `NekoVendingMachine` 关键字，确认 `sAfterGTPreload` 队列消费成功。

详见 [安装与兼容性](Installation-and-Compatibility.md#5-常见安装问题排查)。

---

### Q1.2：戒指栏没扩展到 10 个？

**A**：确认 Baubles-Expanded 已加载。

**详细排查**：

1. 检查 `mods` 目录中是否存在 Baubles-Expanded（不是原版 Baubles）。
2. 检查启动日志中是否有 `tryAssignSlotsUpToMinimum("ring", 10)` 调用成功。
3. 若 Baubles-Expanded 未就绪，GTIT 会保持原 2 槽（不会崩溃），戒指仍可装备但只能装 2 枚。
4. 确认 GTNHLib 已加载——Baubles-Expanded 依赖其 API。

详见 [戒指系统](Rings.md#1-baubles-戒指栏扩展)。

---

### Q1.3：探矿核心无地图标记？

**A**：确认 VisualProspecting 已安装。

**详细排查**：

1. 念力共振探矿核心的扫描结果通过 `VisualProspecting_API` 上传到旅行地图，**未安装 VisualProspecting 时使用会失败并提示玩家安装**。
2. 检查扫描模式：默认矿石模式（`MODE_ORES = 0`），`Shift + 右键` 切换到流体模式（`MODE_FLUIDS = 1`）。
3. 检查饥饿值：扫描消耗 6 点饥饿值（3 个鸡腿），饥饿不足时无法扫描。

详见 [浮空核心](Float-Cores.md#3-念力共振探矿核心telekinesisorescannercore)。

---

### Q1.4：InfinityCell 无法使用？

**A**：确认 AE2 已安装。

**详细排查**：

1. InfinityCell 的 `ICellHandler` 注册在 postInit 阶段，**AE2 未安装时 InfinityCell 不注册**。
2. 确认 AE2 版本为 `rv3-beta-1050-GTNH`（编译钉版）。
3. 多通道「猫猫无限存储单元」依赖三枚**条件施加 mixin** 补 AE2 的槽位登记（AE2 原生对同一元件槽只登记第一个非 null 通道即 `break`）。启动日志应出现 `[gtit] LateMixin 引导命中：ae2Present=true，施加 [ae2.MixinTileDrive, ae2.MixinTileChest, ae2.MixinTileIOPort]` —— 没有这行说明 AE2 未加载或条件施加未命中。
4. InfinityCell 通过反射访问 AE2 内部字段（`myPartitionList` / `internal`），AE2 版本升级时需重新核查字段存在性。
5. **旧流体版限制**：`[OLD]` 流体版未实现 `IStorageCell`，通过 `ICellHandler` 注册绕过，部分 AE2 标准流程不适用。

详见 [InfinityCell](Infinity-Cell.md#6-已知限制与未闭环项)。

---

## 2. 猫猫售货机

### Q2.1：钱包余额对不上？

**A**：团队钱包共享，同团队成员共享余额（GTNHLib Teams API）。

**详细排查**：

1. 猫猫售货机**优先使用团队钱包**（`NekoTeamData` 注册到 GTNHLib `TeamDataRegistry`），同团队成员共享同一钱包余额。
2. 若 GTNHLib 不可用（`NoClassDefFoundError`），系统会 `try-catch` 回退到个人钱包（存储在 `<world>/gtit_neko_wallets/<player_uuid>.dat`）。
3. 个人钱包字段：`wallet.neko`（猫猫币）+ `wallet.shimmeringNeko`（闪烁猫猫币）。
4. 团队钱包由 GTNHLib Teams 统一持久化（`team.markDirty()`），不写个人 `.dat` 文件。

详见 [猫猫售货机总览](Neko-Vending-Machine.md#4-钱包系统)。

---

### Q2.2：交易不生效？

**A**：检查 BQ 任务是否完成、冷却是否结束、钱包余额是否足够、输入物品是否正确。

**详细排查**（按交易执行顺序）：

| 检查项 | 失败提示 | 排查方法 |
|--------|---------|---------|
| **BQ 任务** | 显示金色 `LOCKED` | 确认 BetterQuesting 已安装；确认 `bqQuestId` 正确（Base64 字符串）；完成任务后重新打开 GUI |
| **冷却时间** | 显示冷却剩余时间 | 等待冷却结束；或 OP 执行 `/gtit nekovm timereset` 重置冷却 |
| **钱包余额** | "钱包不足" | 检查团队钱包余额（同团队共享）；通过 BQ 任务获取猫猫币 |
| **输入物品** | "物品不足" | 检查 `fromItems` 中的物品 ID、metadata、NBT 是否与背包物品一致；若启用 `yesNBT` 需 NBT 严格匹配 |

详见 [交易系统](NekoVM-Trades.md#7-交易执行流程用户视角)。

---

### Q2.3：标签页删不掉？

**A**：标签页 1-3 受保护不可删除，只能删除 4+ 自定义标签页。

**详细排查**：

1. **默认标签页保护**：`nekovm_pages.json` 中 `isDefault: true` 的标签页（即 ID 1-3：猫猫币 / 闪烁猫猫币 / GTIT）**不可删除**。
2. **可删除范围**：仅 `isDefault: false` 的自定义标签页（ID ≥ 4）可通过 `/gtit nekovm page delet <ID>` 删除。
3. **覆盖默认页**：虽然不能删除，但可用 `/gtit nekovm page add <1-3> <新名字>` 覆盖默认页的名称和图标。
4. **删除后处理**：删除自定义标签页后，该页下的交易会移至"其他"标签页（`tabId = 0`）。

详见 [指令系统](Commands.md#34-标签页管理)。

---

### Q2.4：ME 传输的物品去哪了？

**A**：检查 ME 网络连接，uplink 仓是否正确接入 AE2 网络。

**详细排查**：

1. **检查 ME Vending Uplink Hatch**：每台售货机最多 1 个 uplink 仓，可嵌入任意 `c` 位置（结构外壳位置）。
2. **检查 ME 网络连接**：uplink 仓必须正确接入 AE2 网络（通过 ME 通道连接到 ME 控制器）。
3. **检查 ME 输出模式**：GUI 中的 ME 输出模式开关必须启用（`meOutputMode = true`）。无 uplink 时该开关会折叠隐藏。
4. **传输延迟**：ME 传输延迟为 `3000L`（3 秒）= 下落动画 1000ms + 粒子动画 2000ms。注入失败时物品留在出货槽（**不重试**）。
5. **队列上限**：ME 传输队列最大长度 `MAX_ME_QUEUE_SIZE = 18`，满时新产出直接写入出货槽。
6. **缓存刷新**：uplink 缓存刷新周期为 `20 tick`（1 秒）。

详见 [猫猫售货机总览](Neko-Vending-Machine.md#5-me-网络连接可选)。

---

### Q2.5：粒子动画不显示？

**A**：检查是否在 ME 输出模式，uplink 是否连接。

**详细排查**：

1. **ME 粒子动画触发条件**：仅在 `meOutputMode = true` 且 uplink 仓已连接 AE2 网络时显示。
2. **动画时长**：粒子动画总时长 `ANIMATION_DURATION_MS = 2500L`，前 1000ms 为物品下落动画（不渲染粒子），后 2000ms 为粒子动画（alpha 平方衰减）。
3. **预设路径**：5 种预设（直线 / 之字 / 散开 / V 形 / 扇形）。
4. **客户端渲染**：粒子动画为客户端 Mixin 渲染，服务端无视觉效果。

详见 [猫猫售货机总览](Neko-Vending-Machine.md#6-物品下落时序)。

---

## 3. 戒指

### Q3.1：戒指效果不叠加？

**A**：只有遥握和磐躯可叠加，其余不叠加。

**详细叠加规则**：

| 戒指 | 是否叠加 | 叠加方式 |
|------|---------|---------|
| **遥握** | ✅ 是 | 线性累加，每枚 +2.0 交互距离 |
| **凌步** | ❌ 否 | 单枚即触发，多枚不放大 |
| **御风** | ❌ 否 | 单枚即触发 |
| **饕餮** | ❌ 否 | 多枚仅触发一次恢复 |
| **磐躯** | ✅ 是 | 单 UUID + 数量倍率，装备 N 枚 = +20N HP |
| **龙息** | ❌ 否 | 多枚仅刷新一次药水 |
| **裂山** | ❌ 否 | 多枚仅刷新一次药水 |
| **疾风** | ❌ 否 | 多枚仅刷新一次药水 |

详见 [戒指系统](Rings.md#2-戒指总览表)。

---

### Q3.2：御风卸下后还能飞？

**A**：检查是否装备了浮空核心 / 电力浮空核心。

**详细排查**：

1. **御风卸下检查**：御风戒指卸下时会检查玩家是否仍持有 **浮空核心**（`FloatCore`）或 **电力浮空核心**（`ElectricFloatCore`）。
2. **持有任意一个**：保留飞行能力。
3. **都不持有**：关闭飞行并使玩家下落。
4. **同时装备御风 + 浮空核心**：两者均提供飞行，但御风不消耗饥饿，玩家应优先消耗御风的"免费飞行"。

详见 [浮空核心](Float-Cores.md#5-与御风戒指的交互)。

---

### Q3.3：磐躯生命上限怎么算？

**A**：每枚 +20 HP，单 UUID + 数量倍率，装备 N 枚 = +20N HP。

**详细计算**：

| 装备数量 | 生命上限加成 | 等效颗心 |
|---------|------------|---------|
| 1 枚 | +20 HP | 10 颗心 |
| 2 枚 | +40 HP | 20 颗心 |
| 3 枚 | +60 HP | 30 颗心 |
| N 枚 | +20×N HP | 10×N 颗心 |

- **实现机制**：`AttributeModifier`（最大生命属性），单 UUID + 数量倍率。
- **更新逻辑**：装备/卸下时移除旧 modifier，再以同一 UUID 重新应用 `count * 20`。
- **卸下全部**：生命上限恢复原值，但当前生命值若超出新上限会被截断。

详见 [戒指系统](Rings.md#35-磐躯ringironheart)。

---

## 4. InfinityCell

### Q4.1：功耗多少？

**A**：1 AE/t（非旧文档的 2000 AE/t）。

**详细说明**：

| 参数 | 猫猫无限存储单元 | 物品版 `[OLD]` | 流体版 `[OLD]` |
|------|------|--------|--------|
| **空闲功耗** | `1 AE/t`（多通道仍只按原生首通道计一次） | `1 AE/t` | `1 AE/t` |
| **总字节** | `Integer.MAX_VALUE` | `Integer.MAX_VALUE` | `Integer.MAX_VALUE` |
| **每类型字节** | `1` | `1` | `1` |
| **总类型数** | `Integer.MAX_VALUE` | `Integer.MAX_VALUE` | `Integer.MAX_VALUE` |
| **升级卡槽** | `2`（物品通道沿用父类） | `2` | `0` |
| **通道** | 物品 + 流体 + 运行时已注册的第三方通道（源质等） | 仅物品 | 仅流体 |

> ⚠️ **数值勘误**：空闲功耗为 **1 AE/t**，非旧文档误传的 2000 AE/t。请以本文档为准（v1.6.35 核查修正）。

详见 [InfinityCell](Infinity-Cell.md#2-物品版iteminfinitestoragecell)。

---

### Q4.2：旧元件怎么迁移到新单元？

**A**：当前未添加，需后续版本补充。

**详细说明**：

- 当前版本**未添加合成配方**。
- 获取方式仅限于：
  - 创造模式直接取出
  - OP 给予（`/give @p gtit:infinity_storage_cell` 等）
  - 战利品（如配置启用）
- 后续版本可能补充合成配方（开发者备注）。

详见 [InfinityCell](Infinity-Cell.md#54-合成配方)。

---

## 5. 静音系统

### Q5.1：extra_mute 开启后锅炉还是响？

**A**：检查是否重启游戏，Mixin 需要重启生效。

**详细排查**：

1. **Mixin 生效时机**：`extra_mute` 通过 6 个 Mixin 拦截音效播放事件，**修改 `gtit_mute.json` 后必须重启服务器**才能生效（不能热重载）。
2. **检查配置文件路径**：`config/gtit/gtit_mute.json`，字段 `extra_mute` 必须为 `true`。
3. **检查 Mixin 加载**：查看启动日志确认 `mixins.gtit.json` 中的 `client` 数组 Mixin 已加载（`MixinMTEBoilerVentSteam` / `MixinMTEBoilerSoundLoops` / `MixinMTEFluidPipeSound`）。
4. **强制拦截**：`extra_mute = true` 时拦截**不可被 GUI 按钮取消**，因为是 Mixin 层直接拦截音效播放事件。

详见 [静音系统](Sound-Mute.md#3-extra_mute默认-false额外静音)。

---

### Q5.2：GUI 静音按钮无效？

**A**：extra_mute 强制静音不受 GUI 按钮控制。

**详细说明**：

| 配置项 | GUI 按钮可控性 | 说明 |
|--------|--------------|------|
| `mute_machine_working_sounds` | ✅ 可控 | 仅影响默认静音状态，玩家仍可在 GUI 中单独取消静音 |
| `extra_mute` | ❌ 不可控 | Mixin 层直接拦截，**GUI 静音按钮无效** |

- 若 `extra_mute = true`，锅炉蒸汽排放音、锅炉沸腾循环音、流体管道泄漏音会被强制拦截，**GUI 按钮无法恢复**。
- 若想恢复原音效，需将 `extra_mute` 改回 `false` 并**重启服务器**。

详见 [静音系统](Sound-Mute.md#33-不受影响的音效)。

---

## 6. 指令

### Q6.1：edit 指令的物品怎么放？

**A**：需求放背包前两行（slot 9-26），产物放工具栏前 10 格（slot 0-9）。

**详细布局**：

```
┌─────────────────────────────────────────────────────────┐
│  快捷栏 + 第 9 格（slot 0-9）                            │
│                                                         │
│  [0] [1] [2] [3] [4] [5] [6] [7] [8] [9]               │
│   ↑                                               ↑     │
│   产物物品 1                                       产物物品 10 │
│   （最多 10 种产物，对应 toItems）                       │
├─────────────────────────────────────────────────────────┤
│  背包第 1 行（slot 9-17，slot 9 已用于产物）              │
│                                                         │
│  实际可用：slot 10-17                                    │
├─────────────────────────────────────────────────────────┤
│  背包第 2 行（slot 18-26）                               │
│                                                         │
│  [需求物品放这里]                                        │
└─────────────────────────────────────────────────────────┘
```

| 用途 | 槽位范围 | 数量上限 | 说明 |
|------|---------|---------|------|
| **需求物品**（`fromItems`） | slot 9-26 | 不限 | 自动识别猫猫币并转为 `currency` |
| **产物物品**（`toItems`） | slot 0-9 | 最多 10 种 | slot 0 即 GUI 显示图标 |

> ⚠️ **slot 9 共享**：实际能放需求物品的"安全"槽位是 slot 10-26（17 格），建议把 slot 9 留给产物。

详见 [指令系统](Commands.md#43-物品读取规则)。

---

### Q6.2：yesNBT 和 noNBT 什么区别？

**A**：yesNBT 记录物品 NBT（附魔 / 自定义名等），默认 noNBT。

**详细对比**：

| 标记 | 行为 | `nbtBase64` 字段 | 适用场景 |
|------|------|-----------------|---------|
| `yesNBT` | 记录物品 NBT | Base64 编码的 `NBTTagCompound` | 带附魔、自定义名、GT 机器配置等特殊物品 |
| `noNBT`（默认） | 不记录 NBT | `null` | 普通物品，仅匹配物品 ID + metadata |
| 不填 | 默认 `noNBT`，发送黄色提示 | `null` | 同上 |

**`yesNBT` 记录的 NBT 内容**：

- 附魔（`ench` 列表）
- 自定义名称（`display.Name` / `display.Lore`）
- GT 机器配置（GT5U 物品的 NBT，如电路配置、模式设置等）
- 其他自定义 NBT（完整 `NBTTagCompound`）

**适用子命令**：`/gtit gift certain` / `/gtit gift random` / `/gtit nekovm edit` 三个子命令均支持末尾 NBT 标记。

详见 [指令系统](Commands.md#5-nbt-标记说明)。

---

## 7. 其他常见问题

### Q7.1：新手礼包没收到？

**A**：检查玩家是否已领取过（`gtit_received_starter_gift` 标记）。

**详细排查**：

1. **首次登录触发**：新手礼包在玩家**首次进入世界**时自动发放，标志存储在 `PERSISTED_NBT_TAG` 中的 `gtit_received_starter_gift`。
2. **跨死亡/重生/重启保留**：标志持久化，不会因死亡或重启重置。
3. **重置领取状态**：OP 执行 `/gtit gift claimreset [all|玩家名]` 重置（支持在线/离线玩家，支持控制台执行）。
4. **背包满处理**：若背包已满，溢出物品以掉落物形式生成在玩家位置上方 1 格。

详见 [新手礼包](Starter-Gift.md#1-触发机制)。

---

### Q7.2：服务器重启后戒指效果消失？

**A**：登录时会自动刷新已装备戒指效果。

**详细说明**：

- 玩家登录时，`PlayerLoginHandler` 会主动调用 `refreshEquippedRings` 重新应用戒指效果。
- 用途：避免服务器重启后部分戒指效果（如药水 / `AttributeModifier`）丢失。
- 若仍发现效果丢失，**卸下后重新装备**戒指即可触发效果刷新。

详见 [新手礼包](Starter-Gift.md#7-登录发放的额外行为)。

---

### Q7.3：饕餮戒指怎么获取？

**A**：饕餮戒指只能通过宝箱战利品获取，**不在新手礼包随机池**中。

**详细说明**：

- 新手礼包随机池包含 5 枚戒指：凌步 / 磐躯 / 龙息 / 裂山 / 疾风（抽取 2 枚）。
- **饕餮戒指**只能通过宝箱战利品获取。
- 饕餮戒指效果：每 20 tick 恢复 1 点饥饿值；饥饿值满后转为恢复饱和度；饥饿 < 5 时应急饱食（60 秒冷却）。

详见 [戒指系统](Rings.md#4-获取方式)。

---

## 8. 相关页面

- [Home](Home.md) — 首页导航
- [安装与兼容性](Installation-and-Compatibility.md) — 安装步骤、依赖矩阵、加载顺序
- [猫猫售货机总览](Neko-Vending-Machine.md) — 机器结构、货币系统、ME 连接
- [交易系统](NekoVM-Trades.md) — 交易条目字段、edit 指令布局
- [界面与标签页](NekoVM-GUI.md) — GUI 操作、标签页系统
- [BQ 集成与冷却](NekoVM-BQ-and-Cooldown.md) — BQ 任务门控、冷却缩放
- [配置文件详解](NekoVM-Config.md) — 4 个 JSON 配置文件字段
- [戒指系统](Rings.md) — 8 枚戒指效果
- [浮空核心](Float-Cores.md) — 飞行饰品与探矿核心
- [新手礼包](Starter-Gift.md) — 触发机制与配置
- [InfinityCell](Infinity-Cell.md) — 无限存储元件
- [静音系统](Sound-Mute.md) — Mixin 静音行为
- [指令系统](Commands.md) — `/gtit` 全套指令
- [架构预览](Architecture-Overview.md) — 开发向技术细节

---

*最后更新：v1.6.34 · 数值核查基准：v1.6.35 核查修正（InfinityCell 一节按 v1.8.26 重新核查）*
