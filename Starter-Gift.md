> [返回首页](Home.md)

# 新手礼包

> 玩家首次进入世界时自动发放一个新手宝箱（StarterGift），右击打开获得基础物资 + 随机戒指。礼包内容支持通过配置文件与指令自定义。

---

## 1. 触发机制

| 项目 | 内容 |
|------|------|
| **触发条件** | 玩家首次进入世界 |
| **持久化标志** | `PERSISTED_NBT_TAG` 中的 `gtit_received_starter_gift` |
| **发放时机** | 玩家登录事件 |
| **重复发放** | 否（已发放过的玩家不再触发） |

- 标志存储在玩家实体的 `PERSISTED_NBT_TAG` 中，跨死亡/重生/重启均保留。
- 重置玩家领取状态需使用 `/gtit gift claimreset` 指令（详见第 5 节）。

---

## 2. 新手宝箱物品（StarterGift）

| 项目 | 内容 |
|------|------|
| **类名** | `StarterGift` |
| **物品形态** | 带附魔光效的宝箱物品 |
| **使用方式** | 右击打开 |
| **打开后行为** | 给予物品 → 消耗宝箱 |
| **背包满处理** | 在玩家位置上方 1 格生成掉落物 |

- 右击使用后宝箱消失，物品进入玩家背包。
- 若背包已满，溢出物品以掉落物形式生成在玩家位置上方 1 格（避免覆盖玩家脚下方块）。

---

## 3. 默认必中物品表

每个新手宝箱必含以下物品：

| 物品 | 数量 |
|------|------|
| 面包 | 16 |
| 火把 | 64 |
| 床 | 1 |
| 箱子 | 8 |
| 猫猫币 | 1 |

> 📌 猫猫币是 GTIT 的核心货币，用于在 [猫猫售货机](Neko-Vending-Machine.md) 中兑换物品。

---

## 4. 默认随机池

| 项目 | 内容 |
|------|------|
| **池子内容** | 5 枚戒指：凌步 / 磐躯 / 龙息 / 裂山 / 疾风 |
| **抽取数量** | 2 枚 |
| **不含** | 饕餮戒指 |

- 每次开启宝箱从 5 枚中随机不重复抽取 2 枚。
- 戒指效果详见 [戒指系统](Rings.md)。
- 饕餮戒指只能通过宝箱战利品获取。

---

## 5. 配置文件 `config/gtit/gift_config.json`

### 5.1 JSON 结构

```json
{
  "guaranteed_items": [
    {
      "item": "minecraft:bread",
      "amount": 16,
      "meta": 0,
      "nbtBase64": null
    },
    {
      "item": "minecraft:torch",
      "amount": 64,
      "meta": 0,
      "nbtBase64": null
    }
  ],
  "random_items": [
    {
      "item": "gtit:ring_skywalk",
      "amount": 1,
      "meta": 0,
      "nbtBase64": null
    }
  ],
  "random_count": 2
}
```

### 5.2 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `guaranteed_items` | 数组 | 必中物品列表 |
| `random_items` | 数组 | 随机池 |
| `random_count` | 整数 | 从 `random_items` 抽取的数量 |
| `item` | 字符串 | 物品 ID（`modid:item_name`） |
| `amount` | 整数 | 数量 |
| `meta` | 整数 | 元数据 / 损伤值 |
| `nbtBase64` | 字符串/null | NBT 数据（Base64 编码，可选） |

### 5.3 加载行为

| 项目 | 内容 |
|------|------|
| **序列化库** | Gson（v1.5.12+ 从手写 JSON 迁移到 Gson） |
| **加载失败处理** | 回退默认配置 |
| **空列表处理** | 回退默认配置（避免礼包为空） |
| **热重载** | 支持指令触发重载（详见第 6 节） |

- 配置文件不存在时自动生成默认配置。
- 配置文件 JSON 格式错误时打印日志并回退默认。
- `guaranteed_items` 与 `random_items` 任一为空数组即视为整体回退。

---

## 6. 指令管理

所有指令均以 `/gtit gift` 为前缀，OP 权限要求。

### 6.1 `/gtit gift certain`

```
/gtit gift certain [yesNBT|noNBT]
```

- 设置必中物品（手持物品作为模板）。
- `[yesNBT|noNBT]`：是否保留手持物品的 NBT 数据。
- 执行后会清空原 `guaranteed_items`，将手持物品写入配置。

### 6.2 `/gtit gift random`

```
/gtit gift random <count> [yesNBT|noNBT]
```

- 设置随机池 + 抽取数量。
- `<count>`：抽取数量。
- `[yesNBT|noNBT]`：是否保留手持物品 NBT。
- 执行后会清空原 `random_items`，将手持物品加入随机池，并设置 `random_count = <count>`。

### 6.3 `/gtit gift reset`

```
/gtit gift reset
```

- 恢复默认配置（必中物品 + 随机池 + 抽取数）。

### 6.4 `/gtit gift claimlist`

```
/gtit gift claimlist
```

- 列出所有**已领取**新手礼包的玩家（含在线 + 离线），支持控制台执行。
- **在线玩家**：遍历内存 NBT（`EntityPlayer.PERSISTED_NBT_TAG` → `gtit_received_starter_gift`）。
- **离线玩家**：扫描 `playerdata/*.dat`（路径 `.dat 根 → ForgeData → PlayerPersisted → gtit_received_starter_gift`），通过 `usercache.json` 反查玩家名，查不到则显示 UUID。
- 输出分组显示在线 / 离线人数与名单，并给出合计。
- 用途：重置前先查看当前有哪些玩家已领取，便于精准 `claimreset`。

### 6.5 `/gtit gift claimreset`

```
/gtit gift claimreset [all|玩家名]
```

- 重置玩家领取状态（清空 `gtit_received_starter_gift` 标志），使其下次登录可再次领取。
- `all`：重置**所有**玩家（在线走内存 NBT，离线扫描 `.dat` 文件），并反馈在线 / 离线各自重置人数。
- `<玩家名>`：重置指定玩家，**真正支持离线玩家**（通过 `usercache.json` 查 UUID，回退扫描 `.dat`）。
- **支持控制台执行**（不仅是玩家）。

> ✅ **v1.7.35 离线修复**：此前 `claimreset` 对离线玩家实际无效——离线代码直接在 `.dat` 根 NBT 上查找 `PlayerPersisted`，但该键实际位于 `ForgeData` 子标签下，故永远命中失败。现已修正为 `ForgeData → PlayerPersisted` 正确路径，离线玩家可真正被重置。

---

## 7. 登录发放的额外行为

| 项目 | 内容 |
|------|------|
| **常规发放** | 给予新手宝箱（StarterGift） |
| **额外刷新** | 调用 `refreshEquippedRings` 刷新已装备戒指效果 |

- 登录时若检测到玩家已装备戒指（来自 Baubles 栏），会主动调用 `refreshEquippedRings` 重新应用戒指效果。
- 用途：避免服务器重启后部分戒指效果（如药水 / AttributeModifier）丢失。

---

## 8. 相关页面

- [戒指系统](Rings.md) — 随机池中 5 枚戒指的效果
- [猫猫售货机总览](Neko-Vending-Machine.md) — 猫猫币的使用场景
- [配置文件详解](NekoVM-Config.md) — `gift_config.json` 字段
- [Home](Home.md)

---

*最后更新：v1.6.34 · 文档核查基准：v1.6.35*
