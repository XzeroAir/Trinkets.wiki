# Water Affinity

[Home](Home) / [Abilities](Abilities)

**Provided by:** [Stone of the Sea](Stone-of-the-Sea)

Water Affinity lets you breathe and mine underwater. It works even when you’re standing still.

## Why am I down to one bubble?

By default, your air meter falls normally until you reach the last bubble. Water Affinity keeps that bubble topped up instead of refilling the whole meter. Surface before you take off the [Stone of the Sea](Stone-of-the-Sea) if you’re down to your last bubble. Removing it won’t refill your air.

With [Better Diving](Mod-Compatibility#better-diving) integration enabled, Water Affinity uses the vanilla **Water Breathing** effect instead. You can also select this behavior without Better Diving.

## Mining underwater

Water Affinity compensates for the underwater mining penalty and the extra slowdown from floating off the bottom. If you already have **Aqua Affinity** on your helmet, Water Affinity skips its mining bonus entirely. Try standing on the seabed if mining still feels slow with that helmet on.

## Configuration

- **Bubbles:** Set the minimum air supply from `0` to `10` bubbles. The default is `1`. Setting it to `0` disables breathing in both modes.
- **Breathing mode:** Use vanilla Water Breathing instead of maintaining a minimum air supply. Better Diving integration also uses the vanilla effect.
- **Underwater mining:** Enabled by default. This switch is independent of breathing.

**File** under [`config/trinkets/`](Configuration): `items/sea_stone.cfg`.

---

[All abilities](Abilities) · [Affinities](Abilities#affinities)