> [返回首页](Home.md)

# 架构预览（Architecture Overview）

> ⚠️ **本页为开发向概览，普通用户可跳过**。本页供 agent / 开发者快速预览 GTIT 的代码结构、关键类、Mixin、数据流与扩展点，便于在维护、扩展、调试时定位代码位置。所有信息以 v1.6.34 代码核查为准（v1.6.35 核查修正）。

---

## 1. 包结构

GTIT 主源码根包为 `com.miaokatze.gtit`，Mixin 在 `com.miaokatze.gtit.mixin`。整体按"功能模块"分包，部分模块有 V1/V2 历史遗留命名。

```
com.miaokatze.gtit
├── common/
│   ├── api/enums/             # GTITItemList, MetaTileEntityID
│   ├── items/
│   │   ├── infinitycell/      # InfinityCell 全套（18 个类）
│   │   ├── rings/             # BaseRing + 8 个子类
│   │   ├── FloatCore.java
│   │   ├── ElectricFloatCore.java
│   │   ├── TelekinesisOreScannerCore.java
│   │   ├── NekoCoin.java
│   │   └── StarterGift.java
│   ├── machine/
│   │   ├── base/              # 机器基类
│   │   ├── neko/              # V1 历史命名（已删除内容，仅留枚举兼容）
│   │   └── v2/                # V2 猫猫售货机主类 + GUI + Widget
│   └── ...
├── trade/
│   ├── v2/                    # V2 交易核心（Database/Group/Trade/Executor/...）
│   ├── NekoWallet.java
│   ├── NekoWalletManager.java
│   ├── NekoTeamData.java
│   ├── NekoPageRegistry.java
│   ├── NekoPageConfig.java
│   ├── NekoPageEntry.java
│   ├── NekoTradeEntry.java
│   ├── NekoTradeConfig.java
│   ├── NekoCurrencyRegistrar.java
│   └── NbtBase64Util.java     # 历史位置（util 下也有一份，本文件为 trade 顶层副本）
├── config/                    # GiftConfig, MuteConfig
├── command/                   # GTITGiftCommand（/gtit 总指令）
├── event/                     # PlayerLoginHandler（登录发放新手礼包 + 戒指刷新）
├── loader/                    # MachineLoader, ItemLoader
├── register/                  # RegistrationManager, MachineRegistrar,
│                              # MultiblockMachineRegistrar, ItemRegistrar,
│                              # CreativeTabManager, TextureManager,
│                              # IItemContainer
├── util/                      # NbtBase64Util（统一 NBT/Base64 工具）
├── client/gui/                # NekoVMGuiV2, NekoTradeDisplayWidgetV2,
│                              # NekoCoinDisplayV2, NekoConfirmationDialog,
│                              # NekoMeTransferParticleWidget, NekoWidgetThemes,
│                              # NekoMusicEventHandler
└── main/                      # CommonProxy, GTInterestingThing（@Mod 入口）

# Mixin 源码（独立目录）
src/mixin/java/com/miaokatze/gtit/mixin/
├── MixinBaseMetaTileEntityMuffle.java
├── MixinMTEBrickedBlastFurnace.java
├── MixinMTEBlackHoleCompressor.java
├── MixinMTEBoilerVentSteam.java
├── MixinMTEBoilerSoundLoops.java
├── MixinMTEFluidPipeSound.java
├── MixinPlayerControllerMP.java
├── MixinItemInWorldManager.java
├── MixinAEBaseGuiDrawHoveringTextFix.java
└── NekoSoundManagerMixin.java
```

> **注**：`trade.NbtBase64Util` 与 `util.NbtBase64Util` 在历史代码中均存在，统一推荐使用 `util.NbtBase64Util`（参见 `plan/method/方法类群.md`）。

---

## 2. 关键类索引（按模块）

### 2.1 猫猫售货机 V2

| 类 | 路径 | 关键信息 |
|----|------|---------|
| `MTENekoVendingMachineV2` | `common/machine/v2/` | metaID=14610；父类 `MTEEnhancedMultiBlockBase`；`NEKO_STRUCTURE_DEFINITION` **懒加载**（v1.6.33+，避免 `<clinit>` 访问跨 mod 产物） |
| `NekoVMGuiV2` | `common/machine/v2/` | 继承 `MTEMultiBlockBaseGui`；不调用 `super.build()`；自定义三列布局 178×320；25+ 同步值 |
| `NekoTradeDisplayWidgetV2` | `common/machine/v2/` | 继承 `ItemDisplayWidget` + `Interactable`；双图标 + 绿色边框 + LOCKED 文字 |
| `NekoTradeRegistryV2` | `trade/v2/` | V2 交易注册表；`reload()` 流程：`NekoPageRegistry.reload()` → `NekoBqBridge.clearAllTriggers()` → `NekoTradeDatabase.INSTANCE.clear()` → `loadAndRegisterTrades()` |
| `NekoTradeDatabase` | `trade/v2/` | 单例数据库（`INSTANCE`）；管理 `NekoTradeGroup` 列表 |
| `NekoTradeGroup` | `trade/v2/` | 含 `tabId` / `orderId` / `cooldown` / `maxTrades` / `requirementSet` |
| `NekoTrade` | `trade/v2/` | 含 `currencyId` / `currencyCost` / `fromItems` / `toItems` / `displayItem` |
| `NekoTradeExecutor` | `trade/v2/` | 单例（`INSTANCE`）；`checkTrade` / `executeTrade` / `tryDeduct`；接口 `InputSlotAccessor` / `OutputSlotAccessor` |
| `NekoTradeResult` | `trade/v2/` | 交易结果枚举（`SUCCESS` / `NOT_FORMED` / `OUTPUT_FULL` / `...`） |
| `NekoTradeHistory` | `trade/v2/` | 玩家×交易组的交易历史；NBT 持久化；含 `notificationQueued` 字段 |
| `NekoHistoryManager` | `trade/v2/` | 单例；`init(world)` / `resetAllHistory(playerId)` |
| `NekoFavouritesTracker` | `trade/v2/` | 收藏追踪；`init(world)` |
| `NekoNotificationScheduler` | `trade/v2/` | 冷却完毕团队播报；`CHECK_INTERVAL=200 tick`；`@SubscribeEvent onServerTick`；通过 `TeamManager.forEachOnlineTeamMember` 广播 |
| `NekoBqBridge` | `trade/v2/` | BQ 任务桥接（替代 V1 `BqAdapter`）；`register()` 静态方法注册到 EVENT_BUS；`@Optional.Method(modid="betterquesting")` |
| `NekoTradeCategory` | `trade/v2/` | 动态分类（非 enum）；`ofTabId(int)` / `ofString(String)`；含 `FAVOURITES`（tabId=-1）/ `UNKNOWN`（tabId=0） |
| `NekoBigItemStack` | `trade/v2/` | 大物品栈（可超 64）；`stackSize` / `baseStack` / `oreDict` |
| `NekoTradeCondition` | `trade/v2/` | 交易条件接口 |
| `NekoBqCondition` | `trade/v2/` | BQ 任务条件实现 |
| `NekoConditionFactory` | `trade/v2/` | 条件工厂；从 JSON 反序列化条件 |

### 2.2 钱包系统（V1/V2 共享层）

| 类 | 路径 | 关键信息 |
|----|------|---------|
| `NekoWallet` | `trade/` | `ConcurrentHashMap<String, Integer> balances`；`tryDeduct`（v1.5.10+ 原子检查并扣减）；所有方法 `synchronized` |
| `NekoWalletManager` | `trade/` | 单例（`INSTANCE`）；优先团队钱包（`getTeamWallet`），失败回退 `personalWallets`；存储 `<world>/gtit_neko_wallets/<uuid>.dat` |
| `NekoTeamData` | `trade/` | 团队数据扩展；注册到 `TeamDataRegistry`（`NekoTeamData.ID`）；团队钱包由 GTNHLib Teams 统一持久化 |
| `NekoCurrencyRegistrar` | `trade/` | 货币注册；`NEKO_ID="neko"` / `SHIMMERING_NEKO_ID="shimmeringNeko"`；`init()` 在 postInit |

### 2.3 标签页系统（V1/V2 共享层）

| 类 | 路径 | 关键信息 |
|----|------|---------|
| `NekoPageEntry` | `trade/` | 标签页条目；`id` / `name` / `iconItem` / `iconMeta` / `iconNbt` / `isDefault`；private 字段 + getter/setter |
| `NekoPageConfig` | `trade/` | JSON 读写；`config/gtit/nekovm_pages.json`；默认 5 个标签页 |
| `NekoPageRegistry` | `trade/` | 运行时管理；`LinkedHashMap<Integer, NekoPageEntry> PAGES`；`CATEGORY_POOL`（9 个 TradeCategory） |

### 2.4 戒指系统

| 类 | 路径 | 关键信息 |
|----|------|---------|
| `BaseRing` | `common/items/rings/` | 抽象基类；`extends Item implements IBauble`；`getBaubleType()=RING`；`countEquippedRings` / `hasRingEquipped` 静态方法 |
| `RingDistantGrasp` | `common/items/rings/` | 遥握戒指；交互距离 +2/枚；Mixin 客户端+服务端 |
| `RingSkywalk` | `common/items/rings/` | 凌步戒指；`stepHeight=1.1f` |
| `RingWindrider` | `common/items/rings/` | 御风戒指；`allowFlying=true`；`hasEffect=true` |
| `RingGluttony` | `common/items/rings/` | 饕餮戒指；每 20 tick 恢复 1 点饥饿 |
| `RingIronheart` | `common/items/rings/` | 磐躯戒指；`AttributeModifier` +20 生命/枚；单一 UUID + 数量倍率 |
| `RingDragonBreath` | `common/items/rings/` | 龙息戒指；每 5s 赋予 30s 抗火+夜视+生命恢复I+抗性I；`hasEffect=true` |
| `RingMountainbreaker` | `common/items/rings/` | 裂山戒指；每 5s 赋予 30s 力量II+急迫II；`hasEffect=true` |
| `RingTempest` | `common/items/rings/` | 疾风戒指；每 5s 赋予 30s 速度II+跳跃提升II；`hasEffect=true` |

### 2.5 浮空核心系列

| 类 | 路径 | 关键信息 |
|----|------|---------|
| `FloatCore` | `common/items/` | `BaubleType.UNIVERSAL`；创造飞行；饥饿 ≥6 启用；每 tick `addExhaustion(0.02f)` |
| `ElectricFloatCore` | `common/items/` | IC2 电力物品；最大 32,000,000 EU；LV (Tier 1)；128 EU/t；优先电力，不足用饥饿（`0.01f`） |
| `TelekinesisOreScannerCore` | `common/items/` | 手持道具；19×19 区块探矿；消耗 6 饥饿；双模式（`MODE_ORES=0` / `MODE_FLUIDS=1`）；Shift+右键切换；上传旅行地图 |

### 2.6 InfinityCell

| 类 | 路径 | 关键信息 |
|----|------|---------|
| `InfinityCellHandler` | `common/items/infinitycell/` | AE2 `ICellHandler` 注册；postInit；**同时覆写** `StorageChannel` 版与 `IAEStackType` 版 `getCellInventory`，每通道返回独立实例 |
| `StorageManager` | `common/items/infinitycell/` | `WorldSavedData` 子类；`Map<String, DataStorage>`，键为 **`uuid#typeId`** 复合；另设"通道未注册"待保留桶；`serverStarted` 初始化 |
| `DataStorage` | `common/items/infinitycell/` | 单个 (UUID, 通道) 桶；物品/流体走强类型列表并沿用旧 NBT 键，第三方通道走 `IAEStackType` 中立列表 |
| `InfinityStackTypes` | `common/items/infinitycell/` | `StorageChannel` ↔ `IAEStackType` 换算口 + 已注册通道枚举 |
| `InfinityTypedCellInventory` / `InfinityTypedCellHandler` | `common/items/infinitycell/` | **通道中立**的库存与 handler（新单元的流体/第三方通道用） |
| `ItemNekoInfinityStorageUnit` | `common/items/infinitycell/` | 自有多通道「猫猫无限存储单元」，继承物品版以保留分区/升级卡行为 |
| `LegacyCellReminderScheduler` | `common/items/infinitycell/` | 旧两枚元件每 10 分钟按归属玩家播报所在容器坐标 |
| `ItemInfinityStorageCell` | `common/items/infinitycell/` | 物品版；总字节 `Integer.MAX_VALUE`；每类型 1 字节；空闲 1 AE/t；2 升级卡槽 |
| `ItemInfinityStorageFluidCell` | `common/items/infinitycell/` | 流体版；同上但 0 升级卡槽；黑名单 null 流体 |
| `IInfinityCellItem` | `common/items/infinitycell/` | 物品接口；`getInventoryHandler()` / `getChannel()` + default `getSupportedStackTypes()` / 带 `IAEStackType` 的 `getInventoryHandler` |
| `ITCellInventory` / `ITFluidCellInventory` | `common/items/infinitycell/` | 库存接口（自定义，替代 AE2FC） |
| `InfinityItemStorageCellInventory` / `InfinityFluidStorageCellInventory` | `common/items/infinitycell/` | 库存实现 |
| `InfinityCellInventoryHandler` / `InfinityFluidCellInventoryHandler` | `common/items/infinitycell/` | ME 网络处理器；反射访问 `myPartitionList` / `internal` |
| `InfinityCellConstants` | `common/items/infinitycell/` | NBT 键名常量 |

### 2.7 静音系统

| 类 | 路径 | 关键信息 |
|----|------|---------|
| `MuteConfig` | `config/` | `mute_machine_working_sounds`（默认 false）/ `extra_mute`（默认 false）；`config/gtit/gtit_mute.json` |

### 2.8 指令系统

| 类 | 路径 | 关键信息 |
|----|------|---------|
| `GTITGiftCommand` | `command/` | 权限等级 2（OP）；`serverStarting` 注册；`/gtit gift` + `/gtit nekovm` 两个子命令组；含 `parseNbtFlagAtEnd`、`mergeItems`、`handleClaimReset*` 等辅助方法 |

### 2.9 公共工具

| 类 | 路径 | 关键信息 |
|----|------|---------|
| `NbtBase64Util` | `util/` | `nbtToBase64(NBTTagCompound)` / `nbtFromBase64(String)`；`CompressedStreamTools` + `java.util.Base64`；调用方：`GiftConfig`、`NekoTradeEntry` |

### 2.10 客户端 GUI 辅助

| 类 | 路径 | 关键信息 |
|----|------|---------|
| `NekoCoinDisplayV2` | `client/gui/` | 余额显示 + ME 余额 tooltip |
| `NekoConfirmationDialog` | `client/gui/` | 确认对话框（复刻 GTNHLib 0.11.24，因 0.10.3 无该类） |
| `NekoMeTransferParticleWidget` | `client/gui/` | ME 传输粒子动画；5 预设（直线/之字/散开/V形/扇形）；`GuiDraw.drawRect` + `GlStateManager` |
| `NekoWidgetThemes` | `client/gui/` | 3 个主题 ID（`neko_` 前缀）；preInit 强制 `<clinit>` |
| `NekoMusicEventHandler` | `client/gui/` | BGM 播放/淡出；`forceStopDeadline` 强制截止 |

---

## 3. Mixin 清单

GTIT 共注册 **10 个 Mixin**，分布在 `mixins.gtit.json` 的 `mixins`（通用端）与 `client`（客户端）两个数组。

| Mixin 类 | 目标类 | 所属模块 | 注入点 | 注册端 |
|----------|--------|---------|--------|--------|
| `MixinBaseMetaTileEntityMuffle` | `BaseMetaTileEntity` | 静音 | `setInitialValuesAsNBT` TAIL | `mixins`（通用） |
| `MixinMTEBrickedBlastFurnace` | `MTEBrickedBlastFurnace` | 静音 | `updateSound` HEAD | `client` |
| `MixinMTEBlackHoleCompressor` | `MTEBlackHoleCompressor` | 静音 | `playBlackHoleSounds` HEAD | `client` |
| `MixinMTEBoilerVentSteam` | `MTEBoiler` | 静音 | `doSound` HEAD, `aIndex==1` | `client` |
| `MixinMTEBoilerSoundLoops` | `MTEBoiler` | 静音 | `updateSoundLoops` HEAD | `client` |
| `MixinMTEFluidPipeSound` | `MTEFluidPipe` | 静音 | `doSound` HEAD, `aIndex==9` | `client` |
| `MixinPlayerControllerMP` | `PlayerControllerMP` | 遥握戒指 | `getBlockReachDistance` | `client` |
| `MixinItemInWorldManager` | `ItemInWorldManager` | 遥握戒指 | `getBlockReachDistance` | `mixins`（通用） |
| `MixinAEBaseGuiDrawHoveringTextFix` | `GuiScreen` | AE2 崩溃修复 | `drawHoveringText` / `func_146283_a` | `client` |
| `NekoSoundManagerMixin` | `SoundManager` | 猫猫 BGM 音源捕获 | — | `client` |

### 静音 Mixin 行为细节

- **`MixinBaseMetaTileEntityMuffle`**：`aID > 0`（新放置）强制 `mMuffler=true`；`aID == 0` 且无 `mMuffler` 键（旧存档）设为 `true`；不拦截 `isMuffled()`，保留 GUI 按钮控制
- **锅炉/管道 Mixin**（`extra_mute`）：强制拦截，**不受 GUI 静音按钮控制**
- **覆盖范围**：`mute_machine_working_sounds` 影响 `CommonMetaTileEntity.sendSound/sendLoopStart/sendLoopEnd`、`MTEBasicMachine.updateSounds`、`MTEMultiBlockBase.doActivitySound`

### AE2 崩溃修复 Mixin 细节

- **目标**：`GuiScreen`（**非** `AEBaseGui`，v1.5.2 Mixin AEBaseGui 因 JVM 类链接阶段判定失败）
- **3 参数版本** `func_146283_a`：`@Inject(HEAD, cancellable=true)`
- **4 参数版本** `drawHoveringText`：`@Inject(HEAD, cancellable=true, remap=false)`（Angelica Mixin 添加的方法无 SRG 映射）
- **修复原理**：直接调用 `renderTooltipDirect()`（内联自 MC 1.7.10 原版），避免虚分派到 abstract 方法
- **@Shadow 字段**：`fontRendererObj` / `itemRender` / `width` / `height`（来自 GuiScreen）
- **不能 @Shadow 的 Gui 成员**：`zLevel`（局部变量 300.0F）+ `drawGradientRect`（内联 `drawGradientRectInline`）
- **移除条件**：AE2 GTNH 更新后 `AEBaseGui` 不再 `super.drawHoveringText`，或 Angelica 不再将该方法改为 abstract

---

## 4. 数据流

### 4.1 猫猫币流转

```
BQ 任务完成
  ↓
NekoBqBridge 事件（@SubscribeEvent, @Optional.Method(modid="betterquesting")）
  ↓
钱包入账（NekoWalletManager, 优先团队钱包 NekoTeamData）
  ↓
玩家在 GUI 发起交易（tradeRequestSync, C2S）
  ↓
NekoTradeExecutor.checkTrade（条件+冷却+钱包余额+输入物品）
  ↓
NekoTradeExecutor.tryDeduct（原子扣减猫猫币）
  ↓
NekoTradeExecutor.executeTrade（更新历史 + setNotificationQueued）
  ↓
产出 → outputBuffer 队列（ConcurrentLinkedQueue, NBT 持久化）
  ↓
onPostTick 逐 tick 投放（受 getDispensingDelay 控制，批次模式分档延迟）
  ↓
写入出货槽 → NekoFallingItemSlotFactory 掉落动画
  ↓
若 meOutputMode=true → meTransferQueue（MAX_ME_QUEUE_SIZE=18, ME_TRANSFER_DELAY_MS=3000L）
  ↓
3 秒后注入 ME 网络（点击穿透取出，注入失败留槽不重试）
```

### 4.2 钱包存储

```
<world>/gtit_neko_wallets/<player_uuid>.dat
  └── NBTTagCompound
       └── "wallet" (NBTTagCompound)
            ├── "neko" (int)
            └── "shimmeringNeko" (int)

团队钱包：通过 NekoTeamData.ID 注册到 TeamDataRegistry
  → TeamManager.getTeamByPlayer(uuid) 获取团队
  → 团队钱包由 GTNHLib Teams 统一持久化（markDirty）
  → saveWallet 检测团队钱包时调用 team.markDirty() 而非写磁盘
```

### 4.3 InfinityCell 存储

```
ItemStack NBT（元数据）              StorageManager（WorldSavedData）
├── diskuuid (UUID)        ───→    ├── Map<UUID, DataStorage>
├── it/ic (物品计数)               │   ├── IItemList<IAEItemStack>
├── ft/fc (流体计数)               │   └── IItemList<IAEFluidStack>
├── is_empty                       └── ...
├── FuzzyMode
├── ConfigInv
└── Upgrades

数据外部化避免 NBT 膨胀；StorageManager 在 serverStarted 初始化
```

### 4.4 关键时序

- **`ME_TRANSFER_DELAY_MS = 3000L`**：下落 1000ms + 粒子 2000ms（v1.6.27 曾计划 3500L，实际代码保持 3000L）
- **`FALL_ANIMATION_DURATION_MS = 1000L`**：前 1000ms 物品下落动画，不渲染粒子
- **`ANIMATION_DURATION_MS = 2500L`**：粒子动画总时长，alpha 平方衰减
- **`CHECK_INTERVAL = 200 tick`**：`NekoNotificationScheduler` 检查冷却完毕的周期
- **`REFRESH_CACHE_INTERVAL = 20 tick`**：uplink 缓存刷新周期
- **批次投放延迟**：1 个 → 0 tick；2 个 → 6-10 tick（0.3-0.5s）；3+ 个 → 2-6 tick（0.1-0.3s）

---

## 5. 接口 / 扩展点

| 接口/扩展点 | 路径 | 用途 |
|------------|------|------|
| `NekoCurrencyRegistrar` | `trade/` | 货币注册（`NEKO_ID` / `SHIMMERING_NEKO_ID`）；扩展新货币类型 |
| `NekoConditionFactory` | `trade/v2/` | 交易条件工厂；从 JSON 反序列化条件 |
| `NekoTradeCondition` | `trade/v2/` | 交易条件接口；自定义交易前置条件 |
| `NekoBqCondition` | `trade/v2/` | BQ 任务条件实现；可参考扩展其他条件类型 |
| `InfinityCellHandler` | `common/items/infinitycell/` | AE2 `ICellHandler` 注册；ME 网络集成入口 |
| `LootRegistrar` | — | 战利品注入（`init()` 在 init 阶段） |
| `TeamDataRegistry` | GTNHLib | 团队数据注册；`NekoTeamData.ID` 注册到 GTNHLib Teams API |
| `NekoTradeExecutor.InputSlotAccessor` / `OutputSlotAccessor` | `trade/v2/` | 槽位访问接口；V2 用 `BusInputSlotAccessor` / `BusOutputSlotAccessor` / `InternalInputSlotAccessor` / `InternalOutputSlotAccessor` 实现 |

---

## 6. 兼容性修复技术细节

### 6.1 AE2 崩溃修复（v1.5.3）

- **崩溃现象**：打开 AE2 终端（如 `GuiCraftingTerm`）时 `java.lang.AbstractMethodError`
- **根因链**：
  1. Angelica 将 `GuiScreen.drawHoveringText(List, int, int, FontRenderer)` 改为 `abstract`
  2. AE2 `AEBaseGui` 继承 `GuiScreen`，4 参数版本 `@Override` 调用 `super.drawHoveringText()`（super 已 abstract）
  3. 3 参数版本调用 `super.func_146283_a()`，虚分派到 4 参数 abstract 方法
  4. CraftingTweaks 调用 `AEBaseGui.drawHoveringText(List, int, int)` 触发崩溃
- **为什么 Mixin AEBaseGui 不够**：v1.5.2 Mixin AEBaseGui，但子类 `GuiMEMonitorable` 在 JVM 类链接阶段就被判定未实现 abstract 方法（Mixin 加载顺序），Mixin 还没应用就报错
- **修复**：直接 Mixin `GuiScreen`，HEAD cancellable 拦截 3 参数 `func_146283_a` 和 4 参数 `drawHoveringText`，内联 `renderTooltipDirect`
- **影响范围**：所有继承 `GuiScreen` 的 GUI tooltip 渲染；逻辑与原版 GuiScreen 一致，不影响其他模组
- **移除条件**：AE2 更新后 `AEBaseGui` 不再 `super.drawHoveringText`，或 Angelica 不再将该方法改为 abstract

### 6.2 MDK 基准修复（方案 B3，v1.6.34）

GTIT 基于基准 MDK 开发，MDK 存在多个配置问题导致"部分用户游玩中部分配方无法加载"。修复分阶段完成：

| 根因 | 描述 | 修复版本 |
|------|------|---------|
| O | `enableModernJavaSyntax = jvmDowngrader` 生成 MR Jar 混淆 RFB 类加载器（**最可能根因**） | 先前版本 |
| P | `mixins.gtit.json` `required: false` 导致 Mixin 静默失败 | 先前版本 |
| A | register 目录死代码架构（`StandardMachineRegistrar` / `BlockRegistrar` 壳子） | v1.6.30 |
| C | 静默类打包进 jar（`TestCoin` / `TestCoinE` / `MTEMultiTestMachine` / `MTETestMachine` / `TestMachineRecipes`） | v1.6.30 |
| E | `mcmod.info` 依赖数组为空与 `@Mod` 注解不一致 | v1.6.30 |
| F | `CommonProxy.preInit` 中 `sAfterGTLoad` null 检查死代码 | v1.6.30 |
| B | `sAfterGTLoad` 时序干预（机器注册推迟到 GT Init 末尾） | **v1.6.34 方案 B3** |

#### 方案 B3 实现细节（v1.6.34）

**三步组合修复**：

1. **`@Mod dependencies` 改 `required-before:gregtech`**（`GTInterestingThing.java` 第 29 行）
   - 原 `required-after:gregtech` → `required-before:gregtech`
   - 保证 GTIT preInit 早于 GT preInit 执行
   - 确保 `sAfterGTPreload` 队列在 GT PreInit 末尾消费时，GTIT 的机器注册 Runnable 已入队

2. **队列改 `sAfterGTPreload`**（`CommonProxy.java` 第 125-152 行）
   - 原 `sAfterGTLoad`（GT Init 末尾消费）→ `sAfterGTPreload`（GT PreInit 末尾消费）
   - 此时 GT5U Init 阶段尚未开始，GTIT MTE 会被 GT5U Init 阶段的 `registerUnificationEntries` / `GTItemIterator` / `FuelLoader` 等统一处理正常覆盖
   - **不再错过 OreDict 统一注册**（v1.6.33 方案 D 的根本缺陷）

3. **保留 v1.6.33 引入的懒加载**（`MTENekoVendingMachineV2.NEKO_STRUCTURE_DEFINITION`）
   - v1.6.31 方案 B3-修正1 失败的根因（`<clinit>` 硬访问 `VendingMachineBlocks.casingBlock`）已由 v1.6.33 懒加载消除
   - `static final` 直接初始化 → 懒加载（仿 GTSR 17/19 类的懒加载模式）
   - `<clinit>` 不再访问跨 mod Init 产物，类加载安全
   - `getStructureDefinition()` 首次调用时（运行时）`casingBlock` 必然就绪

**方案 B3 时序图**：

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

**与 GTSR / GTSWN 对齐**：方案 B3 与 GTSR v1.7.22 / GTSWN v1.5.19 完全一致，三个 mod 使用统一修复策略。

#### 失败方案历史

| 版本 | 方案 | 失败原因 |
|------|------|---------|
| v1.6.31 | B3-修正1（构造函数 + `sAfterGTPreload`） | `MTENekoVendingMachineV2.<clinit>` 第 88 行硬访问 `VendingMachineBlocks.casingBlock`（VM Init 产物），而 `sAfterGTPreload` 在 GT PreInit 末尾执行，此时 VM Init 未开始，casingBlock 必为 null → NPE |
| v1.6.32 | C1（`sAfterGTPostload`） | MTE 构造函数（`CommonMetaTileEntity.java:85-86`）检查 `sPostloadStarted` 必须为 false，而 `sAfterGTPostload` 在 PostInit 阶段执行时 `sPostloadStarted=true` → `IllegalAccessError` |
| v1.6.33 | D（懒加载 + `sAfterGTLoad`） | 解决了 `<clinit>` NPE，但 MTE 注册时机仍在 GT5U Init 末尾，错过 `registerUnificationEntries` 等 → 其他 mod 依赖 OreDict 统一的配方极个别丢失 |

**关键认知**：根因 B 的真正解决方案是**懒加载**（避免 `<clinit>` 访问跨 mod Init 产物），而非单纯更换队列。`sAfterGTPreload` 是最佳选择（构造函数检查通过 + 配方注册时机正确 + GT5U Init 统一处理覆盖）。

---

## 7. 配置文件总览

GTIT 在 `config/gtit/` 目录下维护 4 个 JSON 配置文件：

| 配置文件 | 路径 | 用途 | 读写类 | 修改后生效方式 |
|---------|------|------|--------|-------------|
| `nekovm_trades.json` | `config/gtit/nekovm_trades.json` | 猫猫售货机交易配置（交易条目、需求、产物、冷却、BQ 绑定） | `NekoTradeConfig` | `/gtit nekovm reload` 热重载 |
| `nekovm_pages.json` | `config/gtit/nekovm_pages.json` | 标签页配置（默认 5 页：猫猫币/闪烁猫猫币/GTIT/周期领取/基础） | `NekoPageConfig` | `/gtit nekovm reload` 热重载 |
| `gift_config.json` | `config/gtit/gift_config.json` | 新手礼包配置（必中物品 + 随机物品池 + 抽取数量） | `GiftConfig` | `/gtit gift certain/random/reset` 修改；下次玩家登录发放 |
| `gtit_mute.json` | `config/gtit/gtit_mute.json` | 静音配置（`mute_machine_working_sounds` / `extra_mute`） | `MuteConfig` | 修改后重启服务器；含 `_comment_*` 字段说明 |

### 配置文件字段速查

#### `nekovm_pages.json`（默认 5 个标签页）

| ID | 名称 | 图标物品 | isDefault |
|----|------|----------|-----------|
| 1 | 猫猫币 | `gtit:neko_coin` | true |
| 2 | 闪烁猫猫币 | `gtit:shimmering_neko_coin` | true |
| 3 | GTIT | `gtit:ring_distant_grasp` | true |
| 4 | 周期领取 | `minecraft:clock` | false |
| 5 | 基础 | `minecraft:bed` | false |

> ID 1-3 不可删除；ID 4+ 可通过 `/gtit nekovm page add/delet` 管理

#### `gift_config.json`（默认配置）

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `guaranteed_items` | 面包×16, 火把×64, 床×1, 箱子×8, 猫猫币×1 | 必中物品（v1.6.20 更新） |
| `random_items` | 凌步/磐躯/龙息/裂山/疾风 5 枚戒指 | 随机物品池（v1.6.20 去掉饕餮） |
| `random_count` | 2 | 从随机池抽取数量 |

#### `gtit_mute.json`

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `mute_machine_working_sounds` | `false` | 新机器默认静音（受 GUI 按钮控制） |
| `extra_mute` | `false` | 强制拦截锅炉/管道音效（不受 GUI 控制） |
| `_comment_mute` | — | JSON 注释替代字段 |
| `_comment_extra_mute` | — | JSON 注释替代字段 |

---

## 8. 关联资源指引

### 8.1 项目内开发文档

| 文档 | 路径 | 内容 |
|------|------|------|
| VM 原版架构 | `plan/sum/00_VM_Original_sum.md` | VendingMachine mod 架构，作为 NekoVM 开发参考 |
| NekoVM V2 架构 | `plan/sum/01_NekoVM_V2_Architecture_sum.md` | V2 完整架构、12 项功能等价性、Uplink ME 连接 |
| V2 Bug 修复历史 | `plan/sum/02_NekoVM_V2_Bugfix_History_sum.md` | V2 各版本 bug 修复（v1.6.10~v1.6.29） |
| 数据层 | `plan/sum/03_NekoVM_Data_sum.md` | 钱包/货币/标签页/持久化机制 |
| 指令系统 | `plan/sum/04_NekoVM_Command_sum.md` | `/gtit` 指令完整文档 |
| 初始化流程 | `plan/sum/05_NekoVM_Init_sum.md` | preInit → serverStarted 全流程 |
| NBT 与交易扩展 | `plan/sum/06_NBT_与猫猫交易扩展_sum.md` | NBT 工具统一、产物扩展到 10 个 |
| 戒指系统 | `plan/sum/07_Ring_System_sum.md` | 8 枚戒指、Baubles 扩展、Mixin |
| 新手礼包 | `plan/sum/08_Starter_Gift_sum.md` | 配置管理、登录发放、指令 |
| 浮空核心 | `plan/sum/09_FloatCore_Scanner_sum.md` | 三个核心饰品、双模式探矿 |
| 静音系统 | `plan/sum/10_Mute_Machine_Sounds_sum.md` | Mixin 行为、覆盖范围 |
| InfinityCell | `plan/sum/11_Infinitycell_sum.md` | 2.9.0 适配、外部化存储 |
| AE2 崩溃修复 | `plan/sum/12_ae2_fix_sum.md` | Mixin GuiScreen 修复 |
| MDK 修复 | `plan/sum/13_MDK_Fix_sum.md` | 方案 B3 完整记录 |
| 可复用方法签名 | `plan/method/方法类群.md` | 跨模块复用方法（NbtBase64Util、parseNbtFlagAtEnd、dispenseItemStack、NekoTradeCategory 等） |

### 8.2 版本变更目录

`plan/UpdateCatalog/` 目录下每个版本一个 md 文件，记录该版本的变更内容：

- `1.5.13.md` ~ `1.6.34.md`
- 与 `git log` 一一对应，每个文件包含变更摘要、影响范围、验证状态

### 8.3 调研文档

| 文档 | 路径 | 内容 |
|------|------|------|
| MDK 修复调研 | `plan/MDK_FIX.md` | 基准 MDK 配置问题与修复方案 v3.5（7 个根因 A/B/C/D/E/F/O/P） |
| Workflow 记录 | `plan/workflow/v*.md` | 跨会话状态记录，三段式：操作总结 → 未完成项 → 潜在风险 |

### 8.4 外部参考库

详见 [Home.md#外部参考库](Home.md#外部参考库)。常用：

- **GT5U 源码**：`D:\CodeMIAO\Source_Code_Reference_Collection\GT5-Unofficial-5.09.54.20`（beta-2，以此为准）
- **GTNHLib**：`D:\CodeMIAO\Source_Code_Reference_Collection\GTNHLib-0.11.24`（团队 API）
- **AE2 GTNH**：`D:\CodeMIAO\Source_Code_Reference_Collection\Applied-Energistics-2-Unofficial-rv3-beta-1000-GTNH`
- **VendingMachine**：`D:\CodeMIAO\Source_Code_Reference_Collection\VendingMachine-0.4.95`（轻度依赖来源）

---

## 9. 开发约定速查

- **数值核查基准**：v1.6.34 代码（v1.6.35 核查修正标注）
- **混入端约定**：通用逻辑放 `mixins` 数组，仅客户端放 `client` 数组
- **同步值约定**：C2S（客户端→服务端）+ ChangeListener 刷新 tradeListHandler；S2C（服务端→客户端）字符串编码（BQ 锁定/冷却状态）
- **NBT 持久化约定**：`outputBuffer` / `meTransferQueue` / `NekoTradeHistory` 均通过 NBT 持久化，支持向后兼容（`hasKey` 检查旧字段）
- **团队数据约定**：通过 `TeamManager.getTeamByPlayer` + `NekoTeamData.ID` 获取团队钱包；GTNHLib 不可用时 `try-catch NoClassDefFoundError` 回退个人钱包
- **懒加载约定**：所有 MTE 类的 `IStructureDefinition` 字段应使用懒加载模式（避免 `<clinit>` 访问跨 mod Init 产物）
- **@Mod 加载顺序约定**：使用 `required-before:gregtech` + `sAfterGTPreload` 队列（方案 B3，与 GTSR/GTSWN 对齐）

---

*最后更新：v1.6.34 · 文档核查基准：v1.6.35 核查修正（InfinityCell 一节按 v1.8.26 重新核查）*
