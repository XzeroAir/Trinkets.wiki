# Human

[Home](Home) / [Races](Races)

Humans are the familiar adventurers of Minecraft. They keep the appearance of your player skin and the usual player proportions. When a race is described as half size or twice as tall, it’s a Human they’re being compared with.

Human is the usual starting race. A Neutral Human has no built-in abilities, size changes or elemental defenses. You can still get abilities from equipment without changing race.

An elemental Human keeps the same size and mana pool but gains protection tied to an element. If you just want to return to Human briefly, a Human potion suppresses your current transformation without erasing it.

[Default stats](#default-stats) · [Abilities](#abilities) · [Elemental forms](#elemental-forms) · [Resistances](#resistances) · [Change form](#how-to-change-form) · [Mod compatibility](#mod-compatibility)

## Default stats

| Stat | Value |
| --- | --- |
| Height and width | 100% |
| Maximum MP | 100 |
| Magic Affinity | 1 |

These values apply to all Human forms before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Abilities

The ordinary Human form has no racial abilities. Equipped trinkets still work.

## Elemental forms

Your size and stats stay the same. A Fire Human resists 20% of Fire damage without gaining Fire Immunity or Fire Breath.

### Resistances

These resistances come from the form itself. The matching [elemental ability](Ability-Elemental-Protection) is available in the configuration but off by default. Neutral has no racial damage modifiers.

| Form | Matching resistance | Other resistances | Weakness |
| --- | --- | --- | --- |
| [Air](Air-Forms) | 20% | None | None |
| [Dark](Dark-Forms) | 20% | None | None |
| [Earth](Earth-Forms) | 20% | None | None |
| [Fire](Fire-Forms) | 20% | None | None |
| [Ice](Ice-Forms) | 20% | None | None |
| [Light](Light-Forms) | 20% | None | None |
| [Lightning](Lightning-Forms) | 20% | None | None |
| [Poison](Poison-Forms) | 20% | None | None |
| [Void](Void-Forms) | 20% | None | None |
| [Water](Water-Forms) | 20% | None | None |
| [Wood](Wood-Forms) | 20% | Water 20% | Fire 10% |

See [Damage and Resistance](Elements) for mixed damage and equipment bonuses.

## How to change form

Take off your transformation ring and let any race potion expire. If a consumable changed your race, use [Restoration Serum](Transformation-Consumables#restoration-serum) to return to your original race. That is usually Human, unless you started as another race.

For an elemental form, use the [Race Selection Menu](Elemental-Forms) if your server allows it.

## Configuration

**Race registry ID:** `xat:human`

Open `config/trinkets/races/human.cfg` and look under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

## Mod compatibility

- **[Distinct Damage Descriptions](Mod-Compatibility):** When its compatibility setting is active, typed defenses replace the resistance table above. Excess resistance no longer heals you.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
