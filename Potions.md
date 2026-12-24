# Potions

[Home](Home) / [Items](Items)

[Recovery](#recovery) · [Transformations](#temporary-transformations) · [Resistance](#resistance) · [Brewing ingredients and IDs](#brewing) · [Effects and durations](Potion-Effects)

## Recovery

| Potion | Health and MP restored |
| --- | --- |
| Sparkling | 25% of each maximum |
| Glittering | 50% of each maximum |
| Glowing | 100% of each maximum |

## Temporary transformations

A standard Slime potion lasts 1 minute. A standard Human potion lasts 3 minutes. A race potion overrides a ring or lasting transformation until it wears off. A Human potion is useful if you need Human size for a short time without giving up another form.

[Human](Race-Human), [Dragon](Race-Dragon), [Dwarf](Race-Dwarf), [Elf](Race-Elf), [Faelis](Race-Faelis), [Fairy](Race-Fairy), [Goblin](Race-Goblin), [Slime](Race-Slime), [Taurus](Race-Taurus), [Titan](Race-Titan)

Dragon potions also come in Fire, Ice and Lightning versions. For a change that lasts after a potion wears off, see [Transformation Rings](Transformation-Rings) or [Transformation Consumables](Transformation-Consumables).

## Resistance

Ice Resistance and Lightning Resistance protect against their matching [damage types](Elements). They do not give the other abilities of an Ice or Lightning Dragon.

[Mana Suppression and Mana Drain](Mana) are effects, not craftable potions.

## Brewing

Read each row from left to right. For example, brew a Glowing Potion first, add Dragon's Breath, then use Packed Ice to turn the Dragon potion into an Ice Dragon potion. Sparkling also accepts a Mundane or Thick Potion as its base.

| Start with | Add | Result | Potion ID |
| --- | --- | --- | --- |
| Awkward | Glowing Powder | Sparkling | `xat:sparkling` |
| Sparkling | Glowing Ingot | Glittering | `xat:glittering` |
| Glittering | Glowing Gem | Glowing | `xat:glowing` |
| Glowing | Snow Block | Ice Resistance | `xat:ice_resistance` |
| Glowing | Spark Powder | Lightning Resistance | `xat:lightning_resistance` |
| Sparkling | Apple | Normie | `xat:human` |
| Sparkling | Leather | Goblin | `xat:goblin` |
| Sparkling | Slimeball | Slime | `xat:slime` |
| Glittering | Block of Iron | Dwarf | `xat:dwarf` |
| Glittering | Oak Leaves | Elf | `xat:elf` |
| Glittering | Faelis Claw | Faelis | `xat:faelis` |
| Glittering | Milk Bucket | Taurus | `xat:taurus` |
| Glowing | Ghast Tear | Fairy | `xat:fairy` |
| Glowing | Golden Apple | Titan | `xat:titan` |
| Glowing | Dragon's Breath | Dragon | `xat:dragon` |
| Dragon | Magma Block | Fire Dragon | `xat:dragon_fire` |
| Dragon | Packed Ice | Ice Dragon | `xat:dragon_ice` |
| Dragon | Spark Powder | Lightning Dragon | `xat:dragon_lightning` |

Add redstone to a timed potion to extend it. Instant recovery potions have no extended version. See [Potion Effects and IDs](Potion-Effects) for durations and commands.

**Configuration:** `config/trinkets/Trinkets_And_Baubles.cfg` under **Server Settings > Potion Configuration**. Race potions have a separate registry switch. A pack may change ingredients and durations.

## Mod compatibility

- **[Simple Difficulty](https://www.curseforge.com/minecraft/mc-mods/simpledifficulty) and [Tough As Nails](https://www.curseforge.com/minecraft/mc-mods/tough-as-nails):** With thirst recovery enabled, Sparkling restores 5 thirst points, Glittering restores 10 and Glowing restores 20.

## Gallery

| Sparkling | Glittering | Glowing |
| :---: | :---: | :---: |
| ![Sparkling](icons/potion_sparkling.png) | ![Glittering](icons/potion_glittering.png) | ![Glowing](icons/potion_glowing.png) |

| Ice Resistance | Lightning Resistance |
| :---: | :---: |
| ![Ice Resistance](icons/potion_ice_resistance.png) | ![Lightning Resistance](icons/potion_lightning_resistance.png) |

| Normie | Goblin | Slime |
| :---: | :---: | :---: |
| ![Normie](icons/potion_human.png) | ![Goblin](icons/potion_goblin.png) | ![Slime](icons/potion_slime.png) |

| Dwarf | Elf | Faelis |
| :---: | :---: | :---: |
| ![Dwarf](icons/potion_dwarf.png) | ![Elf](icons/potion_elf.png) | ![Faelis](icons/potion_faelis.png) |

| Taurus | Fairy | Titan |
| :---: | :---: | :---: |
| ![Taurus](icons/potion_taurus.png) | ![Fairy](icons/potion_fairy.png) | ![Titan](icons/potion_titan.png) |

| Dragon | Fire Dragon | Ice Dragon | Lightning Dragon |
| :---: | :---: | :---: | :---: |
| ![Dragon](icons/potion_dragon.png) | ![Fire Dragon](icons/potion_dragon_fire.png) | ![Ice Dragon](icons/potion_dragon_ice.png) | ![Lightning Dragon](icons/potion_dragon_lightning.png) |

---

[Home](Home) / [Items](Items)
