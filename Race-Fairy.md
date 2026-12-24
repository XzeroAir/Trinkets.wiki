# Fairy

[Home](Home) / [Races](Races)

Fairies are tiny winged folk from stories of enchanted woods and hidden gardens. A Fairy in Trinkets and Baubles stands only a quarter as tall as a Human, with a pair of delicate wings that spread out behind them.

As a Fairy, you can slip through small openings, hover beside a cliff or climb the wall itself. Flying costs no mana, so you can save it for Mending Bloom. Cast the bloom where your allies are standing to heal them together, or drop damaged gear into it for repairs.

A Fairy has just four hearts, reduced reach and a much weaker melee attack. You can reach places most enemies can’t follow, but getting cornered is dangerous.

[Default stats](#default-stats) · [Abilities](#abilities) · [Elemental forms](#elemental-forms) · [Resistances](#resistances) · [Change form](#how-to-change-form) · [Mod compatibility](#mod-compatibility)

## Default stats

| Stat | Value |
| --- | --- |
| Height and width | 25% |
| Maximum MP | 200 |
| Magic Affinity | 3 |
| Maximum health | -60% (4 hearts) |
| Attack damage | -75% |
| Movement speed | -25% |
| Flight speed | -40% |
| Armor | -50% |
| Armor toughness | -25% |
| Jump strength | -25% |
| Step height | -0.35 |
| Reach | -35% |
| Swim speed | -25% |

These values apply to all Fairy forms before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Abilities

- [Flying](Ability-Flight) lets you take off by double-tapping Jump. For [Elytra Flight](Ability-Elytra-Style-Gliding), press Jump while falling. Both require visible wings.
- [Climbing](Ability-Climbing) lets you scale a wall even when your wings are hidden.
- [Mending Bloom](Ability-Mending-Bloom) heals allies in pulses for six seconds. Aim up to 15 blocks away and press **Race: Active**. The field can also repair dropped items and encourage plants to grow.

## Elemental forms

Every Fairy starts with four hearts and keeps the same reduced reach, movement and combat stats. You can still fly, climb and use Mending Bloom.

### Resistances

These resistances come from the form itself. The matching [elemental ability](Ability-Elemental-Protection) is available in the configuration but off by default. Neutral has no racial damage modifiers.

| Form | Matching resistance | Other resistances | Weakness |
| --- | --- | --- | --- |
| [Air](Air-Forms) | 50% | None | Void 50% |
| [Dark](Dark-Forms) | 50% | None | Light 50% |
| [Earth](Earth-Forms) | 50% | None | Water 50% |
| [Fire](Fire-Forms) | 50% | None | Ice 50% |
| [Ice](Ice-Forms) | 50% | None | Fire 50% |
| [Light](Light-Forms) | 50% | None | Dark 50% |
| [Lightning](Lightning-Forms) | 50% | None | Earth 50% |
| [Poison](Poison-Forms) | 50% | None | Water 50% |
| [Void](Void-Forms) | 50% | None | None |
| [Water](Water-Forms) | 50% | None | Lightning 50% |
| [Wood](Wood-Forms) | 50% | Water 50% | Fire 50% |

See [Damage and Resistance](Elements) for mixed damage and equipment bonuses.

## How to change form

- While equipped: [Ring of the Fairies](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-fairies)
- Temporary: [Fairy potion](Potions#temporary-transformations)
- Lasting: [Fairy Dew](Transformation-Consumables) · [Recipe](Transformation-Consumables#fairy-dew)

For an elemental form, use the [Race Selection Menu](Elemental-Forms) if your server allows it.

## Configuration

**Race registry ID:** `xat:fairy`

Open `config/trinkets/races/fairy.cfg` and look under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

## Mod compatibility

- **[Distinct Damage Descriptions](Mod-Compatibility):** When its compatibility setting is active, typed defenses replace the resistance table above. Excess resistance no longer heals you.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
