# Goblin

[Home](Home) / [Races](Races)

A Goblin can climb walls or ride a tamed wolf. Aim at your own adult wolf and press **Race: Active** to mount it. Right-clicking still tells it to sit or stand.

**Race registry ID:** `xat:goblin`

[Change form](#how-to-change-form) · [Abilities](#abilities) · [Default stats](#default-stats-neutral) · [Elemental forms](#elemental-forms) · [Mod compatibility](#mod-compatibility)

## How to change form

- While equipped: [Ring of the Goblins](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-goblins)
- Temporary: [Goblin potion](Potions#temporary-transformations)
- Lasting: [Goblin Soup](Transformation-Consumables) · [Recipe](Transformation-Consumables#goblin-soup)

## Abilities

[Climbing](Ability-Climbing), [Wolf Rider](Ability-Wolf-Riding)

[Elemental forms](Elemental-Forms) can change your resistances.

## Default stats (Neutral)

| Stat | Value |
| --- | --- |
| Height and width | 50% |
| Maximum MP | 75 |
| Magic Affinity | 1 |
| Maximum health | -40% (6 hearts) |
| Attack damage | +50% |
| Movement speed | +20% |
| Luck | +1 |
| Swim speed | +10% |

These values are for the base form before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Elemental forms

Unlike the Neutral form, these variants do not have the base racial modifiers to attack damage, luck, maximum health, movement speed and swim speed.

The percentages below come from the form itself. The last column lists separate abilities that can add protection. See [Elemental Forms](Elemental-Forms) for how to choose a form and [Damage and Resistance](Elements) for how bonuses combine.

| Form | Racial resistance | Weakness | Added abilities |
| --- | --- | --- | --- |
| [Air](Air-Forms) | Air 20% | Void 10% | [Air Immunity](Ability-Air-Immunity) |
| [Dark](Dark-Forms) | Dark 20% | Light 10% | [Dark Immunity](Ability-Dark-Immunity) |
| [Earth](Earth-Forms) | Earth 20% | Water 10% | [Earth Immunity](Ability-Earth-Immunity) |
| [Fire](Fire-Forms) | Fire 20% | Ice 10% | [Fire Immunity](Ability-Fire-Immunity) |
| [Ice](Ice-Forms) | Ice 20% | Fire 10% | [Ice Immunity](Ability-Ice-Immunity) |
| [Light](Light-Forms) | Light 20% | Dark 10% | [Light Immunity](Ability-Light-Immunity) |
| [Lightning](Lightning-Forms) | Lightning 20% | Earth 10% | [Lightning Immunity](Ability-Lightning-Immunity) |
| [Poison](Poison-Forms) | Poison 20% | Water 10% | [Poison Immunity](Ability-Poison-Immunity) |
| [Void](Void-Forms) | Void 20% | None | [Void Immunity](Ability-Void-Immunity) |
| [Water](Water-Forms) | Water 20% | Lightning 10% | [Water Immunity](Ability-Water-Immunity) |
| [Wood](Wood-Forms) | Wood 20%, Water 20% | Fire 10% | [Wood Immunity](Ability-Wood-Immunity) |

**Configuration:** `config/trinkets/races/goblin.cfg` under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

## Mod compatibility

- **[Wolf Armor and Storage](https://www.curseforge.com/minecraft/mc-mods/wolf-armor-and-storage):** With [Wolf Rider](Ability-Wolf-Riding), your wolf keeps the armor and toughness from its gear while you ride it as an Alpha Wolf. The optional Alpha Wolf Armor Mixin makes the armor and backpack visible while mounted.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
