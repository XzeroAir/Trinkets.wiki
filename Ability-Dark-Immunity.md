# Dark Immunity

[Home](Home) / [Abilities](Abilities)

**Provided by:** [Wither Ring](Wither-Ring)

Dark Dragons and Dark Slimes start with 100% Dark resistance from their damage rules, not this ability. Only the Slime can heal from extra resistance above 100%. A weakness can lower that total.

On the [Wither Ring](Wither-Ring), this ability appears as **Dark Conversion**. It converts incoming Dark damage into healing before resistance or weakness is applied. Wither damage counts as Dark. An ordinary unarmed zombie attack counts as Melee and Blunt instead.

See [Dark Forms](Dark-Forms) for the resistance of each race without equipment.

## Mod compatibility

- **[Distinct Damage Descriptions](https://www.curseforge.com/minecraft/mc-mods/distinct-damage-descriptions):** When [DDD compatibility](Mod-Compatibility) is enabled, Dark damage protection replaces healing from conversion or excess resistance.

## Configuration

Open **Elements > Dark > Abilities > Dark Immunity** in the race file. For equipment, edit the item file instead.

- **Protection Mode:** Choose resistance, immunity or a [healing mode](Ability-Elemental-Protection#configuration).
- **Resistance Percentage:** The ability defaults to 100% resistance. The Wither Ring uses 100% conversion instead.
- **Overheal Basis:** For healing from excess resistance, choose whether armor reduces the healing.
- **Damage Types:** Use **Elements > Dark > Damage Types** for the form’s separate [damage rules](Elements).

**Files** under [`config/trinkets/`](Configuration): `items/wither_ring.cfg`, `races/<race>.cfg`.

---

[All abilities](Abilities) · [Elemental immunities](Abilities#elemental-immunities)