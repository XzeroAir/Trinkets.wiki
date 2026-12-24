# Elemental Forms

[Home](Home) / [Races](Races)

Choose an element to compare races, or a race to compare its forms. A Fire Fairy resists 50% of Fire damage. A Fire Dragon gets 100% from [Fire Immunity](Ability-Fire-Immunity) and can use [Fire Breath](Ability-Fire-Breath).

[Choosing a form](#choosing-a-form) · [Compare forms by race](#compare-forms-by-race) · [Compare forms by element](#compare-forms-by-element) · [Shared racial stats](#shared-racial-stats) · [Reading the numbers](#reading-the-numbers)

## Choosing a form

- **Dragon:** use a [ring](Transformation-Rings), [gem](Transformation-Consumables) or [potion](Potions) for Neutral, Fire, Ice or Lightning. A [Dragon's Eye](Dragons-Eye) grants abilities without changing your form.
- **Other combinations:** choose a race and element in the Race Selection Menu if your server offers it. A regular Slime Jelly, for example, gives you a Neutral Slime, not a choice of elements.
- **Pack settings:** the menu is off by default. Even when enabled, Dragon and Taurus start on the Blacklisted Races list. To offer a Light Dragon, enable the menu, allow Dragon and check the Element Selection Blacklist. An entry such as `Race=Fairy;Ele=Fire` hides just that combination. These settings are in `config/trinkets/Trinkets_And_Baubles.cfg` under Server Settings.

## Compare forms by race

Each race page lists the eleven elemental alternatives to Neutral, with their strengths, weaknesses and extra abilities.

[Dragon](Race-Dragon#elemental-forms) | [Dwarf](Race-Dwarf#elemental-forms) | [Elf](Race-Elf#elemental-forms) | [Faelis](Race-Faelis#elemental-forms) | [Fairy](Race-Fairy#elemental-forms) | [Goblin](Race-Goblin#elemental-forms) | [Human](Race-Human#elemental-forms) | [Slime](Race-Slime#elemental-forms) | [Taurus](Race-Taurus#elemental-forms) | [Titan](Race-Titan#elemental-forms)

## Compare forms by element

The default element is `xat:neutral`. Element IDs are separate from [race IDs](Races).

Only Fire, Ice and Lightning Dragons have their matching protection ability enabled by default. Other races get their resistance from their own damage rules. To enable a separate ability, open **Elements > your element > Abilities** in the race config.

| Element | Registry ID | Configurable protection ability | Dragon breath |
| --- | --- | --- | --- |
| [Air Forms](Air-Forms) | `xat:air` | [Air Immunity](Ability-Air-Immunity) | None |
| [Dark Forms](Dark-Forms) | `xat:dark` | [Dark Immunity](Ability-Dark-Immunity) | None |
| [Earth Forms](Earth-Forms) | `xat:earth` | [Earth Immunity](Ability-Earth-Immunity) | None |
| [Fire Forms](Fire-Forms) | `xat:fire` | [Fire Immunity](Ability-Fire-Immunity) | [Fire Breath](Ability-Fire-Breath) |
| [Ice Forms](Ice-Forms) | `xat:ice` | [Ice Immunity](Ability-Ice-Immunity) | [Ice Breath](Ability-Ice-Breath) |
| [Light Forms](Light-Forms) | `xat:light` | [Light Immunity](Ability-Light-Immunity) | [Light Breath](Ability-Light-Breath) |
| [Lightning Forms](Lightning-Forms) | `xat:lightning` | [Lightning Immunity](Ability-Lightning-Immunity) | [Lightning Breath](Ability-Lightning-Breath) |
| [Poison Forms](Poison-Forms) | `xat:poison` | [Poison Immunity](Ability-Poison-Immunity) | None |
| [Void Forms](Void-Forms) | `xat:void` | [Void Immunity](Ability-Void-Immunity) | None |
| [Water Forms](Water-Forms) | `xat:water` | [Water Immunity](Ability-Water-Immunity) | None |
| [Wood Forms](Wood-Forms) | `xat:wood` | [Wood Immunity](Ability-Wood-Immunity) | None |

Neutral Dragons use [Dragon Breath](Ability-Dragon-Breath). Ice Dragons also get [Frost Walker](Ability-Frost-Walker), and Lightning Dragons can charge a separate [lightning attack](Ability-Lightning-Bolt).

## Shared racial stats

By default, changing your element keeps your race’s stats and general abilities. A Fire Fairy still starts with four hearts, and a Wood Titan still has double reach. What changes are your resistances, weaknesses and any abilities tied to your element, such as Dragon breath attacks.

Packs can customize each form’s **Attributes** list separately. Changing the Neutral list does not change the others. Check Stats to see the values your server uses.

## Reading the numbers

Check the Elements tab for your [resistance](Elements) after equipment and weaknesses. A Wood Slime starts with 100% Wood resistance. If equipment raises that to 150%, the extra 50% can heal it. All [Wood forms](Wood-Forms) can also heal from Water damage if their total Water resistance exceeds 100%.

---

[Home](Home) / [Races](Races)
