# Potion Effects and IDs

[Home](Home) / [Potions](Potions)

[Effects without a brewed potion](#effects-without-a-brewed-potion) · [Brewed effects](#brewed-effects)

Use the effect ID for `/effect` or a rule that checks an active effect. A bottle is an item (`minecraft:potion`) with a potion type in its `Potion` tag.

- Apply Ice Resistance for 60 seconds: `/effect @p xat:ice_resistance 60 0`
- Give an extended Ice Resistance potion: `/give @p minecraft:potion 1 0 {Potion:"xat:extended_ice_resistance"}`

The extended bottle applies the same effect for longer. Do not use the `extended_` prefix with `/effect`.

## Effects without a brewed potion

| Effect | ID | What it does |
| --- | --- | --- |
| Bleed | `xat:bleed` | Deals half a health point per second per level. See [Vicious Strike](Ability-Vicious-Strike). |
| Paralysis | `xat:paralysis` | Stops horizontal and upward movement. You can still fall. |
| Invigorated | `xat:invigorated` | Marks the milk bonus for [Faelis](Race-Faelis). |
| Mana Suppression | `xat:mana_suppression` | Reduces [mana regeneration](Mana) by 25% per level. |
| Mana Drain | `xat:mana_drain` | Removes 2 MP per second per level. |

## Brewed effects

The effect and regular bottle use the same ID. Sparkling, Glittering and Glowing restore 25%, 50% and 100% of maximum health and MP respectively. Ice and Lightning Resistance protect against their matching damage types. The remaining potions temporarily change your race. Normie is the Human form.

| Effect | Effect and regular potion ID | Extended bottle ID | Regular / extended |
| --- | --- | --- | --- |
| Sparkling | `xat:sparkling` | None | Instant |
| Glittering | `xat:glittering` | None | Instant |
| Glowing | `xat:glowing` | None | Instant |
| Ice Resistance | `xat:ice_resistance` | `xat:extended_ice_resistance` | 3:00 / 8:00 |
| Lightning Resistance | `xat:lightning_resistance` | `xat:extended_lightning_resistance` | 3:00 / 8:00 |
| Normie | `xat:human` | `xat:extended_human` | 3:00 / 9:00 |
| Goblin | `xat:goblin` | `xat:extended_goblin` | 1:00 / 3:00 |
| Slime | `xat:slime` | `xat:extended_slime` | 1:00 / 3:00 |
| Dwarf | `xat:dwarf` | `xat:extended_dwarf` | 1:00 / 3:00 |
| Elf | `xat:elf` | `xat:extended_elf` | 1:00 / 3:00 |
| Faelis | `xat:faelis` | `xat:extended_faelis` | 1:00 / 3:00 |
| Taurus | `xat:taurus` | `xat:extended_taurus` | 1:00 / 3:00 |
| Fairy | `xat:fairy` | `xat:extended_fairy` | 1:00 / 3:00 |
| Titan | `xat:titan` | `xat:extended_titan` | 1:00 / 3:00 |
| Dragon | `xat:dragon` | `xat:extended_dragon` | 1:00 / 3:00 |
| Fire Dragon | `xat:dragon_fire` | `xat:extended_dragon_fire` | 1:00 / 3:00 |
| Ice Dragon | `xat:dragon_ice` | `xat:extended_dragon_ice` | 1:00 / 3:00 |
| Lightning Dragon | `xat:dragon_lightning` | `xat:extended_dragon_lightning` | 1:00 / 3:00 |

Times are in minutes and seconds. See [brewing ingredients](Potions#brewing), [elemental forms](Elemental-Forms) and [potion protection rules](Elements).

---

[Home](Home) / [Potions](Potions)
