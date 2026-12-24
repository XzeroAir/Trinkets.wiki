# Dwarf

[Home](Home) / [Races](Races)

Dwarves are a short, sturdy folk with a love of the earth and a taste for strong ale. The Dwarves of old tales carved halls into mountains and worked the metal they found there. In Trinkets and Baubles, a beautiful full beard is their most distinctive feature.

As a Dwarf, you can work in low tunnels and get more out of an ore vein with a suitable pickaxe. A Fortune pickaxe builds on their natural mining bonus. Silk Touch is the better choice when you want the block itself.

A Dwarf hits harder than a Human but walks and swings more slowly. With seven hearts, trading hits can be costly. You can customize the color of your braided beard and its bands separately.

[Default stats](#default-stats) · [Abilities](#abilities) · [Elemental forms](#elemental-forms) · [Resistances](#resistances) · [Change form](#how-to-change-form) · [Mod compatibility](#mod-compatibility)

## Default stats

| Stat | Value |
| --- | --- |
| Height and width | 75% |
| Maximum MP | 100 |
| Magic Affinity | 1.5 |
| Maximum health | -30% (7 hearts) |
| Attack speed | -25% |
| Attack damage | +25% |
| Movement speed | -25% |
| Knockback resistance | +20% |
| Armor toughness | +25% |

These values apply to all Dwarf forms before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Abilities

[Skilled Miner](Ability-Skilled-Miner) adjusts mining speed to the hardness of the block. Use a suitable pickaxe for a chance at extra drops and experience. Silk Touch disables the extra Fortune drops, but the experience bonus is separate.

## Elemental forms

Every Dwarf keeps seven hearts, the same combat and movement stats, and Skilled Miner. Your element changes your resistances and weaknesses.

### Resistances

These resistances come from the form itself. The matching [elemental ability](Ability-Elemental-Protection) is available in the configuration but off by default. Neutral has no racial damage modifiers.

| Form | Matching resistance | Other resistances | Weakness |
| --- | --- | --- | --- |
| [Air](Air-Forms) | 30% | Earth 10%, Fire 10% | Void 10% |
| [Dark](Dark-Forms) | 30% | Earth 10%, Fire 10% | Light 10% |
| [Earth](Earth-Forms) | 40% | Fire 10% | Water 10% |
| [Fire](Fire-Forms) | 40% | Earth 10% | Ice 10% |
| [Ice](Ice-Forms) | 30% | Earth 10%, Fire 10% | Fire 10% |
| [Light](Light-Forms) | 30% | Earth 10%, Fire 10% | Dark 10% |
| [Lightning](Lightning-Forms) | 30% | Earth 10%, Fire 10% | Earth 10% |
| [Poison](Poison-Forms) | 30% | Earth 10%, Fire 10% | Water 10% |
| [Void](Void-Forms) | 30% | Earth 10%, Fire 10% | None |
| [Water](Water-Forms) | 30% | Earth 10%, Fire 10% | Lightning 10% |
| [Wood](Wood-Forms) | 30% | Water 30% | Fire 10% |

The Ice form’s 10% Fire resistance cancels its 10% Fire weakness. The same happens with Earth damage for a Lightning Dwarf.

See [Damage and Resistance](Elements) for mixed damage and equipment bonuses.

## How to change form

- While equipped: [Ring of the Dwarves](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-dwarves)
- Temporary: [Dwarf potion](Potions#temporary-transformations)
- Lasting: [Dwarf Stout](Transformation-Consumables) · [Recipe](Transformation-Consumables#dwarf-stout)

For an elemental form, use the [Race Selection Menu](Elemental-Forms) if your server allows it.

## Configuration

**Race registry ID:** `xat:dwarf`

Open `config/trinkets/races/dwarf.cfg` and look under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

## Mod compatibility

- **[Distinct Damage Descriptions](Mod-Compatibility):** When its compatibility setting is active, typed defenses replace the resistance table above. Excess resistance no longer heals you.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
