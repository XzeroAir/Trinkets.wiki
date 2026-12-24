# Dark Affinity

[Home](Home) / [Abilities](Abilities)

**Provided by:** [Wither Ring](Wither-Ring)

Attacks have a 1 in 5 chance to inflict Wither for 2 seconds. Hit a Withered target to recover up to 2 health points (one heart) once per second. If the hit deals less than 2 damage, you only recover the damage dealt.

This is separate from the healing you can receive when you take Dark damage with [Dark Conversion](Ability-Dark-Immunity).

## Configuration

- **Wither:** The default chance of `5` means 1 in 5 against a target without Wither. Set it to `0` to disable the effect. The default duration is 40 ticks.
- **Healing limit:** Normally you recover at most 2 health points per eligible hit, never more than the damage dealt.
- **True leech:** Enable this to heal for the damage dealt instead of applying the healing limit.

**File** under [`config/trinkets/`](Configuration): `items/wither_ring.cfg`.

---

[All abilities](Abilities) · [Affinities](Abilities#affinities)