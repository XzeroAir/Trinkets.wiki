# Slime

[Home](Home) / [Races](Races)

Slimes are translucent. In Survival, losing health makes you smaller and healing restores your size. At 10% health or less you are a quarter of your full size. Summoning also costs health, so it can shrink you.

**Race registry ID:** `xat:slime`

[Change form](#how-to-change-form) · [Abilities](#abilities) · [Default stats](#default-stats-neutral) · [Elemental forms](#elemental-forms) · [Mod compatibility](#mod-compatibility)

Slimes have 20% Neutral resistance. A Neutral Slime does not heal from elemental damage. Elemental Slimes can heal from matching damage when their resistance exceeds 100%. A Wood Slime reaches that threshold by default with its racial resistance and [Wood Immunity](Ability-Wood-Immunity).

## How to change form

- While equipped: [Ring of the Slimes](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-slimes)
- Temporary: [Slime potion](Potions#temporary-transformations)
- Lasting: [Slime Jelly](Transformation-Consumables) · [Recipe](Transformation-Consumables#slime-jelly)

## Abilities

[Bouncy](Ability-Bouncy), [Summon Slime](Ability-Summon-Slime)

[Elemental forms](Elemental-Forms) can change your resistances.

## Default stats (Neutral)

| Stat | Value |
| --- | --- |
| Height and width | 100% |
| Maximum MP | 100 |
| Magic Affinity | 2 |
| Knockback resistance | +20% |

These values are for the base form before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Elemental forms

The percentages below come from the form itself. The last column lists separate abilities that can add protection. See [Elemental Forms](Elemental-Forms) for how to choose a form and [Damage and Resistance](Elements) for how bonuses combine. All forms also resist Neutral damage by 20%. The table leaves out the smaller 15% bonuses to Magic and other elements. Healing requires more than 100% resistance to the matching damage type.

| Form | Racial resistance | Weakness | Added abilities |
| --- | --- | --- | --- |
| [Air](Air-Forms) | Air 100% (healing) | Void 100% | [Air Immunity](Ability-Air-Immunity) |
| [Dark](Dark-Forms) | Dark 100% (healing) | Light 100% | [Dark Immunity](Ability-Dark-Immunity) |
| [Earth](Earth-Forms) | Earth 100% (healing) | Water 100% | [Earth Immunity](Ability-Earth-Immunity) |
| [Fire](Fire-Forms) | Fire 100% (healing) | Ice 100% | [Fire Immunity](Ability-Fire-Immunity) |
| [Ice](Ice-Forms) | Ice 100% (healing) | Fire 100% | [Ice Immunity](Ability-Ice-Immunity) |
| [Light](Light-Forms) | Light 100% (healing) | Dark 100% | [Light Immunity](Ability-Light-Immunity) |
| [Lightning](Lightning-Forms) | Lightning 100% (healing) | Earth 100% | [Lightning Immunity](Ability-Lightning-Immunity) |
| [Poison](Poison-Forms) | Poison 100% (healing) | Water 100% | [Poison Immunity](Ability-Poison-Immunity) |
| [Void](Void-Forms) | Void 100% (healing) | None | [Void Immunity](Ability-Void-Immunity) |
| [Water](Water-Forms) | Water 100% (healing) | Lightning 100% | [Water Immunity](Ability-Water-Immunity) |
| [Wood](Wood-Forms) | Wood 100% (healing) | Fire 100% | [Wood Immunity](Ability-Wood-Immunity) |

**Configuration:** `config/trinkets/races/slime.cfg` under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

## Mod compatibility

- **[Distinct Damage Descriptions](https://www.curseforge.com/minecraft/mc-mods/distinct-damage-descriptions):** With [DDD compatibility](Mod-Compatibility) enabled, resistance above 100% no longer heals an elemental Slime. It still protects you from matching damage.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
