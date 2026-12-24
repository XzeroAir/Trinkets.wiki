# Titan

[Home](Home) / [Races](Races)

The Titans of Greek myth belonged to an older generation of gods who ruled before the Olympians. In Trinkets and Baubles, the name belongs to a race of towering giants. A Titan is twice as tall and twice as wide as a Human. You still need more room than an ordinary doorway provides.

Transform outdoors, where there’s room to stand and swing. A Titan can reach twice as far, step up 1.6 blocks without jumping and strike several enemies at once, but takes longer to swing again.

Your size matters outside combat too. You can clear several blocks with one mining swing, trample crops by walking over them and sink in deep water. Sneaking gives you finer control when you’re building or crossing a farm.

[Default stats](#default-stats) · [Abilities](#abilities) · [Elemental forms](#elemental-forms) · [Resistances](#resistances) · [Change form](#how-to-change-form) · [Mod compatibility](#mod-compatibility)

## Default stats

| Stat | Value |
| --- | --- |
| Height and width | 200% |
| Maximum MP | 75 |
| Magic Affinity | 0.5 |
| Maximum health | +200% (30 hearts) |
| Attack speed | -50% |
| Attack damage | +50% |
| Knockback resistance | +1 |
| Jump strength | +75% |
| Step height | +1.0 (1.6 blocks total) |
| Reach | +100% |

These values apply to all Titan forms before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

In 0.33.4, Titans were three times as tall and three times as wide as Humans. The 0.34 defaults reduce both dimensions from 300% to 200%, keeping the same proportions. Step height drops from 2 blocks to 1.6 blocks. An existing race config can still use the old size and step height.

## Abilities

- [Heavy](Ability-Heavy) makes you sink in deep water and weighs down boats. The [Stone of the Sea](Stone-of-the-Sea) counters both effects through [Skilled Swimmer](Ability-Skilled-Swimmer). It doesn’t prevent trampling.
- [Large Hands](Ability-Large-Hands) lets you mine several blocks at once and hit nearby targets with a melee attack. Hold **Sneak** to mine a single block or cross farmland without trampling it.

## Elemental forms

Every Titan keeps 30 hearts, double reach, the same jump and step height, and the same slower, stronger attacks. Heavy and Large Hands work in every form.

### Resistances

These resistances come from the form itself. The matching [elemental ability](Ability-Elemental-Protection) is available in the configuration but off by default. Neutral has no racial damage modifiers.

| Form | Matching resistance | Other resistances | Weakness |
| --- | --- | --- | --- |
| [Air](Air-Forms) | 80% | None | Void 40% |
| [Dark](Dark-Forms) | 80% | None | Light 40% |
| [Earth](Earth-Forms) | 80% | None | Water 40% |
| [Fire](Fire-Forms) | 80% | None | Ice 40% |
| [Ice](Ice-Forms) | 80% | None | Fire 40% |
| [Light](Light-Forms) | 80% | None | Dark 40% |
| [Lightning](Lightning-Forms) | 80% | None | Earth 40% |
| [Poison](Poison-Forms) | 80% | None | Water 40% |
| [Void](Void-Forms) | 80% | None | None |
| [Water](Water-Forms) | 80% | None | Lightning 40% |
| [Wood](Wood-Forms) | 80% | Water 80% | Fire 40% |

See [Damage and Resistance](Elements) for mixed damage and equipment bonuses.

## How to change form

- While equipped: [Ring of the Titans](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-titans)
- Temporary: [Titan potion](Potions#temporary-transformations)
- Lasting: [Titan's Spirit](Transformation-Consumables) · [Recipe](Transformation-Consumables#titans-spirit)

For an elemental form, use the [Race Selection Menu](Elemental-Forms) if your server allows it.

## Configuration

**Race registry ID:** `xat:titan`

Open `config/trinkets/races/titan.cfg` and look under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

To use the new defaults with an existing config, back up the file first. Reset both height and width, then reset the **Attributes** lists for Neutral and all 11 elemental forms to adopt the new step height.

## Mod compatibility

- **[Spartan Weaponry](https://www.curseforge.com/minecraft/mc-mods/spartan-weaponry):** All Titans gain +5% attack damage while holding a wooden, stone, iron, gold or diamond greatsword in their main hand.

- **[Distinct Damage Descriptions](Mod-Compatibility):** When its compatibility setting is active, typed defenses replace the resistance table above. Excess resistance no longer heals you.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
