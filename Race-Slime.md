# Slime

[Home](Home) / [Races](Races)

Slimes are living masses of jelly with soft, springy bodies. The Slimes you meet in a swamp are cubes, but a Slime player has a translucent body with arms and legs. You’ll see smaller, cube-shaped Slimes bouncing along beside you when you summon companions.

In Survival you shrink as you take damage and grow back as you heal. At 10% health or less you’re a quarter of your full size.

You can bounce down a ravine without taking fall damage or bring companions into a fight. Each summon costs some of your own health, so calling for help also makes you smaller. An elemental Slime with extra resistance to its own element can heal from matching damage and grow back.

[Default stats](#default-stats) · [Abilities](#abilities) · [Elemental forms](#elemental-forms) · [Resistances](#resistances) · [Change form](#how-to-change-form) · [Mod compatibility](#mod-compatibility)

## Default stats

| Stat | Value |
| --- | --- |
| Height and width | 100% |
| Maximum MP | 100 |
| Magic Affinity | 2 |
| Knockback resistance | +20% |

These values apply to all Slime forms at full health before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Abilities

- [Bouncy](Ability-Bouncy) prevents fall damage. Hold Sneak as you land to stop the bounce.
- [Summon Slime](Ability-Summon-Slime) costs 25% of your maximum health per companion. Press **Race: Active** to summon up to three, one at a time. Hold **Trinkets: Aux Key** and press **Race: Active** to dismiss them.

Companions grow by getting kills. Feed them Slimeballs to heal them. They keep their growth and remaining health when you dismiss and summon them again.

## Elemental forms

All forms keep the same stats, Bouncy and Summon Slime. A Fire Slime resists Fire but takes double damage from Ice.

Each elemental Slime starts with 100% resistance to its own element through its damage rules. That stops matching damage. Only resistance **above 100%** restores health, based on damage after armor by default. A [Wood Slime](Wood-Forms) can also heal from Water damage if its Water resistance exceeds 100%. A Neutral Slime has no elemental healing.

### Resistances

“Other” covers all non-Void elements except your own element and your listed weakness. A 100% weakness doubles damage of that type.

Only Void Slimes resist Void damage. Air Slimes take double Void damage, and all other forms take normal Void damage. **Void Slimes have no elemental weakness.**

| Form | Matching resistance | Weakness | Other | Magic | Neutral damage |
| --- | --- | --- | --- | --- | --- |
| Neutral | None | None | 15% | 15% | 20% |
| [Air](Air-Forms) | 100% | Void 100% | 15% | 15% | 20% |
| [Dark](Dark-Forms) | 100% | Light 100% | 15% | 15% | 20% |
| [Earth](Earth-Forms) | 100% | Water 100% | 15% | 15% | 20% |
| [Fire](Fire-Forms) | 100% | Ice 100% | 15% | 15% | 20% |
| [Ice](Ice-Forms) | 100% | Fire 100% | 15% | 15% | 20% |
| [Light](Light-Forms) | 100% | Dark 100% | 15% | 15% | 20% |
| [Lightning](Lightning-Forms) | 100% | Earth 100% | 15% | 15% | 20% |
| [Poison](Poison-Forms) | 100% | Water 100% | 15% | 15% | 20% |
| [Void](Void-Forms) | 100% | None | 15% | 15% | 20% |
| [Water](Water-Forms) | 100% | Lightning 100% | 15% | 15% | 20% |
| [Wood](Wood-Forms) | 100% | Fire 100% | 15% | 15% | 20% |

See [Damage and Resistance](Elements) for mixed damage and equipment bonuses.

## How to change form

- While equipped: [Ring of the Slimes](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-slimes)
- Temporary: [Slime potion](Potions#temporary-transformations)
- Lasting: [Slime Jelly](Transformation-Consumables) · [Recipe](Transformation-Consumables#slime-jelly)

For an elemental form, use the [Race Selection Menu](Elemental-Forms) if your server allows it.

## Configuration

**Race registry ID:** `xat:slime`

Open `config/trinkets/races/slime.cfg` and look under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

## Mod compatibility

- **[Distinct Damage Descriptions](https://www.curseforge.com/minecraft/mc-mods/distinct-damage-descriptions):** With [DDD compatibility](Mod-Compatibility) enabled, resistance above 100% no longer heals an elemental Slime. It still protects you from matching damage.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
