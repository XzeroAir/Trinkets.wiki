# Ender Royalty

[Home](Home) / [Abilities](Abilities)

**Provided by:** [Ender Queen's Crown](Ender-Queens-Crown)

Nearby Endermen can follow you and fight for you. The crown blocks Enderman teleportation by default. When a mob or player hits you, the crown checks separately for a block and a summoned Enderman. Each has a 10% chance by default.

Use **Ender Crown: Teleport** to teleport to a random nearby position. The base cost is 50% of maximum MP. Right-click the crown in your hand to toggle automatic teleportation. It costs 25% of maximum MP before Magic Affinity and only triggers on indirect damage. It does not trigger against bosses or while you are blocking. [Opening your Ender Chest](Ability-Ender-Chest) uses a separate key.

## Mod compatibility

- **[Lycanites Mobs](https://www.curseforge.com/minecraft/mc-mods/lycanites-mobs):** Some Lycanites mobs split a single ranged attack into two hits: one deals piercing damage and the other deals normal damage. With the Split Attacks mixin enabled, one successful block by Ender Royalty stops both parts of a supported attack. Each projectile or pulse from a beam or wall still counts as a separate attack. Blocking the damage may not prevent other projectile effects.

  **Experimental Mixins > Lycanites Split Attacks** is enabled by default.

## Configuration

- **Teleportation:** Set separate costs for manual and automatic teleportation. Defaults: 50% and 25% of maximum MP before Magic Affinity. You can also change the chance to teleport on eligible indirect hits.
- **Defense:** Set the chance to ignore a hit. Water damage has its own switch and is off by default.
- **Endermen:** Set the chance to summon one when hit. Choose whether Endermen can teleport, follow you or retaliate.
- **Drops:** Allow item drops and experience independently.
- **Storage:** Configure [Open Ender Chest](Ability-Ender-Chest) separately.

**File** under [`config/trinkets/`](Configuration): `items/ender_crown.cfg`.

---

[All abilities](Abilities) · [General abilities](Abilities#general-abilities) · [Controls](Controls)