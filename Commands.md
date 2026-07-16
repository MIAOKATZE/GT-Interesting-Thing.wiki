> [返回首页](Home.md)

# 指令系统总览

> GTIT 通过 `/gtit` 指令提供新手礼包与猫猫售货机的全套管理能力，覆盖配置导入、条目查询、热重载、冷却重置、标签页增删等运维场景。本文档面向 OP / 服主，详细列出每个子指令的语法、参数与示例。

---

## 1. 通用信息

| 项目 | 内容 |
|------|------|
| **指令前缀** | `/gtit` |
| **权限等级** | `2`（OP） |
| **注册时机** | `FMLServerStartingEvent`（`serverStarting` 阶段，由 `CommonProxy` 调用 `event.registerServerCommand(new GTITGiftCommand())`） |
| **Tab 补全** | 全部子指令均支持 Tab 补全，层级化补全（详见第 6 节） |
| **实现类** | `com.miaokatze.gtit.command.GTITGiftCommand`（继承 `CommandBase`） |
| **指令名** | `gtit`（`getCommandName()` 返回值） |

### 1.1 子命令组

GTIT 指令分两个子命令组，共 14 个子命令：

| 子命令组 | 子命令数 | 主要用途 |
|---------|---------|---------|
| `/gtit gift` | 4 个 | 新手礼包配置与领取状态重置 |
| `/gtit nekovm` | 10 个 | 猫猫售货机交易、标签页、热重载、冷却管理 |

### 1.2 控制台执行说明

| 子命令 | 是否支持控制台执行 |
|--------|------------------|
| `/gtit gift claimreset` | ✅ 支持（其他 `gift` 子命令需要玩家身份，因需读取背包） |
| 所有 `/gtit nekovm` 子命令 | ❌ 仅玩家可执行（`nekovm` 子命令需操作背包，控制台执行会收到红色提示："猫猫售货机命令只有玩家可以执行"） |

---

## 2. `/gtit gift`（新手礼包）指令表

新手礼包指令用于修改 `config/gtit/gift_config.json`，调整必中物品、随机池与抽取数量，并支持重置玩家领取状态。

| 指令 | 说明 |
|------|------|
| `/gtit gift certain [yesNBT\|noNBT]` | 将背包物品设为**必中物品**（清空原 `guaranteed_items`） |
| `/gtit gift random <count> [yesNBT\|noNBT]` | 将背包物品设为**随机物品池**，并设置抽取数量（清空原 `random_items`，设 `random_count = <count>`） |
| `/gtit gift reset` | 恢复默认配置（必中物品 + 随机池 + 抽取数全部重置） |
| `/gtit gift claimreset [all\|玩家名]` | 重置新手礼包领取状态（支持在线/离线玩家，**支持控制台执行**） |

### 2.1 参数详解

#### `certain` 子命令

| 参数 | 必填 | 默认值 | 说明 |
|------|------|--------|------|
| `yesNBT` / `noNBT` | 否 | `noNBT` | 是否记录背包物品的 NBT 数据 |

- 读取玩家**整个 `mainInventory`**（0-35 共 36 格）中的所有非空物品作为必中物品。
- 执行后调用 `GiftConfig.setGuaranteedItems(entries)` + `saveConfig()`，立即写盘。

#### `random` 子命令

| 参数 | 必填 | 默认值 | 说明 |
|------|------|--------|------|
| `<count>` | 否 | `2` | 从随机池抽取的数量；若省略则使用默认值 2 |
| `yesNBT` / `noNBT` | 否 | `noNBT` | 是否记录背包物品的 NBT 数据 |

> 📌 **省略 count 时**：若第三个参数为 `yesNBT` / `noNBT`，则 `count` 使用默认值 2，并按末尾标记解析 NBT。

#### `claimreset` 子命令

| 参数 | 必填 | 默认值 | 说明 |
|------|------|--------|------|
| `all` | 二选一 | — | 重置所有玩家的领取状态（在线 + 离线） |
| `玩家名` | 二选一 | — | 重置指定玩家的领取状态（**支持离线玩家**） |

- **在线玩家**：直接修改内存 NBT（`PERSISTED_NBT_TAG` 中的 `gtit_received_starter_gift` 字段）。
- **离线玩家**：通过 `usercache.json` 查找 UUID，回退到扫描 `playerdata/*.dat` 文件，安全读写（`CompressedStreamTools.safeWrite`）。
- **重置后的效果**：玩家下次登录时自动发放新手宝箱。
- **NBT 键名常量**：`GIFT_CLAIMED_KEY = "gtit_received_starter_gift"`。

> ⚠️ **`claimreset` 是唯一支持控制台执行的子命令**，便于服主在玩家不在线时批量重置。

---

## 3. `/gtit nekovm`（猫猫售货机）指令表

猫猫售货机指令分为交易管理、配置管理、冷却管理、标签页管理、帮助五类。

### 3.1 交易管理

| 指令 | 说明 |
|------|------|
| `/gtit nekovm edit <标签页ID> [顺序ID] [冷却时间] [绑定ID] [yesNBT\|noNBT]` | 编辑/创建交易条目（读取背包与工具栏物品） |
| `/gtit nekovm list [标签页]` | 列出交易条目（不写标签页则列出全部，按 `tabId` 分组、`orderId` 升序） |
| `/gtit nekovm edithelp` | 显示编辑帮助（详细说明 `edit` 参数与物品布局） |
| `/gtit nekovm delete <标签页> <顺序ID>` | 删除指定交易条目（按 `tabId + orderId` 定位） |

### 3.2 配置管理

| 指令 | 说明 |
|------|------|
| `/gtit nekovm reload` | 热重载交易配置（`nekovm_trades.json`）和标签页配置（`nekovm_pages.json`），无需重启服务器 |
| `/gtit nekovm save` | 手动保存当前运行时交易数据到 `config/gtit/nekovm_trades.json` |

> 📌 **`reload` 流程**：`NekoPageRegistry.reload()` → `NekoBqBridge.clearAllTriggers()` → `NekoTradeDatabase.INSTANCE.clear()` → `loadAndRegisterTrades()`。**不影响**钱包余额、交易历史（冷却）、收藏夹、ME 输出模式状态。

### 3.3 冷却管理

| 指令 | 说明 |
|------|------|
| `/gtit nekovm timereset [玩家名]` | 重置玩家（团队）的所有交易冷却，使所有交易立即可用 |

- 不带参数：重置**执行者本人**的所有交易历史（`NekoHistoryManager.INSTANCE.resetAllHistory(playerId)`）。
- 重置计数 = `NekoTradeDatabase.INSTANCE.getAllTradeGroupIds().size()`（当前数据库中注册的交易组数量）。
- 内部会遍历玩家名下所有交易组历史并逐一 `reset`，同时标记脏数据持久化。

> ⚠️ 当前实现的 `timereset` 仅重置执行者本人历史，**不支持作为参数传入其他玩家名**（语法中的 `[玩家名]` 为预留扩展，当前会被忽略）。

### 3.4 标签页管理

| 指令 | 说明 |
|------|------|
| `/gtit nekovm page add <标签页ID> <标签页名字>` | 添加/覆盖标签页（**手持物品作为图标**；名字支持空格） |
| `/gtit nekovm page delet <标签页ID>` | 删除自定义标签页（**ID 1-3 受保护不可删除**） |

#### `page add` 参数

| 参数 | 必填 | 说明 |
|------|------|------|
| `<标签页ID>` | 是 | 正整数；已存在的 ID 会覆盖（名称 + 图标） |
| `<标签页名字>` | 是 | 从 `args[4]` 起拼接，支持空格（如 `"每日任务"`） |

- ID 1-3 为默认标签页（可覆盖名称和图标，**不可删除**）。
- ID 4+ 为自定义标签页。
- 执行后需调用 `/gtit nekovm reload` 使标签页生效。

#### `page delet` 行为

- 仅可删除 `isDefault = false` 的自定义标签页（ID ≥ 4）。
- 删除标签页后，该标签页下的交易会移至"其他"标签页（`tabId = 0`）。

### 3.5 帮助

| 指令 | 说明 |
|------|------|
| `/gtit nekovm pagehelp` | 显示标签页管理帮助（列出当前所有标签页 + 默认/自定义标记） |
| `/gtit nekovm help` | 显示完整帮助（交易管理 + 标签页管理 + 系统命令 + 更多帮助） |

> 📌 不带任何子命令的 `/gtit nekovm` 也会调用 `sendNekoVMHelp` 显示简明帮助。

---

## 4. `edit` 指令详解

`edit` 是猫猫售货机最复杂的子命令，通过读取玩家背包指定槽位的物品，自动组装为一条 `NekoTradeEntry` 写入 `nekovm_trades.json`。

### 4.1 语法

```
/gtit nekovm edit <标签页ID> [顺序ID] [冷却时间] [绑定ID] [yesNBT|noNBT]
```

### 4.2 参数说明表

| 参数位置 | 参数名 | 必填 | 默认值 | 说明 |
|---------|--------|------|--------|------|
| `args[2]` | `<标签页ID>` | ✅ 是 | — | 已注册的标签页 ID（必须存在于 `NekoPageRegistry`，否则提示"标签页 #X 不存在！使用 /gtit nekovm page add 添加"） |
| `args[3]` | `[顺序ID]` | ❌ 否 | `maxOrderId + 1` | 排序 ID；同 `tabId` 内按 `orderId` 升序；与 `tabId` 共同构成条目唯一身份 |
| `args[4]` | `[冷却时间]` | ❌ 否 | `0` 秒 | 交易冷却时间（秒）；`0` = 无冷却 |
| `args[5]` | `[绑定ID]` | ❌ 否 | `""`（空） | BQ 任务 ID；空字符串表示不绑定 BQ 任务 |
| 末尾 | `[yesNBT\|noNBT]` | ❌ 否 | `noNBT` | 是否记录物品 NBT；不填会发送黄色提示"当前默认不记录 NBT" |

> 📌 **末尾标记解析**：`edit` 通过 `parseNbtFlagAtEnd` 逻辑从 `args[args.length - 1]` 检测 `yesNBT` / `noNBT`，命中则 `effectiveLen--`（不计入参数位置计数）。

### 4.3 物品读取规则

`edit` 读取玩家 `mainInventory` 的固定槽位范围，自动区分**需求物品**和**产物物品**：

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
| **需求物品**（`fromItems`） | 背包 slot 9-26（`mainInventory[9]` 到 `mainInventory[26]`） | 不限 | 背包主体前两行；**自动识别猫猫币**并转为 `currency` 字段 |
| **产物物品**（`toItems`） | 快捷栏 slot 0-9（`mainInventory[0]` 到 `mainInventory[9]`） | **最多 10 种** | 快捷栏前 10 格；**无独立 `displayItem` 字段**，slot 0 即 GUI 显示图标 |

> ⚠️ **slot 9 共享**：`edit` 同时读取 slot 9 作为产物和需求槽位。**实际能放需求物品的"安全"槽位是 slot 10-26（17 格）**。若在 slot 9 放置物品，它会被同时计入 `fromItems` 与 `toItems`，建议把 slot 9 留给产物。

### 4.4 猫猫币自动识别

`edit` 在扫描 slot 9-26 时会调用 `NekoCurrencyRegistrar.getNekoCurrencyId(stack)` 判断物品是否为猫猫币：

| 玩家放入的物品 | 系统识别为 |
|---------------|-----------|
| 猫猫币（`gtit:neko_coin`） | `currency`（type=`neko`，amount=堆叠数） |
| 闪烁猫猫币（`gtit:shimmering_neko_coin`） | `currency`（type=`shimmeringNeko`，amount=堆叠数） |
| 其他物品 | `fromItems` 列表中的普通物品 |

#### 同种猫猫币累加

如果玩家在 slot 9-26 放了**多组同种猫猫币**，系统会自动累加数量到 `currency.amount`。

#### 禁止混用两种猫猫币

> ⚠️ **重要**：不支持同时使用猫猫币和闪烁猫猫币。如果检测到两种猫猫币，系统会拒绝并提示：
>
> `不支持同时使用猫猫币和闪烁猫猫币！请只放一种`

### 4.5 无独立 `displayItem` 字段

V2 不提供独立的 `displayItem` 字段（V1 也无）。GUI 中显示的交易图标就是 `toItems` 中的**第一个物品**（即 slot 0 中的物品）。

- 若想用某个物品作为交易图标但不作为产物，可将其放入 slot 0，其他产物放入 slot 1-9。**但这样会让该物品也作为产物发放**。
- V2 **不支持**"仅显示用"的图标物品。

### 4.6 条目身份与覆盖规则

- **唯一身份**：`tabId + orderId` 共同构成交易条目的唯一身份。
- **已存在则覆盖**：若同一 `tabId + orderId` 的条目已存在，`edit` 会更新其 `currency` / `fromItems` / `toItems` / `cooldown` / `bqQuestId`，并以黄色提示"已覆盖 X 标签页的条目 #Y"。
- **不存在则新建**：若不存在，新建一条 `NekoTradeEntry` 加入 `trades` 列表，以绿色提示"已添加 X 标签页的条目 #Y"。
- **自动顺序 ID**：若未指定 `orderId`，调用 `getNextOrderId(trades, tabId)` 返回 `maxOrderId + 1`。

### 4.7 执行后流程

1. 调用 `NekoTradeConfig.save(data)` 写入 `nekovm_trades.json`。
2. 调用 `NekoTradeRegistryV2.reload()` 热重载，使新条目立即生效（无需手动 `reload`）。

> 📌 **`edit` 已自动重载**：与 `page add` 不同，`edit` 内部会自动调用 `reload`，无需再手动执行 `/gtit nekovm reload`。

---

## 5. NBT 标记说明

`/gtit gift certain` / `/gtit gift random` / `/gtit nekovm edit` 三个子命令均支持末尾 NBT 标记。

| 标记 | 行为 | 适用子命令 |
|------|------|-----------|
| `yesNBT` | 记录物品 NBT（写入 `nbtBase64` 字段，Base64 编码的 `NBTTagCompound`） | `certain` / `random` / `edit` |
| `noNBT` | 不记录 NBT（`nbtBase64 = null`） | `certain` / `random` / `edit` |
| 不填 | 默认 `noNBT`，并向玩家发送黄色提示 | `certain` / `random` / `edit` |

### 5.1 `yesNBT` 记录的 NBT 内容

启用 `yesNBT` 时，系统会记录以下 NBT 信息：

- **附魔**（`ench` 列表）
- **自定义名称**（`display.Name` / `display.Lore`）
- **GT 机器配置**（GT5U 物品的 NBT，如电路配置、模式设置等）
- **其他自定义 NBT**（完整 `NBTTagCompound`）

### 5.2 解析逻辑

`parseNbtFlagAtEnd(args, player, commandExample)` 工作流程：

1. 取 `args[args.length - 1]` 转小写。
2. 若为 `yesnbt` → 返回 `true`（记录 NBT）。
3. 若为 `nonbt` → 返回 `false`（不记录）。
4. 否则 → 返回 `false`，并向玩家发送黄色提示："当前默认不记录 NBT。如需记录 NBT，请在指令末尾添加 yesNBT"，附完整指令结构示例。

---

## 6. Tab 补全层级表

GTIT 指令支持多层级 Tab 补全，每层根据前一参数动态生成候选词。

### 6.1 第 1 层（`args.length == 1`）

| 候选词 | 说明 |
|--------|------|
| `gift` | 新手礼包子命令组 |
| `nekovm` | 猫猫售货机子命令组 |

### 6.2 第 2 层（`args.length == 2`）

| `args[0]` | 候选词 |
|-----------|--------|
| `gift` | `certain` / `random` / `reset` / `claimreset` |
| `nekovm` | `edit` / `list` / `edithelp` / `delete` / `reload` / `save` / `timereset` / `page` / `pagehelp` / `help` |

### 6.3 第 3 层（`args.length == 3`）

| `args[0]` | `args[1]` | 候选词 |
|-----------|-----------|--------|
| `gift` | `certain` / `random` | `yesNBT` / `noNBT` |
| `gift` | `claimreset` | `all` + 当前所有在线玩家名 |
| `nekovm` | `edit` / `list` / `delete` | 所有已注册的标签页 ID（来自 `NekoPageRegistry.getPageIds()`） |
| `nekovm` | `page` | `add` / `delet` |

### 6.4 第 4 层（`args.length == 4`）

| `args[0]` | `args[1]` | `args[2]` | 候选词 |
|-----------|-----------|-----------|--------|
| `gift` | `random` | （任意 count） | `yesNBT` / `noNBT` |
| `nekovm` | `edit` / `delete` | 标签页 ID（已存在） | 该标签页下所有已有的 `orderId`（来自 `NekoTradeConfig.load()`） |
| `nekovm` | `page` | `delet` | 所有 `isDefault = false` 的自定义标签页 ID |

### 6.5 第 7 层（`args.length == 7`）

| `args[0]` | `args[1]` | 候选词 |
|-----------|-----------|--------|
| `nekovm` | `edit` | `yesNBT` / `noNBT`（对应 `/gtit nekovm edit <tabId> <顺序ID> <冷却> <绑定ID> [yesNBT\|noNBT]` 末尾参数） |

> 📌 **Tab 补全容错**：所有 `NekoPageRegistry` / `NekoTradeConfig` 调用均包裹在 `try-catch` 中，注册表未初始化时返回空列表，不会崩溃。

---

## 7. 使用示例

### 7.1 新手礼包示例

#### 示例 1：把当前背包物品设为必中物品（不记录 NBT）

```
/gtit gift certain
```

输出：`必中物品已更新为当前背包内容（X项，NBT：关闭）`

#### 示例 2：设置随机池为背包物品，抽取 3 枚，记录附魔 NBT

```
/gtit gift random 3 yesNBT
```

输出：`随机物品已更新（X项，随机数：3，NBT：开启）`

#### 示例 3：重置所有玩家的礼包领取状态（控制台执行）

```
gtit gift claimreset all
```

输出：
```
已重置所有玩家的新手礼包领取状态
  在线: 3  离线: 12
更新完毕，相关玩家下次登录时自动发放新手宝箱
```

#### 示例 4：重置离线玩家 "Steve" 的领取状态

```
gtit gift claimreset Steve
```

输出：`已重置离线玩家 Steve 的新手礼包领取状态`

### 7.2 猫猫售货机示例

#### 示例 5：在标签页 3 添加一条交易（用背包物品）

```
/gtit nekovm edit 3
```

- 系统自动分配 `orderId = maxOrderId + 1`，冷却 0 秒，不绑定 BQ，不记录 NBT。
- 读取 slot 9-26 为需求物品，slot 0-9 为产物物品。

#### 示例 6：覆盖标签页 3 的第 5 条交易，冷却 60 秒

```
/gtit nekovm edit 3 5 60
```

输出：`已覆盖 GTIT 标签页的条目 #5（NBT：关闭）`

#### 示例 7：编辑交易，绑定 BQ 任务 ID，并记录 NBT

```
/gtit nekovm edit 4 2 79200 AAAAAAAAAAAAAAAAAAAAADw== yesNBT
```

- 标签页 4、顺序 ID 2、冷却 79200 秒（22 小时）、绑定 BQ 任务、记录 NBT。

#### 示例 8：列出标签页 1 的所有交易

```
/gtit nekovm list 1
```

输出格式（按 `orderId` 升序）：
```
=== 猫猫币 标签页 ===
#1  产物: neko_coinx4  需求: iron_ingotx32
#2  产物: ...
```

#### 示例 9：删除标签页 3 的第 2 条交易

```
/gtit nekovm delete 3 2
```

输出：`已删除 GTIT 标签页的条目 #2`

#### 示例 10：重置自己的所有交易冷却

```
/gtit nekovm timereset
```

输出：`已重置 12 个交易的冷却`

#### 示例 11：添加自定义标签页（手持钻石作为图标）

```
/gtit nekovm page add 6 每日任务
```

输出：
```
已添加标签页 #6: 每日任务
提示：使用 /gtit nekovm reload 使标签页生效
```

#### 示例 12：删除自定义标签页 #6

```
/gtit nekovm page delet 6
```

输出：`已删除标签页 #6: 每日任务`

#### 示例 13：热重载配置

```
/gtit nekovm reload
```

输出：`猫猫币交易配置已热重载`

#### 示例 14：保存当前运行时数据到文件

```
/gtit nekovm save
```

输出：`猫猫币交易数据已保存到配置文件`

---

## 8. 相关页面

- [新手礼包](Starter-Gift.md) — `/gtit gift` 子命令操作的配置文件与发放机制
- [猫猫售货机总览](Neko-Vending-Machine.md) — `/gtit nekovm` 子命令管理的机器
- [交易系统](NekoVM-Trades.md) — `edit` 指令物品布局与交易条目字段
- [配置文件详解](NekoVM-Config.md) — `nekovm_trades.json` / `nekovm_pages.json` 字段说明
- [BQ 集成与冷却](NekoVM-BQ-and-Cooldown.md) — `绑定ID`（`bqQuestId`）格式与冷却缩放
- [界面与标签页](NekoVM-GUI.md) — 标签页系统、`page add/delet` 影响的 GUI 显示
- [Home](Home.md)

---

*最后更新：v1.6.34 · 数值核查基准：v1.6.35 核查修正*
