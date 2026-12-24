# Races

[Home](Home)

[Compare elemental forms](Elemental-Forms) | [Attribute IDs](Attributes) | [Transformation effects](Potion-Effects)

Choose a race to see how to become one, which abilities it grants and how its stats compare to a Human. Size is relative to a normal player’s height and width. The Slime value is at full health. All elements of a race share its default stats and general abilities.

| Race | Registry ID | Size | Max MP | Affinity | Main traits |
| --- | --- | --- | --- | --- | --- |
| [Human](Race-Human) | `xat:human` | 100% | 100 | 1 | Starting form |
| [Dragon](Race-Dragon) | `xat:dragon` | 120% | 200 | 2 | Flight and breath attacks |
| [Dwarf](Race-Dwarf) | `xat:dwarf` | 75% | 100 | 1.5 | Mining and ore drops |
| [Elf](Race-Elf) | `xat:elf` | 100% | 150 | 2 | Charged bow shots |
| [Faelis](Race-Faelis) | `xat:faelis` | 85% | 100 | 1.25 | Climbing and barehanded combat |
| [Fairy](Race-Fairy) | `xat:fairy` | 25% | 200 | 3 | Flight and healing |
| [Goblin](Race-Goblin) | `xat:goblin` | 50% | 75 | 1 | Wolf riding |
| [Slime](Race-Slime) | `xat:slime` | 100% | 100 | 2 | Bouncing and companions |
| [Taurus](Race-Taurus) | `xat:taurus` | 120% | 75 | 0.75 | Charging through enemies |
| [Titan](Race-Titan) | `xat:titan` | 200% | 75 | 0.5 | Area mining and melee attacks |

## Using race IDs in rules

A race condition checks your current race, including temporary transformations. For example, `{"label":"race","equals":"xat:elf"}` matches any Elf, regardless of element. A Lightning Dragon uses the race ID `xat:dragon` and the separate [element ID](Elemental-Forms) `xat:lightning`.

[Damage Rule Builder](https://xzeroair.github.io/trinkets/damage-rule-builder/) | [Editing damage rules](Config-Format-and-Damage-Rules)

## Related pages

- [Changing race](Changing-Race) explains which form takes priority and how to change back.
- [Elemental Forms](Elemental-Forms) covers additional variants.
- [Size and Movement](Size-and-Movement) explains swimming, low ceilings and crushing damage.
- [Elixirs](Elixirs) covers gender and size offsets.

---

[Home](Home)
