# Safe Guard

[Home](Home) / [Abilities](Abilities)

**Provided by:** [Shield of Honor](Shield-of-Honor)

Grants Resistance and reduces explosion damage by 75%. Hits of at least 1 damage count toward a block. The fourth qualifying hit is blocked and the count starts over.

## Mod compatibility

- **[Lycanites Mobs](https://www.curseforge.com/minecraft/mc-mods/lycanites-mobs):** Some Lycanites mobs split a single ranged attack into two hits: one deals piercing damage and the other deals normal damage. With the Split Attacks mixin enabled, one successful block by Safe Guard stops both parts of a supported attack. Each projectile or pulse from a beam or wall still counts as a separate attack. Blocking the damage may not prevent other projectile effects.

  **Experimental Mixins > Lycanites Split Attacks** is enabled by default.

## Configuration

- **Hit counter:** The default is 3 hits before the shield blocks the next qualifying hit.
- **Damage thresholds:** Set the minimum damage to advance the counter and the minimum to trigger a block separately. Both default to 1.
- **Explosions:** The default multiplier of `0.25` leaves a quarter of the damage.
- **Defensive effect:** Choose the effect and level. Resistance is the default.
- **Stacking:** Choose whether effects can stack and set the limit.
- **Client sound:** Adjust volume and pitch without changing protection.

**File** under [`config/trinkets/`](Configuration): `items/damage_shield.cfg`.

---

[All abilities](Abilities) · [General abilities](Abilities#general-abilities)