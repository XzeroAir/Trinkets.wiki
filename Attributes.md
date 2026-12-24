# Attributes and IDs

[Home](Home) / [Configuration](Configuration)

[Mana and movement](#mana-and-movement) · [Common Minecraft and Forge attributes](#common-minecraft-and-forge-attributes) · [Resistance IDs](#resistance-ids)

Use these names in attribute rules. Keep the capitalization and dots. `xat.entityMagic.maxMana` changes maximum MP, while `xat:mana_crystal` identifies an item.

## Mana and movement

| Attribute ID | Base | What it changes |
| --- | --- | --- |
| `xat.entityMagic.maxMana` | 100 | How much MP you can store |
| `xat.entityMagic.affinity` | 1 | How much you pay for abilities that use Magic Affinity |
| `xat.entityMagic.regen` | 1 | Mana recovered over time |
| `xat.entityMagic.regen.cooldown` | 1 | Recovery delay after spending MP |
| `xat.jump` | 1 | Jump strength |
| `xat.stepheight` | 0.6 | How high you can step without jumping |
| `xat.flyspeed` | 0.05 | Flying speed |

These are starting values, not bonuses from being Human. Compare [race stats](Races) before adding equipment. For example, a Dragon normally adds 100 maximum MP and 1 Magic Affinity. See [Mana](Mana) for the effect on casting costs.

## Common Minecraft and Forge attributes

| ID | What it changes |
| --- | --- |
| `generic.maxHealth` | Maximum health, in health points (two per heart) |
| `generic.attackDamage` | Attack damage |
| `generic.attackSpeed` | How quickly attacks recharge |
| `generic.movementSpeed` | Movement speed |
| `generic.luck` | Luck for loot tables that use it |
| `generic.reachDistance` | Block interaction reach |
| `forge.swimSpeed` | Swimming speed |
| `generic.armor` | Armor points |
| `generic.armorToughness` | How well armor holds up against large hits |
| `generic.knockbackResistance` | Resistance to knockback |

## Resistance IDs

Use the full attribute ID in an attribute rule. In a damage rule, use the category instead. For example, a flat `0.25` on `xat.resistance.fire` adds 25% Fire resistance. A damage rule expresses that percentage as `25`.

| Category | ID | Category | ID |
| --- | --- | --- | --- |
| Fire | `xat.resistance.fire` | Melee | `xat.resistance.melee` |
| Ice | `xat.resistance.ice` | Magic | `xat.resistance.magic` |
| Lightning | `xat.resistance.lightning` | Projectile | `xat.resistance.projectile` |
| Light | `xat.resistance.light` | Explosion | `xat.resistance.explosion` |
| Dark | `xat.resistance.dark` | Indirect | `xat.resistance.indirect` |
| Water | `xat.resistance.water` | Absolute | `xat.resistance.absolute` |
| Earth | `xat.resistance.earth` | Unblockable | `xat.resistance.unblockable` |
| Air | `xat.resistance.air` | CreativePlayer | `xat.resistance.creativeplayer` |
| Poison | `xat.resistance.poison` | Bleed | `xat.resistance.bleed` |
| Void | `xat.resistance.void` | Slashing | `xat.resistance.slashing` |
| Wood | `xat.resistance.wood` | Blunt | `xat.resistance.blunt` |
| Neutral | `xat.resistance.neutral` | Piercing | `xat.resistance.piercing` |

A resistance attribute does not by itself enable healing or remove a status effect. See [Damage and Resistance](Elements) for the difference.

[Damage Rule Builder](https://xzeroair.github.io/trinkets/damage-rule-builder/) | [Config Converter](https://xzeroair.github.io/trinkets/config-converter/) | [All tools](https://xzeroair.github.io/trinkets/)

---

[Home](Home) / [Configuration](Configuration)
