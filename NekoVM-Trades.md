> [返回首页](Home.md)

# 交易系统

> 猫猫售货机的交易系统支持三种交易类型：纯猫猫币交易、混合交易（猫猫币 + 物品）、物品交换。每条交易条目都属于一个标签页，可绑定 BQ 任务前置和冷却时间。

---

## 1. 三种交易类型

| 类型 | 说明 | currency | fromItems | toItems |
|------|------|----------|-----------|---------|
| **纯猫猫币交易** | 仅花费猫猫币兑换产物 | ✅ 必填 | ❌ 空 | ✅ 必填 |
| **混合交易** | 猫猫币 + 物品共同兑换产物 | ✅ 必填 | ✅ 必填 | ✅ 必填 |
| **物品交换** | 仅用物品兑换产物（无猫猫币） | ❌ null | ✅ 必填 | ✅ 必填 |

> 📌 **反向兑换**：标签页 1（猫猫币）默认配置中包含"用物品兑换猫猫币"的交易（如铁锭换猫猫币），此时 toItems 是猫猫币物品本身，currency 为 null。

---

## 2. 交易条目字段表

每条交易条目（`NekoTradeEntry`）的字段定义如下：

| 字段 | 类型 | 是否必填 | 说明 |
|------|------|---------|------|
| `id` | String | 是 | 条目唯一 ID（推荐用 UUID，如 `110fef48-6d6e-43d0-b0da-d4616062c086`） |
| `tabId` | int | 是 | 所属标签页 ID（1=猫猫币，2=闪烁猫猫币，3=GTIT，4=周期领取，5=基础，或自定义 ID） |
| `orderId` | int | 是 | 排序 ID（与 `tabId` 共同构成条目唯一身份；同 `tabId` 内按 `orderId` 升序排列） |
| `currency` | `NekoCurrencyCost` | 否 | 猫猫币花费；`null` 表示无货币消耗（物品交换交易） |
| `currency.type` | String | 是（当 currency 非空） | 货币类型：`"neko"` 或 `"shimmeringNeko"` |
| `currency.amount` | int | 是（当 currency 非空） | 猫猫币花费数量 |
| `fromItems` | `List<ItemEntry>` | 否 | 需求物品列表；空表示无物品需求（纯猫猫币交易） |
| `toItems` | `List<ItemEntry>` | 否 | 产物物品列表；**最多 10 种**（详见下方说明） |
| `cooldown` | int | 是 | 冷却时间（秒）；`0` = 无冷却 |
| `maxTrades` | int | 是 | 最大交易次数；`-1` = 无限次；`0` = 禁用 |
| `bqQuestId` | String | 是 | BQ 前置任务 ID；空字符串 `""` = 无 BQ 锁定 |

> ⚠️ **`toItems` 上限**：产物物品列表最多 10 种。这与 edit 指令的物品布局相关（详见第 4 节）。

### 2.1 `ItemEntry` 字段表

`fromItems` 和 `toItems` 列表中的每个元素都是 `ItemEntry`：

| 字段 | 类型 | 是否必填 | 说明 |
|------|------|---------|------|
| `item` | String | 是 | 物品注册名（`modid:name` 格式，如 `minecraft:iron_ingot`） |
| `meta` | int | 是 | 物品 metadata（damage 值） |
| `amount` | int | 是 | 物品数量 |
| `nbtBase64` | String | 否 | Base64 编码的 NBT 数据；`null` 表示无 NBT（默认 `noNBT`） |

---

## 3. 猫猫币自动识别

在 edit 指令编辑交易条目时，玩家将物品放入背包指定槽位，系统会**自动识别猫猫币**：

| 玩家放入的物品 | 系统识别为 |
|---------------|-----------|
| 猫猫币（`gtit:neko_coin`） | `currency`（type=`neko`，amount=堆叠数） |
| 闪烁猫猫币（`gtit:shimmering_neko_coin`） | `currency`（type=`shimmeringNeko`，amount=堆叠数） |
| 其他物品 | `fromItems` 列表中的普通物品 |

### 3.1 同种猫猫币累加

如果玩家在背包的需求槽（slot 9-26）放了多组**同种**猫猫币，系统会自动累加数量到 `currency.amount`。

### 3.2 禁止混用两种猫猫币

> ⚠️ **重要**：不支持同时使用猫猫币和闪烁猫猫币。如果检测到两种猫猫币，系统会拒绝并提示：
>
> `不支持同时使用猫猫币和闪烁猫猫币！请只放一种`

---

## 4. edit 指令物品布局

通过 `/gtit nekovm edit` 编辑交易条目时，玩家需要将物品放入背包的特定槽位。**布局非常重要**，放错位置会导致交易条目配置错误。

### 4.1 槽位布局图（玩家背包）

```
┌─────────────────────────────────────────────────────────┐
│  快捷栏（slot 0-8）+ 第 9 格（slot 9）                   │
│                                                         │
│  [0] [1] [2] [3] [4] [5] [6] [7] [8] [9]               │
│   ↑                                               ↑     │
│   产物物品 1                                       产物物品 10 │
│   （最多 10 种产物，对应 toItems）                       │
├─────────────────────────────────────────────────────────┤
│  背包第 1 行（slot 9-17，但 9 已用于产物）                │
│                                                         │
│  实际可用：slot 10-17                                    │
├─────────────────────────────────────────────────────────┤
│  背包第 2 行（slot 18-26）                               │
│                                                         │
│  [需求物品放这里]                                        │
└─────────────────────────────────────────────────────────┘
```

### 4.2 槽位对应表

| 用途 | 槽位范围 | 数量上限 | 说明 |
|------|---------|---------|------|
| **需求物品**（`fromItems`） | 背包 slot 9-26（mainInventory[9] 到 mainInventory[26]） | 不限 | 背包主体前两行；自动识别猫猫币并转为 `currency` |
| **产物物品**（`toItems`） | 快捷栏 slot 0-9（mainInventory[0] 到 mainInventory[9]） | 最多 10 种 | 快捷栏前 10 格；**没有独立的 `displayItem` 字段**，slot 0 与 slot 1-9 一并作为 `toItems` |

> 📌 **MC 背包布局说明**：MC 的 `mainInventory` 布局为 0-8=快捷栏，9-35=背包主体。`slot 9` 既属于"背包第 1 行第 1 格"，又与快捷栏相邻。
>
> 在 edit 指令中，**slot 9 同时算作产物物品槽位**（属于快捷栏前 10 格的最后一格），因此实际能放需求物品的槽位是 slot 10-26（17 格）。

### 4.3 无独立 displayItem 字段

V2 不提供独立的 `displayItem` 字段（V1 也无）。GUI 中显示的交易图标就是 `toItems` 中的第一个物品（slot 0 中的物品）。如果想用某个物品作为交易图标但不作为产物，请将其放入 slot 0，其他产物放入 slot 1-9。

> ⚠️ 但这样会让该物品也作为产物发放。V2 不支持"仅显示用"的图标物品。

---

## 5. NBT 记录

交易条目中的 `ItemEntry` 可记录物品的 NBT 数据，用于匹配带附魔/自定义名/GT 机器配置等特殊物品。

### 5.1 NBT 标记

| 标记 | 含义 | 说明 |
|------|------|------|
| `noNBT`（默认） | 不记录 NBT | `nbtBase64 = null`；交易时只匹配物品 ID + metadata |
| `yesNBT` | 记录 NBT | `nbtBase64` 字段存储 Base64 编码的 NBTTagCompound；交易时严格匹配 NBT |

### 5.2 NBT 记录的内容

启用 `yesNBT` 时，系统会记录以下 NBT 信息：

- **附魔**（`ench` 列表）
- **自定义名称**（`display.Name` / `display.Lore`）
- **GT 机器配置**（GT5U 物品的 NBT，如电路配置、模式设置等）
- **其他自定义 NBT**（完整 NBTTagCompound）

### 5.3 `nbtBase64` 字段说明

`nbtBase64` 是 Base64 编码的 `NBTTagCompound` 二进制数据，由 `NbtBase64Util.nbtToBase64()` 生成：

| 字段值 | 含义 |
|--------|------|
| `null` | 无 NBT（默认 `noNBT`） |
| Base64 字符串 | 编码后的 NBT 数据（如 `"CgA...=="`） |

> 📌 **运行时**：`ItemEntry` 同时持有 `nbtBase64`（JSON 序列化用）和 `nbt`（`transient`，运行时用）。Gson 序列化时只输出 `nbtBase64`；反序列化后通过 `toItemStack()` 按需解析 `nbt`。

---

## 6. 物品下落时序

交易执行后，产出物品按**批次模式**逐个下落到出货槽。详细时序见 [猫猫售货机总览 - 物品下落时序](Neko-Vending-Machine.md#6-物品下落时序)。

### 6.1 分档延迟表

| 单次产出物品数 | 投放间隔（tick） | 投放间隔（秒） | 备注 |
|---------------|-----------------|---------------|------|
| **1 个** | 0 tick | 0 秒 | 单物品无间隔 |
| **2 个** | 6-10 tick | 0.3-0.5 秒 | `6 + rand(5)` |
| **3 个及以上** | 2-6 tick | 0.1-0.3 秒 | `2 + rand(5)` |

> 📌 **批次 ≥5 时**：每次下落 1-2 个（50% 概率额外投放一个）。

---

## 7. 交易执行流程（用户视角）

当玩家在 GUI 中点击交易条目发起交易时，系统按以下顺序检查并执行：

```
1. 检查 BQ 前置任务
   ├─ 该条目绑定 bqQuestId？
   │   ├─ 是 → 检查 BQ 任务是否完成
   │   │       ├─ 未完成 → 拒绝交易（BQ 锁定，显示金色 LOCKED）
   │   │       └─ 已完成 → 继续
   │   └─ 否（bqQuestId 为空）→ 继续
   └─ BQ 未加载 → 默认通过（安全回退，返回 true）

2. 检查冷却时间
   ├─ cooldown > 0？
   │   ├─ 是 → 检查上次交易时间 + cooldown 是否已过
   │   │       ├─ 未过 → 拒绝交易（显示冷却剩余时间）
   │   │       └─ 已过 → 继续
   │   └─ 否（cooldown=0）→ 继续

3. 检查钱包余额（仅当 currency 非空）
   ├─ 余额 ≥ currency.amount？
   │   ├─ 否 → 拒绝交易（钱包不足）
   │   └─ 是 → 继续

4. 检查输入物品（仅当 fromItems 非空）
   ├─ 玩家背包/输入槽有足够物品？
   │   ├─ 否 → 拒绝交易（物品不足）
   │   └─ 是 → 继续

5. 扣减（原子操作）
   ├─ 扣减猫猫币（NekoWallet.tryDeduct，synchronized）
   └─ 扣减输入物品（从玩家背包或输入槽移除）

6. 产出
   ├─ 产出物品进入 outputBuffer 队列（NBT 持久化）
   ├─ 启动批次模式（startBatch）
   └─ onPostTick 逐 tick 投放到出货槽（受分档延迟控制）

7. 记录历史
   ├─ 更新 NekoTradeHistory（记录交易时间，用于冷却计算）
   ├─ 若有冷却 → 标记 notificationQueued=true（待播报冷却完毕）
   └─ 若达到 maxTrades → 标记交易次数耗尽
```

---

## 8. 交易结果状态

`NekoTradeResult.Status` 枚举定义了所有可能的交易结果：

| 状态 | 含义 | 用户视角 |
|------|------|---------|
| `SUCCESS` | 交易成功 | 物品开始下落 |
| `NOT_FORMED` | 机器未成型 | 提示结构错误 |
| `OUTPUT_FULL` | 出货槽已满 | 提示清空出货槽 |
| `BQ_LOCKED` | BQ 前置未完成 | 显示 BQ 锁定遮罩 |
| `COOLDOWN` | 冷却中 | 显示冷却剩余时间 |
| `INSUFFICIENT_FUNDS` | 钱包余额不足 | 提示余额不足 |
| `INSUFFICIENT_ITEMS` | 输入物品不足 | 提示物品不足 |
| `MAX_TRADES_REACHED` | 达到最大交易次数 | 提示次数耗尽 |

---

## 9. 交易数据库

`NekoTradeDatabase`（单例 `INSTANCE`）管理所有交易组（`NekoTradeGroup`）：

- **加载流程**：`NekoTradeRegistryV2.reload()` → `NekoPageRegistry.reload()` → `NekoBqBridge.clearAllTriggers()` → `NekoTradeDatabase.INSTANCE.clear()` → `loadAndRegisterTrades()`
- **热重载**：通过 `/gtit nekovm reload` 触发，无需重启服务器

---

## 10. 相关页面

- [猫猫售货机总览](Neko-Vending-Machine.md) — 机器结构、货币系统、钱包、ME 连接
- [界面与标签页](NekoVM-GUI.md) — GUI 操作、标签页系统、搜索排序
- [BQ 集成与冷却](NekoVM-BQ-and-Cooldown.md) — BQ 任务门控、冷却缩放、团队播报
- [配置文件详解](NekoVM-Config.md) — `nekovm_trades.json` 字段说明与示例
- [指令系统](Commands.md) — `/gtit nekovm edit` 等指令详解

---

*最后更新：v1.6.34 · 数值核查基准：v1.6.35 核查修正*
