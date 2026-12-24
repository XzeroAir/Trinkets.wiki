# Dragon

[Home](Home) / [Races](Races)

Dragons can fly and search for ores. The element determines which breath attack you use. A Fire Dragon and a Lightning Dragon have the same base mana pool but different attacks.

**Race registry ID:** `xat:dragon`

[Change form](#how-to-become-a-dragon) · [Abilities](#abilities) · [Default stats](#default-stats-neutral) · [Elemental forms](#elemental-forms) · [Mod compatibility](#mod-compatibility)

## How to become a Dragon

- While equipped: [Ring of the Dragons](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-dragons)
- Temporary: [Dragon potion](Potions#temporary-transformations)
- Lasting: [Dragon Gem](Transformation-Consumables) · [Recipe](Transformation-Consumables#dragon-gem)

The ring, potion and gem also come in Fire, Ice and Lightning versions. For Light, use the Race Selection Menu if available.

## Abilities

All Dragons: [Flying](Ability-Flight), [Elytra Flight](Ability-Elytra-Style-Gliding), [Night Vision](Ability-Night-Vision), [Greedy Eyes](Ability-Greedy-Eyes)

| Form | Elemental abilities |
| --- | --- |
| Neutral | [Dragon Breath](Ability-Dragon-Breath) |
| Fire | [Fire Breath](Ability-Fire-Breath), [Fire Immunity](Ability-Fire-Immunity) |
| Ice | [Ice Breath](Ability-Ice-Breath), [Ice Immunity](Ability-Ice-Immunity), [Frost Walker](Ability-Frost-Walker) |
| Lightning | [Lightning Breath](Ability-Lightning-Breath), [Lightning Immunity](Ability-Lightning-Immunity), [Lightning Affinity](Ability-Lightning-Bolt) |
| Light | [Light Breath](Ability-Light-Breath), [Light Immunity](Ability-Light-Immunity) |

See [all Dragon forms](#elemental-forms) for the immunities and weaknesses of each element.

## Default stats (Neutral)

| Stat | Value |
| --- | --- |
| Height and width | 120% |
| Maximum MP | 200 |
| Magic Affinity | 2 |
| Maximum health | +25% (12.5 hearts) |
| Attack damage | +50% |
| Flight speed | -40% |
| Armor toughness | +50% |

These values are for the base form before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Elemental forms

The percentages below come from the form itself. The last column lists separate abilities that can add protection. See [Elemental Forms](Elemental-Forms) for how to choose a form and [Damage and Resistance](Elements) for how bonuses combine. Fire, Ice and Lightning give -60% flight speed instead of -40%. Wood has no flight speed penalty, but also loses the usual Dragon bonuses to maximum health, attack damage and armor toughness. Forms without a breath attack keep flight, Night Vision and Greedy Eyes.

| Form | Racial resistance | Weakness | Added abilities |
| --- | --- | --- | --- |
| [Air](Air-Forms) | Air 100% | Void 50% | [Air Immunity](Ability-Air-Immunity) |
| [Dark](Dark-Forms) | Dark 100% | Light 50% | [Dark Immunity](Ability-Dark-Immunity) |
| [Earth](Earth-Forms) | Earth 100% | Water 50% | [Earth Immunity](Ability-Earth-Immunity) |
| [Fire](Fire-Forms) | Fire 100% | Ice 50% | [Fire Immunity](Ability-Fire-Immunity), [Fire Breath](Ability-Fire-Breath) |
| [Ice](Ice-Forms) | Ice 100% | Fire 50% | [Ice Immunity](Ability-Ice-Immunity), [Ice Breath](Ability-Ice-Breath), [Frost Walker](Ability-Frost-Walker) |
| [Light](Light-Forms) | Light 100% | Dark 50% | [Light Immunity](Ability-Light-Immunity), [Light Breath](Ability-Light-Breath) |
| [Lightning](Lightning-Forms) | Lightning 100% | Earth 50% | [Lightning Immunity](Ability-Lightning-Immunity), [Lightning Breath](Ability-Lightning-Breath), [Lightning Affinity](Ability-Lightning-Bolt) |
| [Poison](Poison-Forms) | Poison 100% | Water 50% | [Poison Immunity](Ability-Poison-Immunity) |
| [Void](Void-Forms) | Void 100% | None | [Void Immunity](Ability-Void-Immunity) |
| [Water](Water-Forms) | Water 100% | Lightning 50% | [Water Immunity](Ability-Water-Immunity) |
| [Wood](Wood-Forms) | Wood 100%, Water 15% | Fire 50% | [Wood Immunity](Ability-Wood-Immunity) |

**Configuration:** `config/trinkets/races/dragon.cfg` under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

## Mod compatibility

- **[Simple Difficulty](https://www.curseforge.com/minecraft/mc-mods/simpledifficulty) and [Tough As Nails](https://www.curseforge.com/minecraft/mc-mods/tough-as-nails):** The Fire form grants [Heat Immunity](Ability-Heat-Immunity) against hyperthermia. The Ice form grants [Cold Immunity](Ability-Cold-Immunity) against hypothermia.
- **[Lycanites Mobs](https://www.curseforge.com/minecraft/mc-mods/lycanites-mobs):** The Fire form removes Smouldering. The Lightning form removes Paralysis.
- **[Ice and Fire: RLCraft Edition](https://www.curseforge.com/minecraft/mc-mods/iceandfire-rlcraft):** The Lightning form removes Paralysis.
- **[Enhanced Visuals](https://www.curseforge.com/minecraft/mc-mods/enhancedvisuals):** [Gritless Vision](Ability-Gritless-Vision) hides on-screen fire and smoke. It is off by default.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
