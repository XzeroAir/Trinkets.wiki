# Faelis

[Home](Home) / [Races](Races)

Faelis are feline folk, a little smaller than Humans, with cat ears and a long tail. They share a cat’s fondness for high perches and milk.

As a Faelis, you can scale walls, fight barehanded and get a burst of speed and strength from milk. A Faelis jumps higher and moves faster than a Human, but heavy equipment cuts into both advantages.

Leave both hands empty for an extra 3.25 melee damage. The [Faelis Claw](Faelis-Claw) adds a separate chance to cause Bleed. If you’re carrying a shield or a torch in your off hand, put it away before fighting barehanded.

[Default stats](#default-stats) · [Abilities](#abilities) · [Elemental forms](#elemental-forms) · [Resistances](#resistances) · [Change form](#how-to-change-form) · [Mod compatibility](#mod-compatibility)

## Default stats

| Stat | Value |
| --- | --- |
| Height and width | 85% |
| Maximum MP | 100 |
| Magic Affinity | 1.25 |
| Maximum health | -25% (7.5 hearts) |
| Attack speed | +15% |
| Attack damage | -25% |
| Movement speed | +15% |
| Armor toughness | -15% |
| Luck | +1 |
| Jump strength | +60% |
| Step height | +0.6 |
| Reach | -10% |
| Swim speed | +30% |

These values apply to all Faelis forms before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Abilities

- [Climbing](Ability-Climbing) lets you scale a wall by jumping and moving into it. Hold Sneak to stay in place.
- [Night Vision](Ability-Night-Vision) is **off by default** for Faelis. A server can enable it for the race, or you can get it from equipment.

## Elemental forms

Every Faelis keeps the same stats and climbing ability. Milk gives you the same boost, and heavy equipment still slows you down and reduces your jump strength.

### Resistances

These resistances come from the form itself. The matching [elemental ability](Ability-Elemental-Protection) is available in the configuration but off by default. Neutral has no racial damage modifiers.

| Form | Matching resistance | Other resistances | Weakness |
| --- | --- | --- | --- |
| [Air](Air-Forms) | 10% | None | Void 10% |
| [Dark](Dark-Forms) | 10% | None | Light 10% |
| [Earth](Earth-Forms) | 10% | None | Water 10% |
| [Fire](Fire-Forms) | 10% | None | Ice 10% |
| [Ice](Ice-Forms) | 10% | None | Fire 10% |
| [Light](Light-Forms) | 10% | None | Dark 10% |
| [Lightning](Lightning-Forms) | 10% | None | Earth 10% |
| [Poison](Poison-Forms) | 10% | None | Water 10% |
| [Void](Void-Forms) | 10% | None | None |
| [Water](Water-Forms) | 10% | None | Lightning 10% |
| [Wood](Wood-Forms) | 10% | Water 10% | Fire 10% |

See [Damage and Resistance](Elements) for mixed damage and equipment bonuses.

## How to change form

- While equipped: [Ring of the Faelis](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-faelis)
- Temporary: [Faelis potion](Potions#temporary-transformations)
- Lasting: [Faelis Nip](Transformation-Consumables) · [Recipe](Transformation-Consumables#faelis-nip)

For an elemental form, use the [Race Selection Menu](Elemental-Forms) if your server allows it.

## Equipment and milk

Heavy equipment reduces movement speed and jump strength. Check the weight on the item tooltip. Drinking milk grants Invigorated, temporarily increasing speed, attack damage and jump strength.

## Configuration

**Race registry ID:** `xat:faelis`

Open `config/trinkets/races/faelis.cfg` and look under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

## Mod compatibility

- **[Distinct Damage Descriptions](Mod-Compatibility):** When its compatibility setting is active, typed defenses replace the resistance table above. Excess resistance no longer heals you.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
