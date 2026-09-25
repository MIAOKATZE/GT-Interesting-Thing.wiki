> [返回首页](Home.md)

# 无限存储元件（InfinityCell）

> GTIT 的 AE2 无限容量存储元件体系。当前**主推自有多通道元件「猫猫无限存储单元」**；从 AE2Things 移植来的物品版与流体版已降级为 `[OLD]`，仍可正常使用但不再作为推荐路径。

---

## 1. 三枚元件一览

| 项目 | 猫猫无限存储单元（自有） | 物品版 `[OLD]` | 流体版 `[OLD]` |
|------|--------------------------|----------------|----------------|
| **注册名** | `gtit:gtit.neko_infinity_unit` | `gtit:gtit.infinity_cell` | `gtit:gtit.infinity_fluid_cell` |
| **类名** | `ItemNekoInfinityStorageUnit`（继承物品版） | `ItemInfinityStorageCell` | `ItemInfinityStorageFluidCell` |
| **通道** | 物品 + 流体 + 运行时已注册的第三方通道（源质等） | 仅物品 | 仅流体 |
| **空闲功耗** | `1 AE/t`（多通道仍只按原生首通道计一次） | `1 AE/t` | `1 AE/t` |
| **总字节 / 每类型字节 / 总类型数** | `Integer.MAX_VALUE` / `1` / `Integer.MAX_VALUE` | 同左 | 同左 |
| **升级卡槽** | `2`（物品通道沿用父类，分区/模糊/分类卡有效） | `2` | `0` |
| **图标** | 8 帧动画材质（16×128 + `frametime:4`，整环 1.6 s） | 静态 16×16 | 静态 16×16 |
| **来源** | GTIT 自有 | 移植自 AE2Things（GTNH 2.8.4），为 2.9.0 AE2 API 重写 | 同左 |

> ⚠️ **数值勘误**：空闲功耗为 **1 AE/t**，非旧文档误传的 2000 AE/t。

---

## 2. 多通道是怎么做到的（关键机制）

AE2 原生对**同一个元件槽只登记第一个非 null 通道**：`appeng/tile/storage/TileDrive.java:320-334` 遍历 `AEStackTypeRegistry.getAllTypes()`，取到第一个非 null handler 就 `break`；`TileChest`、`TileIOPort` 同型。因此"一枚元件同时供多通道"**无法只靠公开 API 实现**，需要三枚条件施加的 mixin：

| Mixin | 目标 | 作用 |
|-------|------|------|
| `ae2.MixinTileDrive` | `TileDrive.updateState()` | TAIL 幂等补登记被 `break` 跳过的其余通道（不覆盖 `invBySlot`、不重复计空闲功耗） |
| `ae2.MixinTileChest` | `TileChest.getHandler(IAEStackType)` | 让被问的每个通道各得一份**独立** handler（`wrap()` 无去重，共用会重复计费与双份通知） |
| `ae2.MixinTileIOPort` | `TileIOPort.getInv()` + `shouldMove()` | 搬运侧按通道**轮转**（序号按元件独立），并在"抽干元件"模式下要求**全部通道皆空**才弹件 |

- 条件施加：`asm/GtitLateMixinLoader`（`@LateMixin` + `ILateMixinLoader`），仅当 `loadedMods` 含 **FML modId `appliedenergistics2`**（不是包名 `appeng`）时返回上述列表；配置为独立的 `mixins.gtit.ae2.json`，不会被 jar manifest 的 `MixinConfigs` 自动施加。
- 取证：启动日志应有 `[gtit] LateMixin 引导命中：ae2Present=true，施加 [ae2.MixinTileDrive, ae2.MixinTileChest, ae2.MixinTileIOPort]`。
- 元件侧：`InfinityCellHandler` 同时覆写 `ICellHandler` 的 `StorageChannel` 版与 `IAEStackType` 版 `getCellInventory`（接口默认实现对非 ITEM/FLUID 直接返回 `null`），并按 `IInfinityCellItem#getSupportedStackTypes()` 判定；**每次调用返回互相独立的实例**。

---

## 3. 数据外部化与 NBT 形状

元件本身只存一个 UUID，内容存在全局 `WorldSavedData`（`StorageManager`，存档名 `GTIT_InfinityCellStorage`）里，避免 NBT 膨胀。

- **分桶键**：`uuid#typeId`（`typeId` 为 `IAEStackType#getId()`，如 `item` / `fluid` / 第三方通道的 id）⇒ 同一枚元件的不同通道互不覆盖。
- **身份分配纪律**：UUID 只在**首次服务端取用**时分配一次并写回元件 NBT（`StorageManager.allocateOrReadUuid`）；客户端一律不写。少了这一步会导致每次构造 handler 换一个新的随机空桶，表现为"某个通道存不进去"。
- **NBT 形状（向后兼容，改不得）**：

| 通道 | 外层键 | 条目内层键 |
|------|--------|------------|
| 物品 | `disklist` | `diskdata` |
| 流体 | `fluid_disklist` | **`fluid_disklist`**（历史形状，内外同名） |
| 第三方 | `disklist_v2` | `diskdata` + 每条带 `typeid` |

- 读档时若某 `typeid` 尚未注册（对应 mod 被移除或类不可加载），该桶进**待保留桶**并原样写回，不会在 mod 缺席期间被抹掉。
- 并发纪律：`disks` 为 `ConcurrentHashMap` 且**仅服务端 put**（v1.7.53 的 CME 修复）；写档走只读快照遍历。

---

## 4. 旧两枚的降级与迁移

- **名称**：lang 加 `[OLD]` 前缀（`item.gtit.infinity_cell.name` / `item.gtit.infinity_fluid_cell.name`）。
- **Tooltip**：共用键 `item.gtit.old_cell.notice.1-4`，说明改用新单元、如何用 ME-IO 端口转空、如何合成迁移、以及**先转空否则存量随合成丢弃**。提示循环在 `ItemInfinityStorageCell#appendDeprecationNotices`，新单元覆写为空实现。
- **定时提醒**：`LegacyCellReminderScheduler` 每 10 分钟（12000 tick）向**曾打开过该容器 GUI 的归属玩家**播报旧元件所在坐标；归属未知不播（不泄露他人仓库位置）；元件被搬走即重置归属；播报前二次校验容器与 UUID，并用 `chunkProvider().chunkExists` 守卫避免为验证强制载块；停服复位。
- **合成迁移**：`GTITRecipes.addNekoInfinityStorageUnitRecipe` —— 工作台**无序**合成，`1 旧物品元件 + 1 旧流体元件 → 1 猫猫无限存储单元`；vanilla/Forge 的 shapeless 匹配本就**不比较 NBT**（`getWildcard` 通配耐久），所以装满东西的旧元件也能合成。
- **默认贸易**：原 `MIAO39`（物品版）+ `MIAO40`（流体版）两条已合并为 `MIAO89` 一条 —— `512 闪烁猫猫币 + 4×AE2 16384k 物品单元 + 4×ae2fc 16384k 流体单元 → 1 枚新单元`。默认贸易组更新是**全量覆盖**：`overwriteBase()` 会注销整组并按 `MIAO\d+` 落盘删除旧条目后重注入，因此玩家侧确实会少掉那两条。
- **BQ 任务**：旧两题（`seq 17` / `seq 18`）已删除，替换为一题 `seq 36`「猫猫无限存储单元」。

---

## 5. AE2 集成点

| 项目 | 内容 |
|------|------|
| **Handler 类** | `InfinityCellHandler`（实现 `ICellHandler`） |
| **注册阶段** | postInit（`CommonProxy`，`try/catch(Throwable)` 兜底） |
| **注册目标** | `AEApi.instance().registries().cell().addCellHandler(...)` |
| **识别方式** | `isCell(ItemStack)` 判 `instanceof IInfinityCellItem`（新单元实现同接口即被识别，无需再注册 handler） |
| **通道 API** | 同时覆写 `StorageChannel`（已废弃）与 `IAEStackType` 两版 `getCellInventory` |

---

## 6. 已知限制与未闭环项

1. **源质通道本机不可端到端验证**：AE2 本体只注册 `item` 与 `fluid` 两个 `IAEStackType`，`ICellCacheRegistry.TYPE.ESSENTIA` 是给第三方的占位；源质是否真的出现取决于该 mod 是否在 preInit 调 `AEStackTypeRegistry.register`。数据层与分派层已通用。
2. **显示层封顶三档**：`ICellCacheRegistry.TYPE` 只有 ITEM/FLUID/ESSENTIA，且驱动器每槽只分配 2 bit ⇒ 第 4 类以上通道数据可用但灯/状态无法表达。
3. **驱动器 LED / 分区卡 / 来源高亮仍只覆盖原生主通道**（`invBySlot` 单值语义）。
4. **IO 端口轮转的边界**：只在"抽干元件"模式下加了全通道一致门槛；灌装方向与 `FULLNESS_MODE.FULL` 保持原生语义。多槽位时各元件每 tick 各前进一格。
5. **孤儿桶无 GC**：合成丢弃旧件内容后，其 `uuid#typeId` 桶仍永久留在 `GTIT_InfinityCellStorage` 中（不丢数据，只占体积）。
6. **反射依赖**：`MEInventoryHandler.myPartitionList` / `MEPassThrough.internal` 为反射访问，AE2 升级需重核。
7. **mixin 是 `required:true`**：AE2 侧目标方法或私有字段名漂移会导致**启动硬崩**而非静默降级；跨 AE2 版本发布前需实机确认。

---

## 7. 相关页面

- [猫猫售货机总览](Neko-Vending-Machine.md) / [NekoVM 交易与冷却](NekoVM-BQ-and-Cooldown.md)
- [配置文件详解](NekoVM-Config.md) — 标签页 3 的默认贸易条目
- [Architecture-Overview](Architecture-Overview.md) — 类清单与外部化存储细节
- [FAQ](FAQ.md) — 「InfinityCell 无法使用」「功耗多少」「旧元件怎么迁移」
- [Home](Home.md)

---

*最后更新：v1.8.26 · 文档核查基准：v1.8.26（多通道机制、(UUID,通道) 分桶、旧件降级与迁移、合成与贸易合并全部按当前源码重核；空闲功耗 1 AE/t 勘误沿用 v1.6.35）*
