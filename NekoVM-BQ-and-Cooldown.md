> [返回首页](Home.md)

# BQ 集成与冷却

> 猫猫售货机 V2 通过 `NekoBqBridge` 与 BetterQuesting 模组深度集成，支持用 BQ 任务作为交易前置条件。冷却系统则限制玩家在一段时间内重复交易同一交易组，并支持团队缩放与冷却完毕播报。

---

## 1. BQ 任务门控

### 1.1 服务端锁定

BQ 任务门控在**服务端**实现，确保货币扣减前先检查 BQ 任务完成状态：

| 检查时机 | 在 `NekoTradeExecutor.checkTrade` 流程中，**货币扣减之前** |
|---------|--------------------------------------------------------|
| **检查逻辑** | 调用 `NekoBqBridge.isQuestCompleted(playerId, questId)` |
| **未完成** | 拒绝交易，返回 `BQ_LOCKED` 状态 |
| **已完成** | 继续后续检查（冷却 → 钱包 → 物品） |
| **BQ 未加载** | 安全回退，返回 `true`（不锁定，允许交易） |

### 1.2 客户端显示

| 状态 | 视觉表现 |
|------|---------|
| **BQ 锁定** | 金色 `LOCKED` 文字 + 半透明黑色遮罩 |
| **BQ 已完成** | 无遮罩，正常显示（绿色边框表示可交易） |

> 📌 客户端通过 GUI 同步值 `bqLockStatusSync` 接收 BQ 锁定状态，在 GUI 打开时刷新。

---

## 2. 事件同步

### 2.1 NekoBqBridge 事件监听

`NekoBqBridge` 注册到两个事件总线：

| 事件总线 | 监听事件 | 处理逻辑 |
|---------|---------|---------|
| `MinecraftForge.EVENT_BUS` | `QuestEvent`（BQ 任务完成/重置） | `COMPLETED` → `setQuestCompleted` 更新缓存；`RESET` → `setQuestUncompleted` 移除缓存 |
| `FMLCommonHandler.instance().bus()` | `PlayerEvent.PlayerLoggedInEvent`（玩家登录） | 遍历所有交易组的 BQ 绑定，查询 BQ API 同步缓存 |

### 2.2 跨会话同步

BQ 的 `QuestEvent` 只在任务状态变化时触发。玩家在之前的会话中完成的任务不会在登录时触发事件，因此需要主动查询 BQ API 同步状态到缓存。

**玩家登录时的同步流程**：

```
玩家登录（PlayerLoggedInEvent）
  ↓
NekoBqBridge.onPlayerLogin(event)
  ↓
遍历 NekoTradeDatabase 中所有交易组
  ↓
对每个绑定了 bqQuestId 的交易组：
  ├─ 解析 bqQuestId 字符串为 UUID（NekoBqQuestIdParser.parse）
  ├─ 查询 BQ API：QuestDatabase.INSTANCE.get(questId).isComplete(playerId)
  └─ 已完成 → setQuestCompleted(playerId, questId) 更新缓存
  ↓
记录已同步的 questId，避免同一任务被多个交易组重复查询
```

### 2.3 缓存机制

`NekoBqBridge` 维护两个缓存：

| 缓存 | 类型 | 用途 |
|------|------|------|
| `questTriggers` | `Map<UUID, Set<UUID>>` | questId → 关联交易组ID集合；任务完成时触发交易组刷新 |
| `completedQuestsCache` | `Map<UUID, Set<UUID>>` | playerId → 已完成 questId 集合；避免重复查询 BQ API |

> 📌 `isQuestCompleted` 查询时先检查 `completedQuestsCache`，命中则直接返回 `true`，未命中才调用 BQ API。

---

## 3. bqQuestId 格式

`bqQuestId` 字段是字符串，支持**三种格式**，由 `NekoBqQuestIdParser.parse()` 统一解析为 UUID。

| 格式 | 示例 | 说明 | 推荐度 |
|------|------|------|--------|
| **Base64** | `AAAAAAAAAAAAAAAAAAAADw==` | 16 字节 Base64 编码；**直接从 BQ 任务文件名复制** | ✅ **推荐** |
| **high:low** | `123456:7890` | 两个 long 值（最高位 / 最低位），用 `:` 分隔 | ✅ 支持 |
| **标准 UUID** | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` | 标准 UUID 字符串，含 `-` | ✅ 支持 |

### 3.1 自动检测规则

`NekoBqQuestIdParser.parse(input)` 按以下顺序自动检测格式：

1. **包含 `:`** → 按 `high:low` 格式解析（split 后 `Long.parseLong` 两部分）
2. **包含 `-`** → 按标准 UUID 格式解析（`UUID.fromString`）
3. **其他** → 按 Base64 格式解码（要求解码后恰好 16 字节）
4. **解析失败** → 返回 `null`（无效格式）

### 3.2 获取 Base64 格式的 bqQuestId

BQ 任务在磁盘上以 UUID 命名的 JSON 文件存储，文件名即 Base64 编码的任务 ID。推荐直接从 BQ 任务文件名复制：

```
<world>/betterquesting/Quests/<category>/<base64_quest_id>.json
```

例如文件名 `AAAAAAAAAAAAAAAAAAAADw==.json`，则 `bqQuestId` 字段填 `AAAAAAAAAAAAAAAAAAAADw==`。

---

## 4. BQ 未加载时的安全回退

| 场景 | 行为 |
|------|------|
| **BQ 未加载**（`bqLoaded=false`） | `isQuestCompleted` 直接返回 `true`（不锁定，允许交易） |
| **任务不存在**（`quest == null`） | 返回 `true`（安全回退） |
| **BQ 类加载失败**（`NoClassDefFoundError`） | 返回 `true`（安全回退）+ 日志警告 |
| **其他异常** | 返回 `true`（安全回退）+ 日志警告 |

> ⚠️ **设计原则**：BQ 未加载或异常时**不阻断交易**，避免因 BQ 模组问题导致售货机完全无法使用。这等同于"无 BQ 锁定"。

### 4.1 BQ 加载检测

`NekoBqBridge.init()` 通过反射检测 BQ 是否加载：

```java
Class.forName("betterquesting.api.questing.IQuest");
// 不抛异常 → bqLoaded = true
// 抛 ClassNotFoundException → bqLoaded = false
```

### 4.2 @Optional.Method 防护

所有引用 BQ 类的方法都带 `@Optional.Method(modid = "betterquesting")` 注解，BQ 未加载时方法体被剥离，避免类加载触发 BQ 类引用导致崩溃。

---

## 5. 冷却系统

### 5.1 冷却字段

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `cooldown` | int（秒） | 0 | 冷却时间；`0` = 无冷却 |

> 📌 `cooldown` 在交易条目（`NekoTradeEntry`）和交易组（`NekoTradeGroup`）中都有定义，最终生效的是交易组的 `cooldown`。

### 5.2 冷却计算

| 项目 | 说明 |
|------|------|
| **触发时机** | 交易成功执行后，记录交易时间到 `NekoTradeHistory` |
| **冷却判定** | `当前时间 - 上次交易时间 ≥ cooldown` 则冷却已过 |
| **剩余时间** | `NekoTradeHistory.getCooldownRemaining(cooldown)` 返回剩余秒数 |
| **持久化** | `NekoTradeHistory` 通过 NBT 持久化，服务器重启不丢失 |

### 5.3 冷却缩放（团队）

冷却缩放基于 GTNHLib Teams API 实现：**冷却内最大交易次数上限 = 团队在线成员数**。

| 场景 | `maxTradesInCooldown` | 说明 |
|------|----------------------|------|
| **无团队 / GTNHLib 不可用** | 1（默认） | 个人限制，冷却内只能交易 1 次 |
| **团队中（N 人在线）** | N | 团队共享冷却，冷却内团队成员合计可交易 N 次 |

> 📌 **团队查询**：通过 `TeamManager.getTeamByPlayer(uuid)` 获取玩家所在团队，再统计在线成员数。
>
> **GUI 显示**：当 `maxTradesInCooldown > 1` 时，tooltip 显示深青色 `冷却次数: 剩余/上限 (团队缩放)` 信息。

### 5.4 冷却状态视觉

| 状态 | GUI 表现 |
|------|---------|
| **冷却中** | 青色时间文字（剩余秒数） + 半透明黑色遮罩 |
| **冷却已过** | 无遮罩，绿色边框（可交易） |

---

## 6. 冷却播报

### 6.1 播报机制

冷却完毕时，`NekoNotificationScheduler` 自动向玩家所在团队的全体在线成员广播消息和音效。

| 项目 | 值 |
|------|----|
| **检查间隔** | `CHECK_INTERVAL = 200 tick`（≈ 10 秒） |
| **调度器** | `NekoNotificationScheduler`（服务端定时检查，**不依赖机器 TileEntity**） |
| **触发条件** | `history.isNotificationQueued() == true` 且 `history.getCooldownRemaining(cooldown) == 0` |
| **触发事件** | `@SubscribeEvent onServerTick`（服务端 tick 事件） |

### 6.2 广播对象

| 场景 | 广播对象 |
|------|---------|
| **有团队** | 团队所有在线成员（`TeamManager.forEachOnlineTeamMember`） |
| **无团队** | 仅玩家本人 |
| **GTNHLib 不可用** | 回退到个人播报（`NoClassDefFoundError` 时 `try-catch`） |

### 6.3 播报内容

| 项目 | 内容 |
|------|------|
| **消息前缀** | 黄色 `[猫猫售货机] ` |
| **消息正文** | 绿色 `交易组「{组名}」冷却已结束，可以再次交易！` |
| **组名来源** | `group.getCategory().getKey()`（交易组分类的 key） |
| **音效** | `random.orb`（经验球音效） |
| **音效参数** | 音量 `0.2F` / 音调 `1.8F`（与 VM 模组同款） |

**完整消息示例**：
```
[猫猫售货机] 交易组「周期领取」冷却已结束，可以再次交易！
```
（`[猫猫售货机]` 为黄色，正文为绿色）

### 6.4 通知标记字段

`NekoTradeHistory` 中的 `notificationQueued` 字段控制是否需要播报：

| 字段值 | 含义 |
|--------|------|
| `true` | 有待发出的冷却完毕通知 |
| `false` | 无需通知（已播报或未触发冷却） |

**生命周期**：
1. 交易成功 + 有冷却 → `setNotificationQueued(true)`（在 `NekoTradeExecutor.executeTrade` 中设置）
2. `NekoNotificationScheduler` 检查到 `notificationQueued=true` 且冷却已过 → 播报
3. 播报后 → `setNotificationQueued(false)` + `markDirty`（持久化）

---

## 7. 冷却重置指令

| 指令 | 作用 |
|------|------|
| `/gtit nekovm timereset [玩家名]` | 重置该玩家**所有交易组**的交易历史（冷却清零） |

**参数说明**：

| 参数 | 说明 |
|------|------|
| `[玩家名]` | 可选；不填则重置执行者本人；填写则重置指定玩家（需 OP 权限） |

**效果**：
- 清除该玩家所有 `NekoTradeHistory` 记录
- 所有冷却立即结束
- `notificationQueued` 标记清零
- 玩家可立即再次交易所有交易组

---

## 8. 交易历史

### 8.1 NekoHistoryManager

`NekoHistoryManager`（单例 `INSTANCE`）管理所有玩家的交易历史：

| 方法 | 作用 |
|------|------|
| `init(world)` | 服务器启动时加载历史数据 |
| `getHistory(playerId, groupId)` | 获取指定玩家×交易组的历史记录 |
| `resetAllHistory(playerId)` | 重置该玩家所有交易组历史（`timereset` 指令调用） |
| `markDirty(playerId)` | 标记玩家历史数据为已修改（触发持久化） |

### 8.2 NekoTradeHistory

`NekoTradeHistory` 记录单个玩家×单个交易组的交易历史：

| 字段 | 类型 | 说明 |
|------|------|------|
| `lastTradeTime` | long | 上次交易时间（毫秒时间戳） |
| `tradeCount` | int | 总交易次数（累计） |
| `usedTradesInCooldown` | long | 当前冷却周期内已用交易次数 |
| `notificationQueued` | boolean | 是否有待播报的冷却完毕通知 |

> 📌 **持久化**：`NekoTradeHistory` 通过 NBT 持久化，支持向后兼容（`hasKey` 检查旧字段）。

---

## 9. 关键参数速查表

| 参数 | 值 | 来源类 | 说明 |
|------|----|--------|------|
| `CHECK_INTERVAL` | 200 tick（≈10 秒） | `NekoNotificationScheduler` | 冷却完毕检查周期 |
| `random.orb` 音量 | `0.2F` | `NekoNotificationScheduler` | 冷却完毕音效音量 |
| `random.orb` 音调 | `1.8F` | `NekoNotificationScheduler` | 冷却完毕音效音调 |
| `maxTradesInCooldown` 默认 | 1 | `NekoTradeItemDisplay` | 无团队时的冷却内最大交易次数 |
| 安全回退返回值 | `true` | `NekoBqBridge` | BQ 未加载/异常时不锁定交易 |

---

## 10. 相关页面

- [猫猫售货机总览](Neko-Vending-Machine.md) — 机器结构、货币系统、ME 连接
- [交易系统](NekoVM-Trades.md) — 交易条目字段、`bqQuestId` 字段、执行流程
- [界面与标签页](NekoVM-GUI.md) — BQ 锁定显示、冷却状态视觉
- [配置文件详解](NekoVM-Config.md) — `nekovm_trades.json` 中 `bqQuestId` / `cooldown` 字段
- [指令系统](Commands.md) — `/gtit nekovm timereset` 等指令详解

---

*最后更新：v1.6.34 · 数值核查基准：v1.6.35 核查修正*
