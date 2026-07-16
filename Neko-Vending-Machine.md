> [返回首页](Home.md)

# 猫猫售货机 V2 总览

> 猫猫售货机 V2（Neko Vending Machine V2）是 GTIT 的核心模块。玩家通过完成 BetterQuesting 任务获取猫猫币，再到售货机中兑换物品。V2 完全独立于原版 VendingMachine mod 运行（V1 代码已在 v1.6.19 删除），自带 GUI、钱包、冷却、BQ 集成、ME 网络连接等功能。

---

## 1. 基础信息

| 项目 | 值 |
|------|----|
| **机器注册名** | `gtit.neko_vending_machine` |
| **metaID** | `14610` |
| **父类** | `MTEEnhancedMultiBlockBase`（GT5U 多方块机器基类） |
| **加载策略** | `required-before:gregtech` + `sAfterGTPreload` 队列 + 懒加载结构定义（方案 B3，v1.6.34） |
| **结构定义懒加载** | `NEKO_STRUCTURE_DEFINITION` 字段首次调用 `getStructureDefinition()` 时才构建，避免 `<clinit>` 访问跨 mod Init 产物 |
| **合成配方** | 无序合成（v1.6.20 起） |

---

## 2. 多方块结构

### 2.1 结构尺寸与材料

| 项目 | 值 |
|------|----|
| **尺寸** | 2 宽 × 2 高 × 1 深（共 4 个方块） |
| **外壳方块** | Tin Item Pipe Casing（来自 VendingMachine mod 的 `VendingMachineBlocks.casingBlock`） |
| **控制器位置** | 底层右侧（结构图中的 `~` 标记） |
| **可选仓门** | ME Vending Uplink Hatch（上限 1 个，可嵌入任意 `c` 位置） |

> 📌 **结构核查**：每次结构检查前会重置 `uplinkHatch` 引用，调用 StructureLib 的 5 参数版 `checkPiece(piece, x, y, z, errors)`，由 StructureChecker 自动写入错误信息。基类根据 errors 是否为空设置 `mMachine`。

### 2.2 结构示意图（正面视角）

```
   左  右
上 [c] [c]      ← 上层：两个 Tin Item Pipe Casing
下 [c] [~]      ← 下层：左侧 Casing，右侧为控制器（~）
```

- `c` = Tin Item Pipe Casing（任意 `c` 位置可放 ME Vending Uplink Hatch，最多 1 个）
- `~` = 猫猫售货机控制器（metaID=14610）

### 2.3 结构构建偏移

- 创造模式：`buildPiece(STRUCTURE_PIECE_MAIN, stackSize, hintsOnly, 1, 1, 0)`
- 生存模式：`survivalBuildPiece(..., 1, 1, 0, ...)`
- 偏移量 `(1, 1, 0)` 对应结构定义中 `~` 的位置（下层右侧）

---

## 3. 货币系统

猫猫售货机使用**两种独立货币**，均存储在玩家钱包中（不占背包）。

| 货币 | 注册 ID | 物品注册名 | 用途 |
|------|---------|-----------|------|
| **猫猫币** | `neko` | `gtit:neko_coin` | 基础货币，通过 BQ 任务完成获取 |
| **闪烁猫猫币** | `shimmeringNeko` | `gtit:shimmering_neko_coin` | 高级货币，用于稀有交易 |

> ⚠️ **货币注册时机**：`NekoCurrencyRegistrar.init()` 在 postInit 阶段注册，常量 `NEKO_ID="neko"` / `SHIMMERING_NEKO_ID="shimmeringNeko"`。

---

## 4. 钱包系统

### 4.1 个人钱包

每个玩家拥有独立钱包，存储在服务器磁盘，**不占用背包槽位**。

| 项目 | 值 |
|------|----|
| **存储路径** | `<world>/gtit_neko_wallets/<player_uuid>.dat` |
| **NBT 根节点** | `wallet` (NBTTagCompound) |
| **猫猫币字段** | `neko` (int) |
| **闪烁猫猫币字段** | `shimmeringNeko` (int) |

**NBT 结构示例**：
```nbt
NBTTagCompound root
└── "wallet" (NBTTagCompound)
     ├── "neko" (int)            // 猫猫币余额
     └── "shimmeringNeko" (int)  // 闪烁猫猫币余额
```

### 4.2 团队钱包（GTNHLib Teams 集成）

| 项目 | 说明 |
|------|------|
| **数据扩展** | `NekoTeamData` 注册到 GTNHLib `TeamDataRegistry`（ID = `NekoTeamData.ID`） |
| **团队查询** | `TeamManager.getTeamByPlayer(uuid)` 获取玩家所在团队 |
| **余额共享** | 同团队成员共享同一钱包余额 |
| **持久化** | 团队钱包由 GTNHLib Teams 统一持久化（`team.markDirty()`），不写个人 .dat 文件 |
| **回退策略** | GTNHLib 不可用时（`NoClassDefFoundError`）`try-catch` 回退到个人钱包 |

### 4.3 钱包管理器

`NekoWalletManager`（单例 `INSTANCE`）负责钱包的读写：

- **取钱包**：优先团队钱包（`getTeamWallet`），失败回退 `personalWallets`
- **扣减**：`NekoWallet.tryDeduct`（v1.5.10+ 原子检查并扣减，所有方法 `synchronized`）
- **余额存储**：`ConcurrentHashMap<String, Integer> balances`（key 为货币 ID）

---

## 5. ME 网络连接（可选）

### 5.1 ME Vending Uplink Hatch

| 项目 | 值 |
|------|----|
| **仓门类** | `MTEVendingUplinkHatch`（来自 VendingMachine mod） |
| **数量上限** | 1 个 / 售货机 |
| **作用** | 连接 AE2 ME 网络，从 ME 提取物品/货币，找零注入回 ME |
| **缓存刷新周期** | `REFRESH_CACHE_INTERVAL = 20 tick`（1 秒） |

> 📌 **无 Uplink 时**：GUI 中的 ME 输出模式开关会折叠隐藏，交易产物仅写入售货机出货槽。

### 5.2 ME 传输队列

当玩家启用 ME 输出模式（`meOutputMode=true`）时，交易产出会进入 ME 传输队列，经过延迟后注入 ME 网络。

| 参数 | 值 | 说明 |
|------|----|------|
| **`MAX_ME_QUEUE_SIZE`** | `18` | ME 传输队列最大长度（满时新产出直接写入出货槽，不重试） |
| **`ME_TRANSFER_DELAY_MS`** | `3000L`（3 秒） | 队列条目从入队到注入 ME 的延迟 |

> ⚠️ **重要**：`ME_TRANSFER_DELAY_MS` 实际代码值为 **3000L**（3 秒），不是 3500L。源码注释中部分位置写"3500ms"是历史遗留错误注释，以代码实际值为准。
>
> 时序构成：下落动画 1000ms（`FALL_ANIMATION_DURATION_MS`）+ 粒子动画 2000ms（`ANIMATION_DURATION_MS`）= 总 3000ms（`ME_TRANSFER_DELAY_MS`）。

### 5.3 ME 传输流程

```
交易产出（outputBuffer 队列）
  ↓
onPostTick 逐 tick 投放（受 getDispensingDelay 控制，批次模式分档延迟）
  ↓
写入出货槽 → NekoFallingItemSlotFactory 掉落动画
  ↓
若 meOutputMode=true → meTransferQueue（MAX_ME_QUEUE_SIZE=18）
  ↓
经过 ME_TRANSFER_DELAY_MS（3 秒）后注入 ME 网络
  ↓
注入失败：物品留在出货槽（不重试）
注入成功：物品从出货槽消失，进入 ME 网络
```

---

## 6. 物品下落时序

售货机出货采用**批次模式**（v1.6.28 引入），根据单次交易产出物品总数分档控制下落间隔，让多物品交易视觉上更顺滑。

### 6.1 分档延迟表

| 单次产出物品数 | 投放间隔（tick） | 投放间隔（秒） | 备注 |
|---------------|-----------------|---------------|------|
| **1 个** | 0 tick | 0 秒 | 单物品无间隔，立即下落 |
| **2 个** | 6-10 tick | 0.3-0.5 秒 | `6 + rand(5)`，随机化 |
| **3 个及以上** | 2-6 tick | 0.1-0.3 秒 | `2 + rand(5)`，随机化 |

> 📌 **批次 ≥5 时**：每次下落 1-2 个（50% 概率额外投放一个），让大批次更快完成。

### 6.2 批次状态字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `currentBatchSize` | int | 当前批次物品总数 |
| `dispensedInBatch` | int | 当前批次已投放的物品数 |
| `batchActive` | boolean | 是否有批次正在进行 |
| `currentBatchDelay` | int | 批次内投放间隔（tick，由 `currentBatchSize` 分档决定） |
| `batchRandom` | `java.util.Random` | 随机数生成器（用于批次延迟和每次下落数量随机化） |

### 6.3 批次生命周期

1. `startBatch(count)`：交易执行时调用，设置 `currentBatchSize` 和 `currentBatchDelay`
2. `dispenseItems()`：逐 tick 投放，每次投放后 `dispensedInBatch++`
3. 所有物品投放完成 → 自动调用 `endBatch()` 清理状态
4. 交易失败回滚 → 立即调用 `endBatch()` 清理残留状态

---

## 7. 猫猫币取出操作

在售货机 GUI 中，玩家可以直接从猫猫币槽取出猫猫币到背包（仅限个人钱包模式）：

| 操作 | 取出数量 |
|------|---------|
| **普通点击（左键/右键）** | 弹出 1 个猫猫币 |
| **Ctrl + 点击** | 弹出一组（64 个）猫猫币 |

> 📌 取出操作会从钱包余额中扣减对应数量，余额不足时无法取出。

---

## 8. 关键参数速查表

| 参数 | 值 | 来源类 | 说明 |
|------|----|--------|------|
| `metaID` | 14610 | `MetaTileEntityID` | 售货机控制器 metaID |
| `MAX_ME_QUEUE_SIZE` | 18 | `MTENekoVendingMachineV2` | ME 传输队列上限 |
| `ME_TRANSFER_DELAY_MS` | 3000L | `MTENekoVendingMachineV2` | ME 传输延迟（毫秒） |
| `FALL_ANIMATION_DURATION_MS` | 1000L | `NekoMeTransferParticleWidget` | 物品下落动画时长 |
| `ANIMATION_DURATION_MS` | 2500L | `NekoMeTransferParticleWidget` | ME 粒子动画总时长 |
| `REFRESH_CACHE_INTERVAL` | 20 tick | `MTENekoVendingMachineV2` | Uplink 缓存刷新周期 |
| `CHECK_INTERVAL` | 200 tick | `NekoNotificationScheduler` | 冷却完毕检查周期（≈10 秒） |

---

## 9. 相关页面

- [交易系统](NekoVM-Trades.md) — 交易条目、猫猫币识别、NBT 标记、执行流程
- [界面与标签页](NekoVM-GUI.md) — GUI 操作、5 标签页、ME 输出模式、BGM、粒子动画
- [BQ 集成与冷却](NekoVM-BQ-and-Cooldown.md) — BQ 任务门控、冷却缩放、团队播报
- [配置文件详解](NekoVM-Config.md) — `nekovm_trades.json` / `nekovm_pages.json` 字段说明
- [指令系统](Commands.md) — `/gtit nekovm` 子命令组

---

*最后更新：v1.6.34 · 数值核查基准：v1.6.35 核查修正*
