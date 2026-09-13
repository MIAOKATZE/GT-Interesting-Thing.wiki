> [返回首页](Home.md)

# GTIT 整合资产 API（Integration Assets API）

> 版本：v1.7.44 起（E4b）。贸易整合 API（`gtit:registerTradeGroup`）自 E4a 起已存在，本文档覆盖其全量语义与本次扩展的 jar 资产清单通道、抽奖整合 API。
>
> 相关源码：`com.miaokatze.gtit.trade.api`（`NekoTradeIntegrationAPI` / `NekoTradeGroupDef` / `TradeIntegrationAssetDef` / `JarAssetManifest`）、`com.miaokatze.gtit.lottery.api`（`LotteryIntegrationAPI` / `LotteryPoolGroupDef`）。

## 1. 三种集成方式与适用场景

三个通道完全可互换（最终收敛到同一注册管线，幂等与版本记账语义一致），按内容形态选择：

| 通道 | 入口 | 适用场景 |
| --- | --- | --- |
| Java 直调 | `NekoTradeIntegrationAPI.registerTradeGroup(NekoTradeGroupDef)` / `LotteryIntegrationAPI.registerLotteryPool(LotteryPoolGroupDef)` | 内容由代码动态生成（如按己方配置推导交易）、或不想打资产包的轻量整合 |
| IMC | `FMLInterModComms.sendMessage("gtit", "gtit:registerTradeGroup" / "gtit:registerTradeAsset" / "gtit:registerLotteryPool", nbt)` | 不想编译期依赖 GTIT（只用 JSON 载荷），或跨加载器风格偏好 |
| jar 资产清单（BQ 式） | `NekoTradeIntegrationAPI.registerTradeAssetsFromJar("<modid>")` / `LotteryIntegrationAPI.registerLotteryPoolsFromJar("<modid>")`，建议在 `postInit` 调用 | 内容是静态 JSON、随 jar 分发、由内容作者维护（BetterQuesting 官方资源包同构） |

IMC 载荷：NBT 字符串字段 `groupJson`（旧贸易通道与抽奖通道）或 `tradeAssetJson`（贸易资产通道，可选 `ownerModId` 字段溯源，缺省取 IMC 发送方）。

线程安全：直调与 IMC 在服务器未就绪时只入队，由 `CommonProxy.serverStarted` 统一应用；运行期调用则立即应用（热注册，在线玩家即时收到同步包）。

## 2. 资产路径约定与 index.json 清单 schema

第三方 mod 在自己 jar 内按下列结构组织资产（`<owner-modid>` 为其 mod id）：

```
assets/<owner-modid>/gtit/trade/index.json        ← 贸易清单
assets/<owner-modid>/gtit/trade/groups/*.json     ← 每组一个 NekoTradeGroupDef JSON
assets/<owner-modid>/gtit/lottery/index.json      ← 抽奖清单
assets/<owner-modid>/gtit/lottery/pools/*.json    ← 每组一个 LotteryPoolGroupDef JSON
```

清单 schema（贸易与抽奖同构）：

```json
{
  "formatVersion": 1,
  "groups": [
    { "groupId": "mymod.trade.basic", "version": 1, "path": "groups/basic.json" },
    { "groupId": "mymod.lottery.festival", "version": 3, "path": "pools/festival.json" }
  ]
}
```

- `formatVersion`：当前唯一合法值为 `1`；缺失或不同 → 整清单拒绝（error 日志）。未来破坏性变更时递增并在此处协商。
- `groupId`：组身份，须满足白名单（见 §5）。
- `version`：源版本（缺省 1），驱动记账语义（见 §4）。
- `path`：组定义 JSON 相对资产根的路径（如 `groups/basic.json`），不允许 `..` 穿越、绝对路径、反斜杠与冒号。
- `groups` 为空数组是合法清单（装载为空集）；清单文件缺失 → info 静默跳过（jar 资产是可选项）。
- 单个组文件损坏/缺失 → error 记录并跳过该组，不影响清单内其余组。
- 清单 `groupId`/`version` 与组文件内部值不一致时，以清单为准（清单是身份权威，warn 提示）。

## 3. 为何不枚举 jar 目录

MC 1.7.10 的 `ClassLoader` 无法可靠枚举 jar 内目录（`getResource("assets/xxx/")` 的返回在不同启动器/文件系统/dev-classes 目录下行为不一致）。BetterQuesting 的官方做法是每个资源包附一份显式 `index.json` 清单，装载方按清单逐文件用 classloader 读取。GTIT 的 `BqQuestInjector`（任务注入）与 `BundledTradeGroups`（内置贸易组）已经采用同一模式，本 API 沿用：内容作者发布新组时在清单里加一行即可，代价只是一份手工维护的索引，换来跨环境完全确定的装载行为。

## 4. 版本记账语义图解

每个组在服务器侧有一份记账文件，是"本组注册状态与所有权"的唯一凭据：

- 贸易：`config/gtit/trade/integrated/<groupId>.json` → `{ "groupId", "version", "tradeIds": [...], "pageIds": [...] }`
- 抽奖：`config/gtit/lottery/integrated/<groupId>.json` → `{ "groupId", "version", "poolIds": [...] }`

单次注册（或重启再注册）的判定流程：

```
registerXxx(def)
  │
  ├─ requiresMods 任一缺席 ──────────────→ 整组跳过，不写记账（环境补齐后下次启动自动生效）
  │
  ├─ 组校验失败（pools/trades 为空、全部条目无效）→ 拒绝，不动记账
  │
  ├─ 读记账
  │    ├─ 记账缺失/损坏/groupId 不符 ────→ 视为未注册（玩家删记账文件 = 强制重注册）
  │    │
  │    ├─ 记账.version == def.version ──→ 跳过（★玩家本地编辑权威：tab 文件/lottery.json 的手工修改原样保留）
  │    │
  │    └─ 记账.version != def.version ──→ ①按记账清单移除旧内容（贸易：trades+非默认 pages；
  │                                        抽奖：仅移除仍存在且 id 在记账 poolIds 内的池）
  │                                     ②合并新内容：目标 id 已存在且【不在旧记账内】
  │                                        = 玩家自建冲突 → WARN 拒绝覆盖该条，其余继续
  │                                     ③写新记账 + 保存配置 + 重建内存库 + 同步在线客户端
```

要点：

- **同版本跳过**：玩家在 `trade/trades/tab_<id>.json` 或 `lottery/lottery.json` 里的编辑不会被任何通道的同版本重复注册覆盖。
- **升/降版本替换**：version 变化（无论升降）都按记账精准移除旧内容再注册新内容；移除范围严格限于记账证明过的 id。
- **玩家编辑权威**：即便版本变化，玩家自建的同 id 条目（不在旧记账中）不会被覆盖——冲突条目 WARN 跳过，其余条目正常合并。
- **强制重注册**：删除对应记账文件即可（下次启动或再次注册时视为未注册过）。
- **注销**：`NekoTradeIntegrationAPI.unregisterGroup(groupId)` / `LotteryIntegrationAPI.unregisterLotteryPool(groupId)` 按记账移除并删除记账；无记账静默返回 false。

## 5. groupId 与 pool ID 稳定性边界

- `groupId` 白名单（贸易与抽奖一致）：正则 `[a-z0-9][a-z0-9.-]{0,63}` 且不得包含 `..`——即小写字母/数字开头的 1-64 位串，可用连字符和点。groupId 同时用作记账文件名，白名单同时是文件名安全边界。建议用 `<modid>.<用途>` 形式防碰撞（如 `mymod.trade.basic`）。
- 贸易组内 `NekoTradeEntry.id`、页面 `id`，抽奖组内 `LotteryPool.id`：是记账与替换的凭据。**跨版本保持 id 稳定**才能保证升级时精准替换；重命名 id 的效果等同"新增一条 + 旧条成为残留（下次降级注册时被旧记账移除，或永远残留直至手工清理）"。
- 抽奖池单池条目上限 10（`LotteryPool.MAX_ENTRIES`，轮盘边框约束）：超出时与游戏内配置加载一致——截断保留前 10 条并 WARN。

## 6. BQ 式内容作者工作流

1. **制作资产**：按 §2 结构编写组 JSON（schema 见 §7），放入 `assets/<modid>/gtit/trade|lottery/`，并在 `index.json` 登记一行。
2. **本地验证**：将 jar 放入实例，启动一次，确认日志出现 `jar 贸易/抽奖资产装载完成：n/n 组` 与 `注册完成`；游戏内检查标签页/卡池与编辑不冲突。
3. **内容更新**：修改组 JSON 并把该组 `version` +1（清单与文件内一致），重新分发 jar。玩家侧重启后自动按记账完成"移除旧 → 注册新"，玩家自己改过的其他内容不受影响。
4. **下架内容**：从清单移除该行并升版本重新分发即可停止后续注册；已落盘内容的彻底清理用 `unregisterGroup` / `unregisterLotteryPool`（管理侧）或手删记账文件+配置条目。

## 7. 资产 JSON 完整 schema 示例

### 7.1 贸易组（`groups/basic.json`，即 `NekoTradeGroupDef` JSON）

```json
{
  "groupId": "mymod.trade.basic",
  "version": 1,
  "bqQuestId": "",
  "requiresMods": ["gregtech"],
  "pages": [
    { "id": 40, "name": "MyMod 商店", "iconItem": "minecraft:emerald", "iconMeta": 0, "iconNbt": "", "isDefault": false }
  ],
  "trades": [
    {
      "id": "0e0f0d7a-1111-4abc-9def-aabbccddeeff",
      "tabId": 40,
      "orderId": 1,
      "currency": null,
      "fromItems": [ { "item": "minecraft:emerald", "meta": 0, "amount": 8, "nbtBase64": null } ],
      "toItems": [ { "item": "minecraft:diamond", "meta": 0, "amount": 1, "nbtBase64": null } ],
      "cooldown": 3600,
      "maxTrades": -1,
      "bqQuestId": ""
    }
  ]
}
```

字段以 `NekoTradeGroupDef` / `NekoTradeEntry` / `NekoPageEntry` 源码为准：`bqQuestId`（组级缺省，条目未绑定时继承）、`cooldown`（秒）、`maxTrades`（-1 不限）、`requiresMods`（任一缺席整组跳过）；条目字段与游戏内交易 JSON 模型完全一致（含可选 `recordNBT`）。

### 7.2 抽奖组（`pools/festival.json`，即 `LotteryPoolGroupDef` JSON）

```json
{
  "groupId": "mymod.lottery.festival",
  "version": 1,
  "requiresMods": [],
  "pools": [
    {
      "id": "festival_basic",
      "name": "节日池",
      "iconItem": "minecraft:fireworks",
      "iconMeta": 0,
      "iconNbt": "",
      "costItems": [ { "item": "minecraft:emerald", "meta": 0, "amount": 4 } ],
      "entries": [
        { "id": "bread",     "item": "minecraft:bread",     "meta": 0, "minAmount": 2, "maxAmount": 6, "weight": 100, "rarity": "COMMON" },
        { "id": "diamond",   "item": "minecraft:diamond",   "meta": 0, "minAmount": 1, "maxAmount": 1, "weight": 8,   "rarity": "EPIC" },
        { "id": "coin_back", "nekoCurrencyId": "neko",      "minAmount": 2, "maxAmount": 4, "weight": 20, "rarity": "RARE" }
      ],
      "pityConfig": { "enabled": true, "softPityThreshold": 30, "softPityIncrement": 5.0, "hardPityThreshold": 50, "guaranteedRarity": "EPIC", "replaceOnPity": true }
    }
  ]
}
```

字段以 `LotteryPoolGroupDef` / `LotteryPool` / `LotteryEntry` / `PityConfig` 源码为准：池模型与 `config/gtit/lottery/lottery.json` 完全一致（`rarity` 大小写不敏感，`costItems` 支持 `nbtBase64`/`oreDict`）；旧字段 `nekoCurrencyId`×`costPerDraw` 仍兼容（costItems 为空时自动合成）。货币奖品用条目级 `nekoCurrencyId`（`item` 留空）。

## 8. API 速查

| 方法 | 说明 |
| --- | --- |
| `NekoTradeIntegrationAPI.registerTradeGroup(NekoTradeGroupDef)` | 贸易组直调注册（E4a 起） |
| `NekoTradeIntegrationAPI.registerTradeAsset(TradeIntegrationAssetDef)` | 贸易资产注册（groupJson 文本载荷，E4b） |
| `NekoTradeIntegrationAPI.registerTradeAssetsFromJar(String ownerModId)` | 读 jar 清单批量注册贸易组（E4b） |
| `NekoTradeIntegrationAPI.unregisterGroup(String groupId)` | 按记账注销贸易组 |
| `LotteryIntegrationAPI.registerLotteryPool(LotteryPoolGroupDef)` | 抽奖池组直调注册（E4b） |
| `LotteryIntegrationAPI.registerLotteryPoolsFromJar(String ownerModId)` | 读 jar 清单批量注册抽奖池组（E4b） |
| `LotteryIntegrationAPI.unregisterLotteryPool(String groupId)` | 按记账注销抽奖池组 |

IMC key：`gtit:registerTradeGroup`（NBT `groupJson`）、`gtit:registerTradeAsset`（NBT `tradeAssetJson` [+ `ownerModId`]）、`gtit:registerLotteryPool`（NBT `groupJson`）。

---

## 9. 相关页面

- [交易系统](NekoVM-Trades.md) — 游戏内交易条目模型与猫猫币
- [配置文件详解](NekoVM-Config.md) — `config/gtit/*.json` 字段说明
- [Architecture-Overview](Architecture-Overview.md) — 包结构与关键类索引
- [Home](Home.md)

---

*文档核查基准：v1.7.44*
