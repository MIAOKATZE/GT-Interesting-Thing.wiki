> [返回首页](Home.md)

# 无限存储元件（InfinityCell）

> InfinityCell 是 GTIT 提供的 **AE2 无限容量存储元件**，分为物品版与流体版两个变种。原型适配自 AE2Things（GTNH 2.8.4），为 2.9.0 AE2 API 重写。

---

## 1. 概览

| 项目 | 内容 |
|------|------|
| **物品版类名** | `ItemInfinityStorageCell` |
| **流体版类名** | `ItemInfinityStorageFluidCell` |
| **原型来源** | AE2Things（GTNH 2.8.4） |
| **重写原因** | 适配 2.9.0 AE2 API |
| **数据外部化** | `StorageManager`（`WorldSavedData`）+ UUID 关联 |
| **NBT 设计** | 元件本身只存 UUID，所有数据存外部 `WorldSavedData`，避免 NBT 膨胀 |

### 1.1 数据外部化机制

- 每个元件实例在首次插入 ME 网络时分配一个 UUID，存于元件 NBT 中。
- 实际存储数据（物品栈/流体栈列表）保存在 `StorageManager`（继承 `WorldSavedData`）中，以 UUID 为键。
- 优势：避免单个元件 NBT 过大导致性能问题或 NBT 溢出。

---

## 2. 物品版（ItemInfinityStorageCell）

### 2.1 参数表

| 参数 | 值 |
|------|-----|
| **总字节** | `Integer.MAX_VALUE` |
| **每类型字节** | `1` |
| **总类型数** | `Integer.MAX_VALUE` |
| **空闲功耗** | `1 AE/t` |
| **升级卡槽** | `2` |
| **存储通道** | `StorageChannel.ITEMS` |
| **黑名单** | 无 |
| **可编辑** | 是 |

> ⚠️ **数值勘误**：空闲功耗为 **1 AE/t**，非旧文档误传的 2000 AE/t。请以本文档为准。

### 2.2 行为细节

- 升级卡槽支持 AE2 标准升级卡（如模糊卡、分类卡等）。
- "可编辑"指元件在 ME 终端中支持分区编辑（与普通存储元件一致）。
- 由于总字节 / 总类型数均为 `Integer.MAX_VALUE`，实际容量仅受 AE2 网络与 JVM 内存限制。

---

## 3. 流体版（ItemInfinityStorageFluidCell）

### 3.1 参数表

| 参数 | 值 |
|------|-----|
| **总字节** | `Integer.MAX_VALUE` |
| **每类型字节** | `1` |
| **总类型数** | `Integer.MAX_VALUE` |
| **空闲功耗** | `1 AE/t` |
| **升级卡槽** | `0` |
| **存储通道** | `StorageChannel.FLUIDS` |
| **黑名单** | `null` 流体 |
| **可编辑** | 是 |

> ⚠️ **数值勘误**：空闲功耗为 **1 AE/t**，非旧文档误传的 2000 AE/t。请以本文档为准。

### 3.2 行为细节

- 黑名单为"null 流体"：拒绝存储空流体（防 AE2 bug）。
- 升级卡槽为 0：流体版不支持升级卡。
- 流体版**未实现 `IStorageCell` 接口**（详见第 6 节"已知限制"）。

---

## 4. AE2 集成

### 4.1 ICellHandler 注册

| 项目 | 内容 |
|------|------|
| **Handler 类** | `InfinityCellHandler` |
| **注册阶段** | postInit |
| **注册目标** | AE2 `Api.instance.registries().cell()` |
| **接口** | `ICellHandler` |

- `InfinityCellHandler` 实现 AE2 的 `ICellHandler` 接口，负责：
  - 判断某个物品栈是否为 InfinityCell（`isCellHandled`）。
  - 在 ME 网络中创建对应的 `ICellGuiHandler` / `MECellInventory` 等钩子。

### 4.2 IInfinityCellItem 接口

| 项目 | 内容 |
|------|------|
| **接口名** | `IInfinityCellItem` |
| **用途** | 标记物品为 InfinityCell，提供统一访问入口 |
| **实现类** | `ItemInfinityStorageCell` / `ItemInfinityStorageFluidCell` |

- 自定义接口用于 GTIT 内部统一识别 InfinityCell 物品，避免反射判定。

---

## 5. 已知限制

### 5.1 反射依赖

InfinityCell 通过反射访问以下 AE2 内部字段：

| 类 | 字段 | 用途 |
|----|------|------|
| `MEInventoryHandler` | `myPartitionList` | 分区列表访问 |
| `MEPassThrough` | `internal` | 内部存储访问 |

> ⚠️ 反射依赖 AE2 内部字段名，AE2 版本升级时需重新核查字段存在性。

### 5.2 流体版 IStorageCell 未实现

- 由于 2.9.0 AE2 API 的 `IStorageCell` 签名限制（需要泛型参数与特定方法），流体版**未直接实现 `IStorageCell`**。
- 流体版通过 `ICellHandler`（`InfinityCellHandler`）注册，绕过 `IStorageCell` 的硬约束。
- 影响：流体版不能使用 AE2 标准的"分区编辑"流程（但本模组设计中流体版的"可编辑"通过自定义逻辑实现）。

### 5.3 Cell Link 功能已移除

- 旧版 AE2Things 提供的 Cell Link（远程链接存储元件）功能**已在本模组中移除**。
- 不再支持将 InfinityCell 链接到其他存储元件。

### 5.4 合成配方

- 当前版本**未添加合成配方**。
- 获取方式仅限于创造模式 / OP 给予 / 战利品（如配置启用）。

---

## 6. 相关页面

- [猫猫售货机总览](Neko-Vending-Machine.md) — 可能的获取途径（如配置启用）
- [配置文件详解](NekoVM-Config.md) — InfinityCell 不依赖配置文件
- [Architecture-Overview](Architecture-Overview.md) — 反射依赖与外部化存储的开发细节
- [Home](Home.md)

---

*最后更新：v1.6.34 · 文档核查基准：v1.6.35 · ⚠️ 已修正旧文档空闲功耗勘误（2000 → 1 AE/t）*
