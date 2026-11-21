# Iron's Spellbooks integration

Optional integration with [Iron's Spellbooks](https://github.com/iron431/Irons-Spells-n-Spellbooks). It requires Iron's Spellbooks and its dependencies (Curios, GeckoLib, Iron's Lib, PlayerAnimator); the RPG Gods integration classes are only loaded when `irons_spellbooks` is present.

## Spell event conditions

The integration turns Iron's spell events into ordinary RPG Gods perk conditions:

| Event | Condition |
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

The perk decides what happens (for example a `rpggods:favor` action), so favor gain, thresholds and cooldowns are data-driven. These perks appear in the favor GUI's **Spells** tab with their condition and action tooltips. `spell` is optional; `min_amount` / `max_amount` are optional and compare the event amount (spell damage is the pre-armor amount from Iron's event).

## Attribute action

The generic `rpggods:attribute` action grants any Forge attribute while the player's favor level is inside the perk's range:

```json
{
  "type": "rpggods:attribute",
  "attribute": "irons_spellbooks:fire_spell_power",
  "amount": 0.3,
  "operation": "add_multiplied_base"
}
```

The modifier is removed when the favor level leaves the range or the deity is locked/disabled. Attributes from mods that are not installed are ignored, so the data pack still loads.

## Limits

* Offerings have `maxuses`, `restocks` and `cooldown`; spell conditions accept an optional `maxuses` cap (omitted or <= 0 = unlimited).
* Spell perks use the normal perk `cooldown` / `cooldown_category` (and `chance`) as a throttle. `"cooldown": 0` means unlimited.
* Per-hit damage thresholds are supported; a cumulative "every X total damage" design would need a persistent counter and is not built in.

## Test data pack

[`datapacks/iss-test`](https://github.com/Rinko1231/RPG-Gods-ReBelieve/tree/ReBelieve-1.20.1/datapacks/iss-test) adds `iss:iron` with vanilla offerings, +30% fire spell power at favor 3+, and four spell perks:

* `spell_cast_firebolt` — casting `irons_spellbooks:firebolt` grants 5 favor
* `spell_damage_small` — `irons_spellbooks:icicle` dealing 5–9 damage grants 1 favor
* `spell_damage_large` — `irons_spellbooks:icicle` dealing 10+ damage grants 2 favor
* `spell_heal` — any spell healing 1+ grants 2 favor

The fire spell power attribute is `irons_spellbooks:fire_spell_power` in the pinned Iron's version.
