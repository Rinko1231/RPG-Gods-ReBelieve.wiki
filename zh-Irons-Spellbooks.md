# 铁魔法（Iron's Spellbooks）联动

可选的 [Iron's Spellbooks](https://github.com/iron431/Irons-Spells-n-Spellbooks) 联动。需要安装铁魔法及其前置（Curios、GeckoLib、Iron's Lib、PlayerAnimator）；只有检测到 irons_spellbooks 时才会加载 RPG Gods 的联动类。

## 属性动作

通用的 pggods:attribute 动作会在玩家恩宠等级位于恩赐 ange 内时提供任意 Forge 属性：

`json
{
  "type": "rpggods:attribute",
  "attribute": "irons_spellbooks:fire_spell_power",
  "amount": 0.3,
  "operation": "add_multiplied_base"
}
`

恩宠等级离开范围、神祇被锁定/禁用，或重新加载时数据包不再存在，修饰符都会自动移除。未安装拥有该属性的模组时会被忽略，数据包仍可正常加载。

## 法术事件

安装铁魔法后，以下事件会增加 iss:iron 的恩宠：

| 事件 | 恩宠 |
| --- | --- |
| SpellOnCastEvent（成功施法） | +10 |
| SpellDamageEvent（法术造成伤害，每次命中） | +4 |
| SpellHealEvent（法术治疗） | +8 |

神祇必须存在且已解锁，否则忽略这些事件。

## 测试数据包

[datapacks/iss-test](https://github.com/Rinko1231/RPG-Gods-ReBelieve/tree/ReBelieve-1.20.1/datapacks/iss-test) 添加了 iss:iron：使用原版物品作为供品，恩宠 3 级及以上提供 +30% 火焰法术强度。

注意：当前固定的铁魔法版本属性 ID 是 irons_spellbooks:fire_spell_power，旧版本使用 irons_spellbooks:fire_magic_power。测试包同时包含两个 ID，缺失的属性会被忽略。