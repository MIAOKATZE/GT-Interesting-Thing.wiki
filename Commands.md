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

GTIT 指令分两个子命令组，共 9 个子命令：

| 子命令组 | 子命令数 | 主要用途 |
|---------|---------|---------|
| `/gtit gift` | 5 个 | 新手礼包配置、领取名单查询与状态重置 |
| `/gtit nekovm` | 4 个 | 猫猫售货机可视化编辑模式开关、热重载、冷却重置 |

### 1.2 控制台执行说明

| 子命令 | 是否支持控制台执行 |
|--------|------------------|
| `/gtit gift claimlist` | ✅ 支持 |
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
| `/gtit gift claimlist` | 列出所有已领取新手礼包的玩家（在线 + 离线，**支持控制台执行**） |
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

#### `claimlist` 子命令

| 参数 | 必填 | 说明 |
|------|------|------|
| 无 | — | 不接受参数 |

- **在线玩家**：遍历 `playerEntityList`，检查内存 NBT（`PERSISTED_NBT_TAG` 中的 `gtit_received_starter_gift`）。
- **离线玩家**：扫描 `playerdata/*.dat`（路径 `.dat 根 → ForgeData → PlayerPersisted → gtit_received_starter_gift`），通过 `usercache.json` 反查玩家名，查不到则显示 UUID。
- **输出**：分组显示在线 / 离线名单与人数，并给出合计。
- **支持控制台执行**。

> 📌 重置前先用 `claimlist` 查看已领取名单，便于精准 `claimreset`。

#### `claimreset` 子命令

| 参数 | 必填 | 默认值 | 说明 |
|------|------|--------|------|
| `all` | 二选一 | — | 重置所有玩家的领取状态（在线走内存 NBT + 离线扫描 `.dat`） |
| `玩家名` | 二选一 | — | 重置指定玩家的领取状态（**支持离线玩家**） |

- **在线玩家**：直接修改内存 NBT（`PERSISTED_NBT_TAG` 中的 `gtit_received_starter_gift` 字段）。
- **离线玩家**：通过 `usercache.json` 查找 UUID，回退到扫描 `playerdata/*.dat` 文件，安全读写（`CompressedStreamTools.safeWrite`）；离线路径走 `ForgeData → PlayerPersisted` 正确层级。
- **重置后的效果**：玩家下次登录时自动发放新手宝箱。
- **NBT 键名常量**：`GIFT_CLAIMED_KEY = "gtit_received_starter_gift"`。

> ⚠️ **`claimlist` 与 `claimreset` 是唯二支持控制台执行的 `gift` 子命令**，便于服主在玩家不在线时查看与批量重置。

> ✅ **v1.7.35 离线修复**：此前 `claimreset` 对离线玩家实际无效——离线代码直接在 `.dat` 根 NBT 上查找 `PlayerPersisted`，但该键实际位于 `ForgeData` 子标签下（`player.getEntityData()` 返回的正是这个 ForgeData 子标签），故离线路径永远命中失败、永远报"无需重置"。现已修正为 `ForgeData → PlayerPersisted` 正确路径。

---

## 3. `/gtit nekovm`（猫猫售货机）指令表

> 📌 自 V2 起，猫猫售货机的交易条目、标签页、抽奖、签到等配置均通过 **GUI 可视化编辑模式**完成（`/gtit nekovm edit on` 开启后在 GUI 内直接增删改）。`/gtit nekovm` 指令组仅保留系统级操作（编辑模式开关、热重载、冷却重置、帮助），不再承担条目编辑职责。

| 指令 | 说明 |
|------|------|
| `/gtit nekovm edit on\|off` | 开启/关闭可视化配置编辑模式（仅玩家可执行） |
| `/gtit nekovm reload` | 热重载交易配置（`nekovm_trades.json`）和标签页配置（`nekovm_pages.json`），无需重启服务器 |
| `/gtit nekovm timereset` | 重置执行者本人（团队）的所有交易冷却，使所有交易立即可用 |
| `/gtit nekovm help` | 显示完整帮助（编辑模式 + 系统命令） |

### 3.1 `edit`（可视化编辑模式）

```
/gtit nekovm edit on|off
```

- 开启后打开猫猫售货机 GUI，左键点击交易条目即可编辑；关闭后退出编辑模式。
- 仅 OP 可执行（指令本身已要求 OP 权限），**仅玩家可执行**（需打开 GUI）。

### 3.2 `reload`（热重载）

- 重载交易与标签页配置，**不影响**钱包余额、交易历史（冷却）、收藏夹、ME 输出模式状态。
- 重载后会向全服广播最新交易/标签页配置，刷新所有客户端缓存。

### 3.3 `timereset`（冷却重置）

- 重置**执行者本人**（团队）的所有交易历史（`NekoHistoryManager.INSTANCE.resetAllHistory(playerId)`），使所有交易立即可用。
- 重置计数 = `NekoTradeDatabase.INSTANCE.getAllTradeGroupIds().size()`（当前数据库中注册的交易组数量）。
- **仅重置执行者本人**，不支持作为参数传入其他玩家名。

### 3.4 `help`（帮助）

- 显示完整帮助：编辑模式说明 + 系统命令。

> 📌 不带任何子命令的 `/gtit nekovm` 也会显示简明帮助。

---

## 4. 可视化编辑模式（替代旧版指令编辑）

V2 的交易条目、标签页编辑已全部迁移到 GUI 可视化操作，**不再使用指令读取背包槽位**：

1. 执行 `/gtit nekovm edit on` 进入编辑模式。
2. 打开猫猫售货机 GUI，左键点击交易条目进行编辑/新建/删除。
3. 标签页管理、抽奖配置、签到奖励也在此模式下编辑。
4. 完成后 `/gtit nekovm edit off` 退出（编辑结果即时落盘，通常无需手动 `reload`）。

> 详细的 GUI 操作与交易条目字段（`fromItems` / `toItems` / `currency` / `cooldown` / `bqQuestId` 等）请参见 [交易系统](NekoVM-Trades.md) 与 [界面与标签页](NekoVM-GUI.md)。

---

## 5. NBT 标记说明

`/gtit gift certain` / `/gtit gift random` 两个子命令支持末尾 NBT 标记（猫猫售货机的条目编辑已迁移至可视化 GUI，不再使用指令 NBT 标记）。

| 标记 | 行为 | 适用子命令 |
|------|------|-----------|
| `yesNBT` | 记录物品 NBT（写入 `nbtBase64` 字段，Base64 编码的 `NBTTagCompound`） | `certain` / `random` |
| `noNBT` | 不记录 NBT（`nbtBase64 = null`） | `certain` / `random` |
| 不填 | 默认 `noNBT`，并向玩家发送黄色提示 | `certain` / `random` |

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
| `gift` | `certain` / `random` / `reset` / `claimlist` / `claimreset` |
| `nekovm` | `edit` / `reload` / `timereset` / `help` |

### 6.3 第 3 层（`args.length == 3`）

| `args[0]` | `args[1]` | 候选词 |
|-----------|-----------|--------|
| `gift` | `certain` / `random` | `yesNBT` / `noNBT` |
| `gift` | `claimreset` | `all` + 当前所有在线玩家名 |
| `nekovm` | `edit` | `on` / `off` |

> 📌 **Tab 补全容错**：所有动态候选词（玩家名等）来自服务器实时状态，注册表未初始化时返回空列表，不会崩溃。

### 6.4 第 4 层（`args.length == 4`）

| `args[0]` | `args[1]` | `args[2]` | 候选词 |
|-----------|-----------|-----------|--------|
| `gift` | `random` | （任意 count） | `yesNBT` / `noNBT` |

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

#### 示例 3：查看所有已领取新手礼包的玩家

```
/gtit gift claimlist
```

输出：
```
===== 已领取新手礼包的玩家 =====
在线 (3): Steve, Alex, Notch
离线 (12): Herobrine, ...
合计: 15 人
```

- 在线玩家读内存 NBT；离线玩家扫描 `playerdata/*.dat` 并通过 `usercache.json` 反查名（查不到显示 UUID）。

#### 示例 4：重置所有玩家的礼包领取状态（控制台执行）

```
gtit gift claimreset all
```

输出：
```
已重置所有玩家的新手礼包领取状态
  在线: 3  离线: 12
更新完毕，相关玩家下次登录时自动发放新手宝箱
```

#### 示例 5：重置离线玩家 "Steve" 的领取状态

```
gtit gift claimreset Steve
```

输出：`已重置离线玩家 Steve 的新手礼包领取状态`

### 7.2 猫猫售货机示例

#### 示例 6：开启可视化编辑模式

```
/gtit nekovm edit on
```

输出：
```
[编辑模式] 已开启可视化配置编辑模式
打开猫猫售货机 GUI，左键点击交易条目进行编辑
使用 /gtit nekovm edit off 退出编辑模式
```

- 开启后打开 GUI 即可编辑交易条目、标签页、抽奖、签到等配置。

#### 示例 7：关闭编辑模式

```
/gtit nekovm edit off
```

输出：`[编辑模式] 已关闭可视化配置编辑模式`

#### 示例 8：热重载配置

```
/gtit nekovm reload
```

输出：`猫猫币交易配置已热重载`

- 重载后会向全服广播最新交易/标签页配置。

#### 示例 9：重置自己的所有交易冷却

```
/gtit nekovm timereset
```

输出：`已重置 12 个交易的冷却`

- 仅重置执行者本人（团队）的交易历史，不支持指定其他玩家。

#### 示例 10：显示完整帮助

```
/gtit nekovm help
```

输出编辑模式与系统命令的完整帮助。

---

## 8. 相关页面

- [新手礼包](Starter-Gift.md) — `/gtit gift` 子命令操作的配置文件与发放机制
- [猫猫售货机总览](Neko-Vending-Machine.md) — `/gtit nekovm` 子命令管理的机器
- [交易系统](NekoVM-Trades.md) — 可视化编辑模式下的交易条目字段与配置
- [配置文件详解](NekoVM-Config.md) — `nekovm_trades.json` / `nekovm_pages.json` 字段说明
- [BQ 集成与冷却](NekoVM-BQ-and-Cooldown.md) — BQ 任务 ID（`bqQuestId`）格式与冷却缩放
- [界面与标签页](NekoVM-GUI.md) — 标签页系统与 GUI 可视化编辑
- [Home](Home.md)

---

*最后更新：v1.7.35 · 数值核查基准：v1.6.35 核查修正*
