# Iron's Spellbooks integration

Optional integration with [Iron's Spellbooks](https://github.com/iron431/Irons-Spells-n-Spellbooks). It requires Iron's Spellbooks and its dependencies (Curios, GeckoLib, Iron's Lib, PlayerAnimator); the RPG Gods classes are only loaded when irons_spellbooks is present.

## Attribute action

The generic pggods:attribute action grants any Forge attribute while the player's favor level is inside the perk's range:

`json
{
  "type": "rpggods:attribute",
  "attribute": "irons_spellbooks:fire_spell_power",
  "amount": 0.3,
  "operation": "add_multiplied_base"
}
`

The modifier is removed automatically when the favor level leaves the range, the deity is locked/disabled, or the player reloads without the data pack. Attributes from mods that are not installed are ignored, so the data pack still loads.

## Spell events

When Iron's Spellbooks is installed, the following events grant favor with iss:iron:

| Event | Favor |
| --- | --- |
| SpellOnCastEvent (spell cast) | +10 |
| SpellDamageEvent (spell damage, per hit) | +4 |
| SpellHealEvent (spell healing) | +8 |

The deity must exist and be unlocked; otherwise the events are ignored.

## Test data pack

[datapacks/iss-test](https://github.com/Rinko1231/RPG-Gods-ReBelieve/tree/ReBelieve-1.20.1/datapacks/iss-test) adds iss:iron with vanilla offerings and a perk that grants +30% fire spell power at favor level 3 and above.

Note: in the pinned Iron's Spellbooks version the attribute id is irons_spellbooks:fire_spell_power; older versions used irons_spellbooks:fire_magic_power. The test pack includes both ids, and a missing attribute is ignored.