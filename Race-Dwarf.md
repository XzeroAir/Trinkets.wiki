# Dwarf

[Home](Home) / [Races](Races)

Dwarves fit into lower spaces and mine faster with a suitable pickaxe. They hit harder but swing more slowly. A Dwarf can color the braided beard and its bands separately.

**Race registry ID:** `xat:dwarf`

[Change form](#how-to-change-form) · [Abilities](#abilities) · [Default stats](#default-stats-neutral) · [Elemental forms](#elemental-forms)

## How to change form

- While equipped: [Ring of the Dwarves](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-dwarves)
- Temporary: [Dwarf potion](Potions#temporary-transformations)
- Lasting: [Dwarf Stout](Transformation-Consumables) · [Recipe](Transformation-Consumables#dwarf-stout)

## Abilities

[Skilled Miner](Ability-Skilled-Miner)

[Elemental forms](Elemental-Forms) can change your resistances.

## Default stats (Neutral)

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

These values are for the base form before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Elemental forms

Unlike the Neutral form, these variants do not have the base racial modifiers to armor toughness, attack damage, attack speed, knockback resistance, maximum health and movement speed.

The percentages below come from the form itself. The last column lists separate abilities that can add protection. See [Elemental Forms](Elemental-Forms) for how to choose a form and [Damage and Resistance](Elements) for how bonuses combine. The Ice form has both 10% Fire resistance and a 10% Fire weakness. They cancel each other out. The same applies to Earth for Lightning Dwarves.

| Form | Racial resistance | Weakness | Added abilities |
| --- | --- | --- | --- |
| [Air](Air-Forms) | Air 30%, Earth 10%, Fire 10% | Void 10% | [Air Immunity](Ability-Air-Immunity) |
| [Dark](Dark-Forms) | Dark 30%, Earth 10%, Fire 10% | Light 10% | [Dark Immunity](Ability-Dark-Immunity) |
| [Earth](Earth-Forms) | Earth 40%, Fire 10% | Water 10% | [Earth Immunity](Ability-Earth-Immunity) |
| [Fire](Fire-Forms) | Fire 40%, Earth 10% | Ice 10% | [Fire Immunity](Ability-Fire-Immunity) |
| [Ice](Ice-Forms) | Ice 30%, Earth 10%, Fire 10% | Fire 10% | [Ice Immunity](Ability-Ice-Immunity) |
| [Light](Light-Forms) | Light 30%, Earth 10%, Fire 10% | Dark 10% | [Light Immunity](Ability-Light-Immunity) |
| [Lightning](Lightning-Forms) | Lightning 30%, Earth 10%, Fire 10% | Earth 10% | [Lightning Immunity](Ability-Lightning-Immunity) |
| [Poison](Poison-Forms) | Poison 30%, Earth 10%, Fire 10% | Water 10% | [Poison Immunity](Ability-Poison-Immunity) |
| [Void](Void-Forms) | Void 30%, Earth 10%, Fire 10% | None | [Void Immunity](Ability-Void-Immunity) |
| [Water](Water-Forms) | Water 30%, Earth 10%, Fire 10% | Lightning 10% | [Water Immunity](Ability-Water-Immunity) |
| [Wood](Wood-Forms) | Wood 30%, Water 30% | Fire 10% | [Wood Immunity](Ability-Wood-Immunity) |

**Configuration:** `config/trinkets/races/dwarf.cfg` under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
