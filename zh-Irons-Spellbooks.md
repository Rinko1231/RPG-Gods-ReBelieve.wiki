# 铁魔法（Iron's Spellbooks）联动

可选的 [Iron's Spellbooks](https://github.com/iron431/Irons-Spells-n-Spellbooks) 联动。需要安装铁魔法及其前置（Curios、GeckoLib、Iron's Lib、PlayerAnimator）；只有检测到 `irons_spellbooks` 时才会加载 RPG Gods 的联动类。

## 法术事件条件

联动把铁魔法的法术事件转换成普通的 RPG Gods 恩赐条件：

| 事件 | 条件 |
| --- | --- |
| `SpellOnCastEvent` | `rpggods:spell_cast` |
| `SpellDamageEvent` | `rpggods:spell_damage` |
| `SpellHealEvent` | `rpggods:spell_heal` |

```json
"condition": { "type": "rpggods:spell_cast", "spell": "irons_spellbooks:firebolt" }
"condition": { "type": "rpggods:spell_damage", "spell": "irons_spellbooks:icicle", "min_amount": 5, "max_amount": 9 }
"condition": { "type": "rpggods:spell_damage", "min_amount": 10 }
"condition": { "type": "rpggods:spell_heal", "min_amount": 4 }
```

真正做什么由恩赐决定（例如 `rpggods:favor` 动作），所以加恩宠、阈值和冷却都是数据驱动的。这些恩赐会出现在恩宠界面的**法术**页，tooltip 显示条件与动作。`spell` 可选；`min_amount` / `max_amount` 可选，用于比较事件数值（法术伤害使用铁魔法事件中护甲减免前的数值）。

## 属性动作

通用的 `rpggods:attribute` 动作会在玩家恩宠等级位于恩赐 `range` 内时提供任意 Forge 属性：

```json
{
  "type": "rpggods:attribute",
  "attribute": "irons_spellbooks:fire_spell_power",
  "amount": 0.3,
  "operation": "add_multiplied_base"
}
```

恩宠等级离开范围、神祇被锁定/禁用时移除。未安装拥有该属性的模组时会被忽略，数据包仍可正常加载。

## 限额

* 供品有 `maxuses`、`restocks` 和 `cooldown`；法术条件可以设置可选的 `maxuses` 次数上限（不写或 <= 0 表示无限）。
* 法术恩赐用恩赐的 `cooldown` / `cooldown_category`（以及 `chance`）限流；`"cooldown": 0` 表示不限。
* 支持“每次命中达到多少伤害”的阈值设计；若要“累计造成 X 点伤害加 1 点”，需要持久化计数器，目前没有内置。

## 测试数据包

[`datapacks/iss-test`](https://github.com/Rinko1231/RPG-Gods-ReBelieve/tree/ReBelieve-1.20.1/datapacks/iss-test) 添加了 `iss:iron`：原版供品、恩宠 3 级以上 +30% 火焰法术强度，以及四个法术恩赐：

* `spell_cast_firebolt` — 施放 `irons_spellbooks:firebolt` 加 5 恩宠
* `spell_damage_small` — `irons_spellbooks:icicle` 造成 5–9 点伤害加 1 恩宠
* `spell_damage_large` — `irons_spellbooks:icicle` 造成 10 点以上伤害加 2 恩宠
* `spell_heal` — 任意法术治疗 1 点以上加 2 恩宠

当前铁魔法版本的火法强属性 ID 是 `irons_spellbooks:fire_spell_power`。
