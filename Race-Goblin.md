# Goblin

[Home](Home) / [Races](Races)

Goblins are small, sharp-eared creatures often cast as mischievous troublemakers in folklore. At half the height of a Human, a Goblin in Trinkets and Baubles looks right at home on the back of a wolf.

You can climb a wall to escape a fight or ride your own wolf back into it. While mounted, you direct the wolf’s attacks as well as its movement.

A Goblin moves faster and hits harder than a Human, but has only six hearts.

[Default stats](#default-stats) · [Abilities](#abilities) · [Elemental forms](#elemental-forms) · [Resistances](#resistances) · [Change form](#how-to-change-form) · [Mod compatibility](#mod-compatibility)

## Default stats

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

These values apply to all Goblin forms before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Abilities

- [Climbing](Ability-Climbing) lets you climb by jumping against a wall and moving into it. Hold Sneak to stay at the same height.
- [Wolf Rider](Ability-Wolf-Riding) turns your tamed adult wolf into an Alpha Wolf while you ride it. Aim at it and press **Race: Active** to mount, then press again to order an attack. Right-click still tells it to sit or stand.

## Elemental forms

Every Goblin keeps six hearts, the same speed and damage bonuses, Climbing and Wolf Rider. Your element changes your resistances and weaknesses.

### Resistances

These resistances come from the form itself. The matching [elemental ability](Ability-Elemental-Protection) is available in the configuration but off by default. Neutral has no racial damage modifiers.

| Form | Matching resistance | Other resistances | Weakness |
| --- | --- | --- | --- |
| [Air](Air-Forms) | 20% | None | Void 10% |
| [Dark](Dark-Forms) | 20% | None | Light 10% |
| [Earth](Earth-Forms) | 20% | None | Water 10% |
| [Fire](Fire-Forms) | 20% | None | Ice 10% |
| [Ice](Ice-Forms) | 20% | None | Fire 10% |
| [Light](Light-Forms) | 20% | None | Dark 10% |
| [Lightning](Lightning-Forms) | 20% | None | Earth 10% |
| [Poison](Poison-Forms) | 20% | None | Water 10% |
| [Void](Void-Forms) | 20% | None | None |
| [Water](Water-Forms) | 20% | None | Lightning 10% |
| [Wood](Wood-Forms) | 20% | Water 20% | Fire 10% |

See [Damage and Resistance](Elements) for mixed damage and equipment bonuses.

## How to change form

- While equipped: [Ring of the Goblins](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-goblins)
- Temporary: [Goblin potion](Potions#temporary-transformations)
- Lasting: [Goblin Soup](Transformation-Consumables) · [Recipe](Transformation-Consumables#goblin-soup)

For an elemental form, use the [Race Selection Menu](Elemental-Forms) if your server allows it.

## Configuration

**Race registry ID:** `xat:goblin`

Open `config/trinkets/races/goblin.cfg` and look under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

## Mod compatibility

- **[Wolf Armor and Storage](https://www.curseforge.com/minecraft/mc-mods/wolf-armor-and-storage):** With [Wolf Rider](Ability-Wolf-Riding), your wolf keeps the armor and toughness from its gear while you ride it as an Alpha Wolf. The optional Alpha Wolf Armor Mixin makes the armor and backpack visible while mounted.

- **[Distinct Damage Descriptions](Mod-Compatibility):** When its compatibility setting is active, typed defenses replace the resistance table above. Excess resistance no longer heals you.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
