# Elemental Protection

[Home](Home) / [Abilities](Abilities)

Elemental immunity protects against a damage type. It doesn’t necessarily protect you from everything the attacker does. Check your **Elements** tab for the total after racial weaknesses and equipment apply.

An attack can have more than one damage type. For example, a guardian beam deals Light damage, while the Ender Dragon's breath cloud counts as both Dark and Void. Check both resistances when deciding what to equip.

The ability name reflects its settings, not your total after equipment and weaknesses. Partial resistance shows as **Resistance**, while 100% or more and absolute immunity show as **Immunity**. Damage converted directly into healing shows as **Conversion**.

## Find your protection

| Ability | Provided by |
| --- | --- |
| [Air Immunity](Ability-Air-Immunity) | Configurable; off by default |
| [Dark Immunity](Ability-Dark-Immunity) | [Wither Ring](Wither-Ring) |
| [Earth Immunity](Ability-Earth-Immunity) | Configurable; off by default |
| [Fire Immunity](Ability-Fire-Immunity) | [Fire Dragon](Fire-Forms), [Fire Dragon's Eye](Dragons-Eye) |
| [Ice Immunity](Ability-Ice-Immunity) | [Ice Dragon](Ice-Forms), [Ice Dragon's Eye](Dragons-Eye) |
| [Light Immunity](Ability-Light-Immunity) | Configurable; off by default |
| [Lightning Immunity](Ability-Lightning-Immunity) | [Lightning Dragon](Lightning-Forms), [Lightning Dragon's Eye](Dragons-Eye) |
| [Poison Immunity](Ability-Poison-Immunity) | [Poison Stone](Poison-Stone) |
| [Void Immunity](Ability-Void-Immunity) | Configurable; off by default |
| [Water Immunity](Ability-Water-Immunity) | [Stone of the Sea](Stone-of-the-Sea) |
| [Wood Immunity](Ability-Wood-Immunity) | Configurable; off by default |

**Wood** refers to the damage type, not the weapon material. A wooden sword normally deals Melee damage. See [Damage and Resistance](Elements) for how mixed damage is handled.

## Configuration

For a race, open **Elements**, choose the element, then open **Abilities** and select the matching immunity. The settings below are under **Protection**. For equipment, use the file listed on the individual ability page.

- **Protection Mode:** `RESISTANCE` reduces damage. `IMMUNITY` blocks it even if you have a weakness.
- **Healing modes:** `RESISTANCE_WITH_OVERHEAL` lets resistance above 100% heal you. `CONVERSION` turns a share of incoming damage directly into health.
- **Resistance Percentage:** Set the resistance bonus or the share converted to health. Conversion caps at 100%. Immunity ignores this value.
- **Overheal Basis:** In `RESISTANCE_WITH_OVERHEAL` mode, `ARMOR` lets armor reduce healing. `INCOMING` uses the damage before armor. This setting does not affect conversion.
- **Damage Types:** Edit the form’s [damage rules](Elements) separately from the ability, including for Wood.

**File** under [`config/trinkets/`](Configuration): `races/<race>.cfg`.

---

[All abilities](Abilities) · [Elemental immunities](Abilities#elemental-immunities)
