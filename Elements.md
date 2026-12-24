# Damage and Resistance

[Home](Home)

[Reading your protection](#reading-your-protection) · [Where to change the rules](#where-to-change-the-rules)

[Damage Rule Builder](https://xzeroair.github.io/trinkets/damage-rule-builder/) | [Config Converter](https://xzeroair.github.io/trinkets/config-converter/) | [All tools](https://xzeroair.github.io/trinkets/)

An attack can count as more than one damage type. An iron sword deals Melee and Slashing damage, while a wooden sword deals Melee and Blunt damage. A spider bite counts as Piercing, a guardian beam as Light and the Ender Dragon's breath cloud as Dark and Void.

## Reading your protection

Your race, abilities and equipment contribute to the same resistance total. A 100% resistance and a 25% weakness to the same type leave 75% resistance. The Elements tab shows your current protection. Race selection shows the form without your equipment.

- **Resistance** reduces matching damage. At 100% it blocks that damage unless a weakness lowers the total.
- **Immunity** blocks matching damage independently of the resistance total.
- **Healing from resistance** requires a rule or ability that allows it. A [Wood Slime](Race-Slime) has a damage rule that gives it 100% Wood resistance and allows healing. Only extra resistance above that threshold heals it. All [Wood forms](Wood-Forms) can also heal from Water damage, but only from the part of their total Water resistance above 100%. Healing uses damage after armor by default.
- **Conversion** turns matching damage into healing directly. The [Wither Ring](Wither-Ring) uses this for Dark damage.

An ability can have "Immunity" in its name but grant resistance. Read the protection tooltip for the amount and whether healing is enabled. Blocking damage does not automatically prevent a potion effect.

See [Elemental Forms](Elemental-Forms) for racial protection and [Mod Compatibility](Mod-Compatibility) for [Distinct Damage Descriptions](https://www.curseforge.com/minecraft/mc-mods/distinct-damage-descriptions).

## Where to change the rules

Open `config/trinkets/Trinkets_And_Baubles.cfg` and look under **Server Settings > Damage Properties**.

| To change | Look under |
| --- | --- |
| How a hit is classified | Damage Sources and Custom Labels |
| Damage from held weapons, ammunition or accessories | Weapons, Projectiles or Accessory Attacks |
| Protection from equipment | Armor or Accessory Defenses |
| Which effects count as a particular type, or which effects are blocked | Potion Labels or Potion Protection |
| Which elements belong to a mob | Entity Elements |

For a specific race or trinket, open its own file instead. For example, a Fire Fairy's weakness to Ice is under **Elements > Fire > Damage Types** in `config/trinkets/races/fairy.cfg`. The Fire Dragon's Eye has separate ability settings in `config/trinkets/items/dragon_eye.cfg`. Changing one does not change the other.

Use the [Damage Rule Builder](https://xzeroair.github.io/trinkets/damage-rule-builder/) to write an entry, then copy it to the appropriate list. Back up the file first. See [testing a rule](Config-Format-and-Damage-Rules), [attribute IDs](Attributes) and [potion effect IDs](Potion-Effects).

---

[Home](Home)
