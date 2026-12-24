# Elf

[Home](Home) / [Races](Races)

Elves can charge a bow shot beyond a normal draw. In forest biomes they also gain +20% movement speed, +50% attack speed and +20% jump strength on top of the modifiers below.

**Race registry ID:** `xat:elf`

[Change form](#how-to-change-form) · [Abilities](#abilities) · [Default stats](#default-stats-neutral) · [Elemental forms](#elemental-forms) · [Mod compatibility](#mod-compatibility)

## How to change form

- While equipped: [Ring of the Elves](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-elves)
- Temporary: [Elf potion](Potions#temporary-transformations)
- Lasting: [Elf Sap](Transformation-Consumables) · [Recipe](Transformation-Consumables#elf-sap)

## Abilities

[Skilled Archer](Ability-Charged-Bow-Shot)

[Elemental forms](Elemental-Forms) can change your resistances.

## Default stats (Neutral)

| Stat | Value |
| --- | --- |
| Height and width | 100% |
| Maximum MP | 150 |
| Magic Affinity | 2 |
| Attack speed | +30% |
| Movement speed | +10% |

These values are for the base form before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Elemental forms

Unlike the Neutral form, these variants do not have the base racial modifiers to attack speed and movement speed.

The percentages below come from the form itself. The last column lists separate abilities that can add protection. See [Elemental Forms](Elemental-Forms) for how to choose a form and [Damage and Resistance](Elements) for how bonuses combine.

| Form | Racial resistance | Weakness | Added abilities |
| --- | --- | --- | --- |
| [Air](Air-Forms) | Air 30% | Void 10% | [Air Immunity](Ability-Air-Immunity) |
| [Dark](Dark-Forms) | Dark 30% | Light 10% | [Dark Immunity](Ability-Dark-Immunity) |
| [Earth](Earth-Forms) | Earth 30% | Water 10% | [Earth Immunity](Ability-Earth-Immunity) |
| [Fire](Fire-Forms) | Fire 30% | Ice 10% | [Fire Immunity](Ability-Fire-Immunity) |
| [Ice](Ice-Forms) | Ice 30% | Fire 10% | [Ice Immunity](Ability-Ice-Immunity) |
| [Light](Light-Forms) | Light 30% | Dark 10% | [Light Immunity](Ability-Light-Immunity) |
| [Lightning](Lightning-Forms) | Lightning 30% | Earth 10% | [Lightning Immunity](Ability-Lightning-Immunity) |
| [Poison](Poison-Forms) | Poison 30% | Water 10% | [Poison Immunity](Ability-Poison-Immunity) |
| [Void](Void-Forms) | Void 30% | None | [Void Immunity](Ability-Void-Immunity) |
| [Water](Water-Forms) | Water 30% | Lightning 10% | [Water Immunity](Ability-Water-Immunity) |
| [Wood](Wood-Forms) | Wood 30%, Water 30% | Fire 10% | [Wood Immunity](Ability-Wood-Immunity) |

**Configuration:** `config/trinkets/races/elf.cfg` under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

## Mod compatibility

- **[Spartan Weaponry](https://www.curseforge.com/minecraft/mc-mods/spartan-weaponry):** By default, [Skilled Archer](Ability-Charged-Bow-Shot) treats the wooden longbow as a 70-pound bow, compared with 40 pounds for a vanilla bow.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
