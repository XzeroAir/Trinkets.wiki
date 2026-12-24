# Elf

[Home](Home) / [Races](Races)

Elves are a forest-dwelling people with long, pointed ears. From a distance you might mistake one for a Human of the same height, especially under a hood. In fantasy tales, few archers can rival an Elf on home ground.

As an Elf, you can spend mana to charge a bow beyond its normal draw. A quick shot still works when an enemy is close. With time to aim, you can hold the draw for a stronger hit.

Forests give Elves an extra 20% movement speed, 50% attack speed and 20% jump strength. These bonuses apply to every Elf on top of the usual movement and attack speed bonuses.

[Default stats](#default-stats) · [Abilities](#abilities) · [Elemental forms](#elemental-forms) · [Resistances](#resistances) · [Change form](#how-to-change-form) · [Mod compatibility](#mod-compatibility)

## Default stats

| Stat | Value |
| --- | --- |
| Height and width | 100% |
| Maximum MP | 150 |
| Magic Affinity | 2 |
| Attack speed | +30% |
| Movement speed | +10% |

These values apply to all Elf forms before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Abilities

[Skilled Archer](Ability-Charged-Bow-Shot) activates when you sneak before drawing your bow. Keep sneaking until you hear the ready sound. At the default affinity, a full three-second charge with a vanilla bow costs 100 MP.

## Elemental forms

Every Elf keeps Skilled Archer and the same speed bonuses, both in and out of forests. Your element changes your resistances and weaknesses.

### Resistances

These resistances come from the form itself. The matching [elemental ability](Ability-Elemental-Protection) is available in the configuration but off by default. Neutral has no racial damage modifiers.

| Form | Matching resistance | Other resistances | Weakness |
| --- | --- | --- | --- |
| [Air](Air-Forms) | 30% | None | Void 10% |
| [Dark](Dark-Forms) | 30% | None | Light 10% |
| [Earth](Earth-Forms) | 30% | None | Water 10% |
| [Fire](Fire-Forms) | 30% | None | Ice 10% |
| [Ice](Ice-Forms) | 30% | None | Fire 10% |
| [Light](Light-Forms) | 30% | None | Dark 10% |
| [Lightning](Lightning-Forms) | 30% | None | Earth 10% |
| [Poison](Poison-Forms) | 30% | None | Water 10% |
| [Void](Void-Forms) | 30% | None | None |
| [Water](Water-Forms) | 30% | None | Lightning 10% |
| [Wood](Wood-Forms) | 30% | Water 30% | Fire 10% |

See [Damage and Resistance](Elements) for mixed damage and equipment bonuses.

## How to change form

- While equipped: [Ring of the Elves](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-elves)
- Temporary: [Elf potion](Potions#temporary-transformations)
- Lasting: [Elf Sap](Transformation-Consumables) · [Recipe](Transformation-Consumables#elf-sap)

For an elemental form, use the [Race Selection Menu](Elemental-Forms) if your server allows it.

## Configuration

**Race registry ID:** `xat:elf`

Open `config/trinkets/races/elf.cfg` and look under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

## Mod compatibility

- **[Spartan Weaponry](https://www.curseforge.com/minecraft/mc-mods/spartan-weaponry):** By default, [Skilled Archer](Ability-Charged-Bow-Shot) treats the wooden longbow as a 70-pound bow, compared with 40 pounds for a vanilla bow.

- **[Distinct Damage Descriptions](Mod-Compatibility):** When its compatibility setting is active, typed defenses replace the resistance table above. Excess resistance no longer heals you.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
