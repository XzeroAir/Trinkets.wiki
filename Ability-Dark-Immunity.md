# Dark Immunity

[Home](Home) / [Abilities](Abilities)

**Provided by:** [Dark Forms](Dark-Forms), [Wither Ring](Wither-Ring)

Most Dark forms grant 200% Dark resistance and allow excess resistance to heal you. The Wither Ring converts 100% of incoming Dark damage into healing by default. Wither damage counts as Dark. You do not need extra resistance for the ring to work.

Dark racial forms other than Slime use 200% Dark resistance with healing from excess resistance instead.

A Dark Slime has a 100% protection ability and a separate racial rule that allows healing above 100%. Check your total in Elements. A weakness can also bring your resistance back below the healing threshold.

## Mod compatibility

- **[Distinct Damage Descriptions](https://www.curseforge.com/minecraft/mc-mods/distinct-damage-descriptions):** When [DDD compatibility](Mod-Compatibility) is enabled, Dark damage protection replaces healing from conversion or excess resistance.

## Configuration

Open **Elements > Dark > Abilities > Dark Immunity** in the race file. For equipment, edit the item file instead.

- **Protection Mode:** Choose resistance, immunity or a [healing mode](Ability-Elemental-Protection#configuration).
- **Resistance Percentage:** Most Dark forms grant 200% resistance with excess healing. The Wither Ring uses 100% conversion instead.
- **Overheal Basis:** For healing from excess resistance, choose whether armor reduces the healing.
- **Damage Types:** Use **Elements > Dark > Damage Types** for the form’s separate [damage rules](Elements).

**Files** under [`config/trinkets/`](Configuration): `items/wither_ring.cfg`, `races/<race>.cfg`.

---

[All abilities](Abilities) · [Elemental immunities](Abilities#elemental-immunities)