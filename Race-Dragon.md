# Dragon

[Home](Home) / [Races](Races)

Dragons appear in countless stories, from the great serpents of river legends to the winged beasts that guard mountains of gold. In Trinkets and Baubles, a Dragon stands a little taller than a Human, with horns and a pair of broad wings. Even the old fondness for treasure survives in Greedy Eyes.

You can take off from a standstill, glide between peaks and fight from the air. Flight and breath attacks draw on the same mana pool. If you spend it all getting to a fight, you may have to land before you can attack. Underground, Night Vision helps you see the cave and Greedy Eyes points you toward ore still hidden behind the walls.

Your element changes how you fight. An Ice Dragon can slow a group and cross water on foot. A Lightning Dragon can weaken nearby enemies with a stream of shots or charge a single bolt. A Light Dragon lines up several targets for one piercing shot. Only Neutral, Fire, Ice, Lightning and Light Dragons have a breath attack.

[Default stats](#default-stats) · [Abilities](#abilities) · [Elemental forms](#elemental-forms) · [Resistances](#resistances) · [Change form](#how-to-become-a-dragon) · [Mod compatibility](#mod-compatibility)

## Default stats

| Stat | Value |
| --- | --- |
| Height and width | 120% |
| Maximum MP | 200 |
| Magic Affinity | 2 |
| Maximum health | +25% (12.5 hearts) |
| Attack damage | +50% |
| Flight speed | -40% |
| Armor toughness | +50% |

These values apply to all Dragon forms before equipment, [gender modifiers](Elixirs) and other effects. See [Mana and Magic Affinity](Mana) for casting costs.

## Abilities

- [Flying](Ability-Flight) and [Elytra Flight](Ability-Elytra-Style-Gliding) require visible wings. Double-tap Jump to fly or press Jump while falling to glide. At the default affinity, flying costs 5 MP per second.
- [Night Vision](Ability-Night-Vision) lets you see in darkness. Toggle it with **Dragons Eye: Night Vision**.
- [Greedy Eyes](Ability-Greedy-Eyes) marks the nearest matching block with particles. Use **Dragons Eye: Cycle** to choose what to look for.

Hold **Race: Active** to use your breath attack. Light Breath charges a shot instead of firing continuously.

| Form | Attacks and other abilities |
| --- | --- |
| Neutral | [Dragon Breath](Ability-Dragon-Breath). Fire Immunity is off by default for this form. |
| Fire | [Fire Breath](Ability-Fire-Breath) deals Fire damage. |
| Ice | [Ice Breath](Ability-Ice-Breath) slows enemies. [Frost Walker](Ability-Frost-Walker) freezes a path across water. |
| Lightning | [Lightning Breath](Ability-Lightning-Breath) inflicts Slowness and Weakness. Hold **Arcing Orb: Lightning Bolt** to charge [Lightning Affinity](Ability-Lightning-Bolt). |
| Light | [Light Breath](Ability-Light-Breath) passes through targets and loses energy as it travels. |
| Air, Dark, Earth, Poison, Void, Water, Wood | No breath attack. You keep flight, gliding, Night Vision and Greedy Eyes. |

## Elemental forms

Every Dragon keeps the same health, attack damage, armor toughness and flight speed. Your element determines which breath attacks, extra abilities and protections you get.

### Resistances

Fire, Ice and Lightning Dragons gain 100% resistance from their matching ability. Other elemental Dragons have the same protection through damage rules, without a potion effect. A weakness can reduce that protection. Extra resistance does not normally heal a Dragon. The exception is a [Wood Dragon](Wood-Forms): only Water resistance above 100% can heal it from Water damage. Neutral Dragons have no built-in elemental resistance.

| Form | Matching resistance | Other resistances | Weakness | Ability |
| --- | --- | --- | --- | --- |
| [Air](Air-Forms) | 100% | None | Void 50% | None |
| [Dark](Dark-Forms) | 100% | None | Light 50% | None |
| [Earth](Earth-Forms) | 100% | None | Water 50% | None |
| [Fire](Fire-Forms) | 100% | None | Ice 50% | [Fire Immunity](Ability-Fire-Immunity) |
| [Ice](Ice-Forms) | 100% | None | Fire 50% | [Ice Immunity](Ability-Ice-Immunity) |
| [Light](Light-Forms) | 100% | None | Dark 50% | None |
| [Lightning](Lightning-Forms) | 100% | None | Earth 50% | [Lightning Immunity](Ability-Lightning-Immunity) |
| [Poison](Poison-Forms) | 100% | None | Water 50% | None |
| [Void](Void-Forms) | 100% | None | None | None |
| [Water](Water-Forms) | 100% | None | Lightning 50% | None |
| [Wood](Wood-Forms) | 100% | Water 15% | Fire 50% | None |

See [Damage and Resistance](Elements) for mixed damage and equipment bonuses.

## How to become a Dragon

- While equipped: [Ring of the Dragons](Transformation-Rings) · [Recipe](Transformation-Rings#ring-of-the-dragons)
- Temporary: [Dragon potion](Potions#temporary-transformations)
- Lasting: [Dragon Gem](Transformation-Consumables) · [Recipe](Transformation-Consumables#dragon-gem)

The ring, potion and gem also come in Fire, Ice and Lightning versions.

For other elements, use the [Race Selection Menu](Elemental-Forms) if your server allows it. The menu is off by default, and the server must also allow Dragon in the race list.

## Configuration

**Race registry ID:** `xat:dragon`

Open `config/trinkets/races/dragon.cfg` and look under **Elements**. Each form has its own [attributes](Attributes), [effects](Potion-Effects) and damage rules.

## Mod compatibility

- **[Simple Difficulty](https://www.curseforge.com/minecraft/mc-mods/simpledifficulty) and [Tough As Nails](https://www.curseforge.com/minecraft/mc-mods/tough-as-nails):** The Fire form grants [Heat Immunity](Ability-Heat-Immunity) against hyperthermia. The Ice form grants [Cold Immunity](Ability-Cold-Immunity) against hypothermia.
- **[Lycanites Mobs](https://www.curseforge.com/minecraft/mc-mods/lycanites-mobs):** The Fire form removes Smouldering. The Lightning form removes Paralysis.
- **[Ice and Fire: RLCraft Edition](https://www.curseforge.com/minecraft/mc-mods/iceandfire-rlcraft):** The Lightning form removes Paralysis.
- **[Enhanced Visuals](https://www.curseforge.com/minecraft/mc-mods/enhancedvisuals):** [Gritless Vision](Ability-Gritless-Vision) hides on-screen fire and smoke. It is off by default.

- **[Distinct Damage Descriptions](Mod-Compatibility):** When its compatibility setting is active, typed defenses replace the resistance table above. Excess resistance no longer heals you.

---

[All races](Races) · [Changing race](Changing-Race) · [Elemental forms](Elemental-Forms)
