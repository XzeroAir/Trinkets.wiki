# Configuration

[Home](Home)

[Recipes and item IDs](Crafting-Recipes) | [Potion effects and IDs](Potion-Effects) | [Attributes](Attributes)

[Damage Rule Builder](https://xzeroair.github.io/trinkets/damage-rule-builder/) | [Config Converter](https://xzeroair.github.io/trinkets/config-converter/) | [All tools](https://xzeroair.github.io/trinkets/)

## Where are the ability settings?

Look under `config/trinkets/` on the server, or in your instance for single-player. Choose the file for the source of the ability:

- `items/` for a trinket and `items/transformation/` for a transformation ring.
- `races/` for racial abilities. For a specific variant, open **Elements**, then its element and **Abilities**.
- `Trinkets_And_Baubles.cfg` for shared settings such as [damage rules](Elements), [potions](Potions) and the [Race Selection Menu](Elemental-Forms).

For example, changing Flying in `races/dragon.cfg` leaves Fairies alone. To change the flight cost while wearing a Ring of the Dragons, edit the Dragon race, not the ring. Each [ability page](Abilities) lists its settings at the bottom.

## What can I change locally?

Use [Controls](Controls) for key assignments. Client settings change the mana display, camera and animations. For example, turning off Swimming Pose hides the animation without turning off swimming itself.

## What does the server decide?

The server sets gameplay rules, including available races, slots, costs and abilities. If your stats differ from the wiki, check Stats and Elements with and without your equipment. A biome, active effect or item in your hand can also change a bonus.

## Updating a pack

Back up your configuration before updating. Moving from 0.33.4 to 0.34 normally does not require a reset or manual conversion. For custom entries, see [Damage Rules](Config-Format-and-Damage-Rules) and the [configuration tools](https://xzeroair.github.io/trinkets/).

---

[Home](Home)
