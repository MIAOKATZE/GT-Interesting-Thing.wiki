> [返回首页](Home.md)

# 配置文件详解

> 猫猫售货机的配置文件位于 `config/gtit/` 目录下，使用 JSON 格式。本文档详细介绍交易配置（`nekovm_trades.json`）和标签页配置（`nekovm_pages.json`）的字段结构与示例。

---

## 1. 配置文件总览

| 配置文件 | 路径 | 用途 | 读写类 |
|---------|------|------|--------|
| **`nekovm_trades.json`** | `config/gtit/nekovm_trades.json` | 猫猫售货机交易配置（交易条目、需求、产物、冷却、BQ 绑定） | `NekoTradeConfig` |
| **`nekovm_pages.json`** | `config/gtit/nekovm_pages.json` | 标签页配置（默认 5 页 + 自定义页） | `NekoPageConfig` |

> 📌 GTIT 在 `config/gtit/` 目录下还有 `gift_config.json`（新手礼包）和 `gtit_mute.json`（静音），不属于售货机范畴，详见 [Home.md](Home.md)。

---

## 2. `nekovm_trades.json` 交易配置

### 2.1 文件结构

```json
{
  "version": 1,
  "trades": [
    {
      "id": "UUID 字符串",
      "tabId": 1,
      "orderId": 1,
      "currency": {
        "type": "neko",
        "amount": 10
      },
      "fromItems": [
        {
          "item": "modid:item_name",
          "meta": 0,
          "amount": 1,
          "nbtBase64": null
        }
      ],
      "toItems": [
        {
          "item": "modid:item_name",
          "meta": 0,
          "amount": 1,
          "nbtBase64": null
        }
      ],
      "cooldown": 0,
      "maxTrades": -1,
      "bqQuestId": ""
    }
  ]
}
```

### 2.2 顶层字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `version` | int | 配置版本号（当前为 `1`） |
| `trades` | `List<NekoTradeEntry>` | 交易条目列表 |

### 2.3 交易条目字段

每条交易条目（`NekoTradeEntry`）的字段：

| 字段 | 类型 | 是否必填 | 默认值 | 说明 |
|------|------|---------|--------|------|
| `id` | String | 是 | — | 条目唯一 ID（推荐 UUID） |
| `tabId` | int | 是 | — | 所属标签页 ID（1-5 或自定义） |
| `orderId` | int | 是 | — | 排序 ID（同 `tabId` 内升序） |
| `currency` | `NekoCurrencyCost` | 否 | `null` | 猫猫币花费；`null` = 物品交换 |
| `currency.type` | String | 是（当 currency 非空） | — | `"neko"` 或 `"shimmeringNeko"` |
| `currency.amount` | int | 是（当 currency 非空） | — | 猫猫币花费数量 |
| `fromItems` | `List<ItemEntry>` | 否 | `[]` | 需求物品列表 |
| `toItems` | `List<ItemEntry>` | 否 | `[]` | 产物物品列表（**最多 10 种**） |
| `cooldown` | int | 是 | `0` | 冷却时间（秒）；`0` = 无冷却 |
| `maxTrades` | int | 是 | `-1` | 最大交易次数；`-1` = 无限；`0` = 禁用 |
| `bqQuestId` | String | 是 | `""` | BQ 前置任务 ID；`""` = 无 BQ 锁定 |

### 2.4 ItemEntry 字段

`fromItems` 和 `toItems` 列表中的每个元素：

| 字段 | 类型 | 是否必填 | 默认值 | 说明 |
|------|------|---------|--------|------|
| `item` | String | 是 | — | 物品注册名（`modid:name`） |
| `meta` | int | 是 | — | 物品 metadata |
| `amount` | int | 是 | — | 物品数量 |
| `nbtBase64` | String | 否 | `null` | Base64 编码的 NBT；`null` = 无 NBT |

### 2.5 缺失时生成默认配置

配置文件不存在时，`NekoTradeConfig.init()` 会调用 `NekoTradeConfig.getDefaultTrades()` 生成默认交易配置并写入磁盘：

| 默认交易覆盖的标签页 | 内容 |
|---------------------|------|
| **标签页 1（猫猫币）** | 物品兑换猫猫币（如铁锭→猫猫币） |
| **标签页 2（闪烁猫猫币）** | 物品兑换闪烁猫猫币 |
| **标签页 3（GTIT）** | 闪烁猫猫币兑换 8 枚戒指 + 无限存储元件（v1.8.22 起两枚旧条目已合并为一条「猫猫无限存储单元」，默认组更新为**全量覆盖**，多余旧条目会被删除） |
| **标签页 4（周期领取）** | 每 12 小时领取猫猫币/闪烁猫猫币/战利品袋（含 BQ 锁定） |
| **标签页 5（基础）** | 基础物品兑换 |

> 📌 文件加载失败（解析异常、文件为空）时也回退到 `getDefaultTrades()`，确保售货机始终可用。

---

## 3. `nekovm_trades.json` 完整示例

### 3.1 纯猫猫币交易示例

> 玩家花费 8 个闪烁猫猫币，兑换 1 枚遥握戒指（无需求物品、无冷却、无 BQ 锁定）。

```json
{
  "id": "110fef48-6d6e-43d0-b0da-d4616062c086",
  "tabId": 3,
  "orderId": 1,
  "currency": {
    "type": "shimmeringNeko",
    "amount": 8
  },
  "fromItems": [],
  "toItems": [
    {
      "item": "gtit:ring_distant_grasp",
      "meta": 0,
      "amount": 1,
      "nbtBase64": null
    }
  ],
  "cooldown": 0,
  "maxTrades": -1,
  "bqQuestId": ""
}
```

### 3.2 混合交易示例

> 玩家花费 12 个闪烁猫猫币 + 16 份 delightedmeal，兑换 1 枚饕餮戒指。

```json
{
  "id": "626f57f4-f7a8-4fc0-8342-25a22a416600",
  "tabId": 3,
  "orderId": 3,
  "currency": {
    "type": "shimmeringNeko",
    "amount": 12
  },
  "fromItems": [
    {
      "item": "harvestcraft:delightedmealItem",
      "meta": 0,
      "amount": 16,
      "nbtBase64": null
    }
  ],
  "toItems": [
    {
      "item": "gtit:ring_gluttony",
      "meta": 0,
      "amount": 1,
      "nbtBase64": null
    }
  ],
  "cooldown": 0,
  "maxTrades": -1,
  "bqQuestId": ""
}
```

### 3.3 物品交换 + 冷却 + BQ 锁定示例

> 玩家每 22 小时（79200 秒）可领取 3 个战利品袋（meta=1），需先完成 BQ 任务 `AAAAAAAAAAAAAAAAAAAADw==`。产物带 NBT（战利品袋配置）。`currency` 为 `null`，`fromItems` 为空，纯免费领取。

```json
{
  "id": "55595119-1f35-49b7-84bb-d9f084877fb6",
  "tabId": 4,
  "orderId": 3,
  "currency": null,
  "fromItems": [],
  "toItems": [
    {
      "item": "enhancedlootbags:lootbag",
      "meta": 1,
      "amount": 3,
      "nbtBase64": "CgAACQAEZW5jaAoAAAABAgACaWQAIwIAA2x2bAADAAA="
    }
  ],
  "cooldown": 79200,
  "maxTrades": -1,
  "bqQuestId": "AAAAAAAAAAAAAAAAAAAADw=="
}
```

### 3.4 物品兑换猫猫币示例（反向交易）

> 玩家用物品兑换猫猫币（`toItems` 是猫猫币物品，`currency` 为 `null`）。

```json
{
  "id": "uuid-of-reverse-trade",
  "tabId": 1,
  "orderId": 1,
  "currency": null,
  "fromItems": [
    {
      "item": "minecraft:iron_ingot",
      "meta": 0,
      "amount": 32,
      "nbtBase64": null
    }
  ],
  "toItems": [
    {
      "item": "gtit:neko_coin",
      "meta": 0,
      "amount": 4,
      "nbtBase64": null
    }
  ],
  "cooldown": 0,
  "maxTrades": -1,
  "bqQuestId": ""
}
```

---

## 4. `nekovm_pages.json` 标签页配置

### 4.1 文件结构

```json
{
  "pages": [
    {
      "id": 1,
      "name": "猫猫币",
      "iconItem": "gtit:neko_coin",
      "iconMeta": 0,
      "iconNbt": null,
      "isDefault": true
    }
  ]
}
```

### 4.2 顶层字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `pages` | `List<NekoPageEntry>` | 标签页列表 |

### 4.3 NekoPageEntry 字段

| 字段 | 类型 | 是否必填 | 默认值 | 说明 |
|------|------|---------|--------|------|
| `id` | int | 是 | — | 标签页 ID（1-5 为默认；自定义从 6 起） |
| `name` | String | 是 | — | 标签页名称（支持空格） |
| `iconItem` | String | 是 | — | 图标物品注册名（`modid:name`） |
| `iconMeta` | int | 是 | `0` | 图标物品 metadata |
| `iconNbt` | String | 否 | `null` | 图标物品 NBT（Base64，一般留 null） |
| `isDefault` | boolean | 是 | `false` | 是否为默认标签页（`true` = 不可删除） |

### 4.4 默认 5 个标签页 JSON 示例

```json
{
  "pages": [
    {
      "id": 1,
      "name": "猫猫币",
      "iconItem": "gtit:neko_coin",
      "iconMeta": 0,
      "iconNbt": null,
      "isDefault": true
    },
    {
      "id": 2,
      "name": "闪烁猫猫币",
      "iconItem": "gtit:shimmering_neko_coin",
      "iconMeta": 0,
      "iconNbt": null,
      "isDefault": true
    },
    {
      "id": 3,
      "name": "GTIT",
      "iconItem": "gtit:ring_distant_grasp",
      "iconMeta": 0,
      "iconNbt": null,
      "isDefault": true
    },
    {
      "id": 4,
      "name": "周期领取",
      "iconItem": "minecraft:clock",
      "iconMeta": 0,
      "iconNbt": null,
      "isDefault": false
    },
    {
      "id": 5,
      "name": "基础",
      "iconItem": "minecraft:bed",
      "iconMeta": 0,
      "iconNbt": null,
      "isDefault": false
    }
  ]
}
```

### 4.5 自定义标签页示例

```json
{
  "id": 6,
  "name": "每日任务",
  "iconItem": "minecraft:written_book",
  "iconMeta": 0,
  "iconNbt": null,
  "isDefault": false
}
```

> 📌 **推荐方式**：自定义标签页通过 `/gtit nekovm page add <名字>` 指令添加（手持物品为图标），不建议直接编辑 JSON。指令会自动分配 ID 并保存。

---

## 5. NBT 字段说明

### 5.1 `nbtBase64` 字段

`ItemEntry.nbtBase64` 字段存储 Base64 编码的 `NBTTagCompound` 二进制数据：

| 字段值 | 含义 | 说明 |
|--------|------|------|
| `null` | 无 NBT | 默认值；交易时只匹配物品 ID + metadata |
| Base64 字符串 | 编码后的 NBT | 严格匹配 NBT（如附魔、自定义名、GT 机器配置） |

### 5.2 Base64 编码原理

`NbtBase64Util` 工具类负责 NBT 与 Base64 互转：

| 方法 | 输入 | 输出 | 实现 |
|------|------|------|------|
| `nbtToBase64(NBTTagCompound)` | NBT 对象 | Base64 字符串 | `CompressedStreamTools.write` → 字节流 → `java.util.Base64` 编码 |
| `nbtFromBase64(String)` | Base64 字符串 | NBT 对象 | `java.util.Base64` 解码 → 字节流 → `CompressedStreamTools.read` |

### 5.3 NBT 示例

**带 NBT 的战利品袋**（meta=1，含附魔和等级配置）：
```json
"nbtBase64": "CgAACQAEZW5jaAoAAAABAgACaWQAIwIAA2x2bAADAAA="
```

解码后的 NBT 结构：
```nbt
{
  ench: [{ id: 1, lvl: 2 }],
}
```

### 5.4 如何获取 `nbtBase64`

| 方式 | 说明 |
|------|------|
| **edit 指令** | `/gtit nekovm edit` 编辑交易时，在指令末尾加 `yesNBT` 参数，系统自动记录手持物品的 NBT |
| **手动编码** | 用 `NbtBase64Util.nbtToBase64()` 编码（需开发环境） |
| **默认配置参考** | 查看 `NekoTradeConfig.getDefaultTrades()` 生成的默认配置 |

### 5.5 edit 指令的 NBT 标记

`/gtit nekovm edit` 指令末尾可加 NBT 标记：

| 标记 | 行为 |
|------|------|
| `yesNBT` | 记录物品 NBT（写入 `nbtBase64` 字段） |
| `noNBT` | 不记录 NBT（`nbtBase64 = null`，默认） |
| 不填 | 默认 `noNBT` |

---

## 6. 配置热重载

### 6.1 热重载指令

| 指令 | 作用 | 权限 |
|------|------|------|
| `/gtit nekovm reload` | **热重载**交易配置 + 标签页配置（无需重启服务器） | OP（等级 2） |
| `/gtit nekovm save` | 将当前运行时配置**保存到文件** | OP（等级 2） |

### 6.2 热重载流程

`/gtit nekovm reload` 触发 `NekoTradeRegistryV2.reload()`，按以下顺序执行：

```
1. NekoPageRegistry.reload()
   ├─ NekoPageConfig.load() 读取 nekovm_pages.json
   └─ 更新运行时标签页列表
  ↓
2. NekoBqBridge.clearAllTriggers()
   └─ 清空 questTriggers 缓存（重新注册）
  ↓
3. NekoTradeDatabase.INSTANCE.clear()
   └─ 清空所有交易组
  ↓
4. loadAndRegisterTrades()
   ├─ NekoTradeConfig.load() 读取 nekovm_trades.json
   ├─ 解析每条 NekoTradeEntry
   ├─ 转换为 NekoTradeGroup（同 tabId+orderId 合并）
   ├─ 注册 BQ 触发器（若有 bqQuestId）
   └─ 加入 NekoTradeDatabase
```

> ⚠️ **热重载不影响**：钱包余额、交易历史（冷却）、收藏夹、ME 输出模式状态。这些数据与玩家绑定，不受配置重载影响。

### 6.3 save 指令

`/gtit nekovm save` 将当前运行时的交易配置和标签页配置**保存回 JSON 文件**：

| 保存内容 | 目标文件 |
|---------|---------|
| 当前所有交易条目 | `config/gtit/nekovm_trades.json` |
| 当前所有标签页 | `config/gtit/nekovm_pages.json` |

> 📌 **使用场景**：通过指令（如 `/gtit nekovm edit`、`/gtit nekovm page add`）修改配置后，调用 `save` 持久化到磁盘。

---

## 7. 配置编辑方式对比

| 方式 | 优点 | 缺点 | 推荐场景 |
|------|------|------|---------|
| **直接编辑 JSON** | 批量修改快、可复制粘贴 | 易出错（格式、字段名） | 大批量初始配置 |
| **`/gtit nekovm edit` 指令** | 自动识别猫猫币、自动 NBT、不易出错 | 一次只能编辑一条 | 单条交易调整 |
| **`/gtit nekovm page add` 指令** | 手持物品即图标、自动 ID | 一次只能添加一页 | 添加自定义标签页 |
| **热重载 + save** | 修改后立即生效、可保存 | 需 OP 权限 | 服务器运行时调整 |

---

## 8. 常见配置问题

### 8.1 配置文件不存在

**现象**：首次启动服务器时 `config/gtit/` 目录下没有 `nekovm_trades.json` / `nekovm_pages.json`。

**行为**：GTIT 自动调用 `getDefaultTrades()` / `getDefaultPages()` 生成默认配置文件。

### 8.2 配置文件格式错误

**现象**：JSON 解析失败（如缺少逗号、字段名拼写错误）。

**行为**：`NekoTradeConfig.load()` 捕获异常，回退到 `getDefaultTrades()`，售货机使用默认配置运行。日志会打印错误信息。

**建议**：用 JSON 校验工具（如 JSONLint）检查格式。

### 8.3 交易条目 ID 重复

**现象**：两条交易条目使用相同的 `id`。

**行为**：后加载的条目会覆盖先加载的（Map put 语义）。

**建议**：每条交易使用唯一 UUID（可用在线 UUID 生成器）。

### 8.4 `tabId` 不存在

**现象**：交易条目的 `tabId` 指向不存在的标签页（如 `tabId=99` 但 `nekovm_pages.json` 中没有 ID=99 的页）。

**行为**：该交易不会在任何标签页中显示。

**建议**：确保 `tabId` 与 `nekovm_pages.json` 中的 ID 一致。

---

## 9. 相关页面

- [猫猫售货机总览](Neko-Vending-Machine.md) — 机器结构、货币系统、ME 连接
- [交易系统](NekoVM-Trades.md) — 交易条目字段、edit 指令布局、NBT 记录
- [界面与标签页](NekoVM-GUI.md) — 标签页系统、GUI 功能
- [BQ 集成与冷却](NekoVM-BQ-and-Cooldown.md) — `bqQuestId` 格式、冷却缩放
- [指令系统](Commands.md) — `/gtit nekovm reload` / `save` / `edit` / `page` 等指令

---

*最后更新：v1.6.34 · 数值核查基准：v1.6.35 核查修正（标签页 3 交易描述按 v1.8.26 更新）*
