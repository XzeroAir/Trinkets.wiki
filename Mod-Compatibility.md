# Mod Compatibility

[Home](Home) / [Configuration](Configuration)

This page covers **Trinkets and Baubles 0.34 for Minecraft 1.12.2**. Select a mod below for its effects, settings and exceptions. For older modpacks, check the [Enhanced Visuals version table](#older-minecraft-1122-packs) before updating either mod.

**Reading the versions:** a build target is the version T&B builds against, not a minimum or a promise that every later release works. A dash means no specific release has been verified for that hook. Some entries, such as Botania and Quark, use item or entity IDs rather than a mod's API.

**Looking for a specific interaction?**

- **Equipment:** [Baubles](#baubles) · [Spartan Weaponry](#spartan-weaponry)
- **Swimming:** [Aqua Acrobatics](#aqua-acrobatics) · [Better Diving](#better-diving) · [Idō](#idō) · [Tropicraft](#tropicraft)
- **Health and survival:** [First Aid](#first-aid) · [Simple Difficulty](#simple-difficulty) · [Tough As Nails](#tough-as-nails)

## Mod index

| Mod | Version or build target for Minecraft 1.12.2 |
| --- | --- |
| [Aqua Acrobatics](#aqua-acrobatics) | 1.15.4 |
| [ArtemisLib](#artemislib) | 1.0.6 |
| [Baubles](#baubles) | 1.5.2 |
| [Better Diving](#better-diving) | — |
| [Botania](#botania) | — |
| [Defiled Lands](#defiled-lands) | — |
| [Distinct Damage Descriptions](#distinct-damage-descriptions) | 1.9.11 |
| [Electroblob's Wizardry](#electroblobs-wizardry) | 4.3.15 |
| [Elenai Dodge 1](#elenai-dodge-1) | 2.1 of the original `elenaidodge` mod ([file 3575333](https://www.curseforge.com/minecraft/mc-mods/elenai-dodge/files/3575333)) |
| [Enhanced Visuals](#enhanced-visuals) | 1.4.4 · CreativeCore target 1.10.70 |
| [Fire Resistance Tiers](#fire-resistance-tiers) | — |
| [First Aid](#first-aid) | 1.6.22 |
| [Ice and Fire: RLCraft Edition](#ice-and-fire-rlcraft-edition) | RLCraft Edition 2.2.9 |
| [Idō](#idō) | — |
| [Inventory HUD+](#inventory-hud) | — |
| [Lycanites Mobs](#lycanites-mobs) | 2.0.8.10 |
| [Mo' Bends](#mo-bends) | 1.2.1 |
| [Patchouli](#patchouli) | 1.0-23.6 |
| [Quark](#quark) | r1.6-179 |
| [Serene Seasons](#serene-seasons) | — |
| [Simple Difficulty](#simple-difficulty) | 0.3.9 |
| [So Many Enchantments](#so-many-enchantments) | — |
| [Spartan Weaponry](#spartan-weaponry) | 1.6.1 |
| [Tough As Nails](#tough-as-nails) | 3.1.0.141 |
| [Tropicraft](#tropicraft) | — |
| [Wings](#wings) | 1.1.6 |
| [Wolf Armor and Storage](#wolf-armor-and-storage) | 3.8.0 |

## Aqua Acrobatics

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/aqua-acrobatics)

Aqua Acrobatics controls the swimming pose and player dimensions. T&B stops its own swimming movement and does not set a second swimming hitbox. For swimming conditions, T&B checks that you are sprinting in water and not riding anything.

With the **Player Size** Mixin enabled, the width and height of each pose scale separately with your race. Eye height follows the pose. A Fairy keeps a smaller swimming hitbox and a Titan still needs more room. Restart after changing the Mixin setting.

## ArtemisLib

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/artemislib)

**Off by default.** When enabled, T&B applies the race's height and width changes through ArtemisLib's two size attributes. This lets other attribute modifiers act on the same dimensions. Installing ArtemisLib alone does not switch your pack to this method.

## Baubles

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/baubles)

Compatible accessories fit their assigned Baubles slots. You can also use the [T&B equipment screen](Getting-Started). The pack can restrict which items go into each inventory. Check the slot type and whether you already have the item equipped before trying a different slot.

An item worn in Baubles can grant the same T&B abilities as one worn in the T&B inventory. You do not need a second copy in the other inventory.

## Better Diving

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/better-diving)

Better Diving handles swimming. T&B turns off its own swimming movement and temporary size changes rather than applying both systems at once.

[Water Affinity](Ability-Water-Affinity) uses the Water Breathing effect instead of writing directly to your air supply, even if you normally use the direct setting. The ability still needs **Bubbles** set above zero.

## Botania

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/botania)

Eating a Mana Cookie (`botania:manacookie`, metadata 0) restores 10% of your maximum [T&B mana](Mana) under the default recovery rules. This is a food entry. It does not connect your MP bar to Botania's mana pools.

## Defiled Lands

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/defiled-lands)

With compatibility enabled, [Vicious Strike](Ability-Vicious-Strike) on the Faelis Claw uses Defiled Lands' **Bleeding** (`defiledlands:bleeding`) instead of T&B's **Bleed**. The claw still determines when the strike triggers. If you are setting up effect removal or immunity in a pack, match the effect that the claw actually applies.

## Distinct Damage Descriptions

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/distinct-damage-descriptions)

**Off by default.** Enable this integration if you want DDD to handle the damage types and protection on a hit. T&B passes its protection to DDD instead of reducing the same damage a second time. A hit with several damage types can have different protection on each portion.

The result differs from the normal [T&B damage rules](Elements). Excess resistance and Dark damage conversion provide protection instead of healing. In particular, do not rely on an attack to restore your health just because it heals you with the integration turned off.

## Electroblob's Wizardry

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/electroblobs-wizardry)

Under **Server Settings → Magic Settings → Compatibility → Electroblob's Wizardry**, you can choose how held wands use [MP](Mana). Both options default to on.

- **Direct casting:** spells cost player MP instead of stored wand mana. Magic Affinity affects the cost. This takes priority over automatic recharge for that wand. Enable the Wizardry Mixin on both the client and server, with a Mixin runtime, and restart.
- **Recharge:** to cast from the wand's own supply, turn direct casting off. An idle wand gains one point of charge for one MP every 20 ticks by default. T&B checks the main hand first, then the off hand if the first wand cannot recharge. It skips the hand you are actively using. You can change the interval and the amount per pulse.

Spell damage has its own setting under damage compatibility. The pack can map Wizardry damage types to T&B damage labels and bonuses independently of how you pay for spells.

## Elenai Dodge 1

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/elenai-dodge)

Use Elenai's dodge controls instead of a second T&B dodge. On a successful server dodge, the [Arcing Orb](Arcing-Orb) checks whether you can pay its [Dodge](Ability-Dodge) MP cost. If you can, the orb applies its stun. Without enough MP you still get Elenai's dodge, but not the extra effect.

Elenai Dodge 2 (`elenaidodge2`) is detected separately. It does not trigger this original Dodge event hook.

## Enhanced Visuals

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/enhancedvisuals)

**Enhanced Visuals 1.4.4 requires CreativeCore.** The development setup has loaded with CreativeCore 1.10.62. [1.10.70](https://www.curseforge.com/minecraft/mc-mods/creativecore/files/3626833) is the newer compatibility target, not a minimum requirement.

Each of these effects has its own ability. Disabling one does not require turning off the whole Enhanced Visuals integration.

| Equipped item or race | Ability | What changes |
| --- | --- | --- |
| [Stone of the Sea](Stone-of-the-Sea) | [Clear Waters](Ability-Clear-Waters) | Prevents the blur **both when you enter water and when you leave it**. It does not just hide droplets. |
| [Shield of Honor](Shield-of-Honor) | [Clear Eyes](Ability-Clear-Eyes) | Prevents explosion blur, dust, ringing and muffled sound. [Safe Guard](Ability-Safe-Guard) handles damage separately. |
| [Ender Queen's Crown](Ender-Queens-Crown) | [Ender Eyes](Ability-Ender-Eyes) | Nearby Endermen do not add static. Any background intensity set by Enhanced Visuals can remain. |
| [Dragon](Race-Dragon) or [Dragon's Eye](Dragons-Eye) | [Gritless Vision](Ability-Gritless-Vision) | Hides the fire and smoke particles triggered by fire damage. Vanilla flames remain visible. **Off by default** for both sources. |

### Older Minecraft 1.12.2 packs

Check **both** mod versions before updating an older pack. The original integration accessed Enhanced Visuals directly. Newer releases listen for events instead. The two approaches require different versions of Enhanced Visuals.

| T&B release | Enhanced Visuals version guidance |
| --- | --- |
| [0.29.1](https://www.curseforge.com/minecraft/mc-mods/trinkets-and-baubles/files/2858820) and [0.29.2](https://www.curseforge.com/minecraft/mc-mods/trinkets-and-baubles/files/2862216) | These builds use the old `com.sonicjumper` classes. [1.2.7](https://www.curseforge.com/minecraft/mc-mods/enhancedvisuals/files/2813247) still has those classes. The 1.3 rewrite moved them, so do not upgrade Enhanced Visuals alone. |
| [0.30](https://www.curseforge.com/minecraft/mc-mods/trinkets-and-baubles/files/2936237) and [0.30.1](https://www.curseforge.com/minecraft/mc-mods/trinkets-and-baubles/files/2963770) | These builds reference four events. Enhanced Visuals 1.3.0–1.3.2 only include the Enderman event. [1.3.3](https://www.curseforge.com/minecraft/mc-mods/enhancedvisuals/files/2899872) is the first release with all four. |
| 0.33.4 and the 0.34 development build | Both target [Enhanced Visuals 1.4.4](https://www.curseforge.com/minecraft/mc-mods/enhancedvisuals/files/3507523). Install the matching CreativeCore dependency as well. |

The older version boundaries come from the published mod files. They identify missing classes and events, not a gameplay test of every release combination.

## Fire Resistance Tiers

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/fire-resistance-tiers)

Fire Resistance Tiers controls how much fire protection the **potion effect** gives, even with the optional T&B Fire Resistance Mixin enabled. When [Fire Immunity](Ability-Fire-Immunity) supplies that effect, its compatibility setting can select a higher amplifier. The potion tier and the ability's own [Fire resistance](Elements) are separate settings.

## First Aid

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/first-aid)

When a race changes your maximum health, T&B asks First Aid to recalculate body part health. During a gradual transformation, intermediate updates are spaced 20 ticks apart. First Aid's own health scaling settings still apply. Check your head and torso, not just the total on the health bar.

- **[Hard Head](Ability-Hard-Head):** the Shield of Honor can restore the head's pre-hit health if a hit would leave it below 1 HP. This is separate from Safe Guard's hit counter.
- **[Blessing of Life](Ability-Blessing-of-Life):** either the head or torso dropping below 1 HP can trigger the blessing. A successful rescue restores all body parts.
- **[Linked Vitality](Ability-Linked-Vitality):** the Linking Locket adds up the health lost across injured parts. Your partner's share is spread according to each part's maximum health. A headshot on you does not become a headshot on your partner.
- **Health costs for summons:** the cost as a fraction of maximum health is applied to each body part. The summon cannot spend the last point of head or torso health or take a limb below zero.

## Ice and Fire: RLCraft Edition

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/iceandfire-rlcraft)

The [Dragon’s Eye recipes](Dragons-Eye#ice-and-fire-recipes) for Fire, Ice and Lightning replace the normal elemental recipes. Use a **stage 5 skull** of the matching dragon type. You can also combine an existing Eye and the desired skull in either order to change its element. The Neutral recipe stays available.

The Lightning Dragon and Lightning Dragon's Eye include `iceandfire:paralysis` in their default effect removal lists. Check the fork you have installed: a build without lightning dragon skulls cannot supply that ingredient.

## Idō

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/ido)

With **Idō Swimming** enabled, Idō handles swimming movement and temporary dimensions. T&B does not start its own swimming movement or [Skilled Swimmer](Ability-Skilled-Swimmer) movement on top of Idō's. For T&B rules that check whether you are swimming, sprint in water without riding a mount. Standing in water alone does not count.

## Inventory HUD+

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/inventory-hud-forge)

When `inventoryhud` is loaded, T&B explicitly enables transparency blending while drawing the mana bar and switches it back off afterward. This keeps the bar's translucent textures from depending on the previous overlay. The integration does not move the bar into Inventory HUD's layout or change MP regeneration.

## Lycanites Mobs

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/lycanites-mobs)

**Split attacks.** Some ranged attacks deal piercing and normal damage separately. With **Experimental Mixins → Lycanites Split Attacks** enabled (the default), a successful block by [Ender Royalty](Ability-Ender-Queen) or [Safe Guard](Ability-Safe-Guard) covers both parts of a supported hit. The next projectile or pulse of a beam or wall is a new attack. Blocking damage does not necessarily stop the projectile's other effects.

**Effects.** These are the default protections. Packs can change the effect removal lists.

| Item or form | Lycanites effect |
| --- | --- |
| Teddy Bear | Fear and Insomnia |
| Poison Stone | Plague |
| Ender Queen's Crown | Instability |
| Stone of Negative Gravity ([Weightless](Ability-Weightless)) | Weight |
| Fire Dragon or Fire Dragon's Eye | Smouldering |
| Lightning Dragon or Lightning Dragon's Eye | Paralysis |

**Mounts and projectiles.** T&B adjusts rider height on Lycanites mounts and keeps a small rider's eyes above the mount. Damage rules can distinguish individual projectile IDs even when Lycanites uses the same entity class for several projectiles.

## Mo' Bends

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/mo-bends)

T&B checks whether Mo' Bends is actually animating the player. An animated player can use the Mo' Bends swimming pose without a second full-body rotation from T&B. The animation alone does not disable T&B's swimming movement.

With **Alpha Wolf Armor** enabled, the wolf renderer also accounts for the animated wolf model when drawing equipment. See [Wolf Armor and Storage](#wolf-armor-and-storage).

## Patchouli

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/patchouli)

Combine a **Book and Quill** with **Glowing Powder** in any order to craft the T&B guide. The recipe produces a Patchouli guide book with the book ID `xat:book`. It is only registered when Patchouli is installed.

The guide advancement checks for **Refined Radiance** first. T&B also checks progress when you log in, so players who already earned the prerequisite can qualify after adding Patchouli.

## Quark

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/quark)

The Fairy and Titan mount control blacklists include `quark:seat` by default. Quark uses an entity to let you sit on a block. The blacklist keeps that seat from being treated as a mount you can steer. It does not disable sitting.

## Serene Seasons

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/serene-seasons)

Pack authors can use the `season` condition in entity rules. T&B reads the current season in the entity's dimension, not the calendar date or the biome temperature. Match a season such as `WINTER`, not a subdivision such as `EARLY_WINTER`.

If Serene Seasons is absent or the dimension does not support seasons, T&B has no season to match. It does not assume summer.

## Simple Difficulty

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/simpledifficulty)

The [Stone of the Sea](Stone-of-the-Sea) grants three separate benefits. [Water Absorption](Ability-Water-Absorption) restores one thirst point per second while you are in water by default. [Thirst Poison Immunity](Ability-Thirst-Poison-Immunity) and [Parasites Immunity](Ability-Parasites-Immunity) prevent the two dirty water effects. Restoring thirst alone does not cure either effect.

With thirst recovery enabled, [Sparkling, Glittering and Glowing potions](Potions) restore 5, 10 and 20 thirst points respectively. The default mana recovery rules also give Simple Difficulty juice with metadata 0 or 5 **10% or 50% of maximum MP**, respectively.

[Heat Immunity](Ability-Heat-Immunity) limits temperature to 14 when it rises too high. [Cold Immunity](Ability-Cold-Immunity) raises it to 11 when it falls too low. These are Simple Difficulty's internal levels. Fire Dragons get heat protection and Ice Dragons get cold protection. The abilities also protect against the corresponding hyperthermia or hypothermia effect.

## So Many Enchantments

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/so-many-enchantments)

T&B checks for **Underwater Strider** (`somanyenchantments:underwaterstrider`) on equipped gear. If stacking is disabled, existing swim speed bonuses can reduce the extra speed supplied by the [Stone of the Sea](Stone-of-the-Sea), down to zero at high speeds. The enchantment and other bonuses stay in place. Vanilla Depth Strider has a separate stacking setting.

## Spartan Weaponry

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/spartan-weaponry)

- [Skilled Archer](Ability-Charged-Bow-Shot) assigns the wooden longbow a draw weight of 70 pounds by default, compared with 40 for a vanilla bow. Other bows use the fallback weight unless listed separately.
- A [Neutral Titan](Race-Titan) gains **5% attack damage** with a wooden, stone, iron, gold or diamond greatsword in the main hand. This particular bonus does not apply to elemental Titans.
- Equipment rules can check a weapon's material, family or property, including **Two-Handed**. For example, a pack can target greatswords of several materials or every weapon with Two-Handed. A family match and a property match need not select the same weapons.

## Tough As Nails

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/tough-as-nails)

[Water Absorption](Ability-Water-Absorption) from the Stone of the Sea restores one thirst point per second in water by default. [Thirst Poison Immunity](Ability-Thirst-Poison-Immunity) prevents the Thirst effect from dirty water. Parasites protection is specific to Simple Difficulty.

With thirst recovery enabled, [Sparkling, Glittering and Glowing potions](Potions) restore 5, 10 and 20 thirst points respectively.

A Fire Dragon's [Heat Immunity](Ability-Heat-Immunity) brings overheated players down to temperature level 19. An Ice Dragon's [Cold Immunity](Ability-Cold-Immunity) brings chilled players up to 6. These are Tough As Nails levels. The corresponding abilities guard against hyperthermia and hypothermia, not all sources of Fire or Ice damage.

## Tropicraft

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/tropicraft)

Enable **Tropicraft Swimming** to let Tropicraft handle swimming movement and temporary dimensions. T&B does not apply its own swimming hitbox or the extra movement from [Skilled Swimmer](Ability-Skilled-Swimmer). For swimming conditions T&B checks that you are in water and not riding anything. Unlike Idō, this check does not require sprinting.

## Wings

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/wings)

T&B checks whether you are actively flying with Wings, not just whether you have wings. While that flight is active, T&B avoids starting its own glide or applying a second flight mode. A normal-sized transformed player can fly through a one-block gap. Larger forms may still need more clearance. The reduced flying size does not apply just because you are airborne.

## Wolf Armor and Storage

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/wolf-armor-and-storage)

Armor and toughness from the equipped wolf armor protect the [Alpha Wolf](Ability-Wolf-Riding) while you ride it. They protect the wolf, not the rider.

The optional **Alpha Wolf Armor** Mixin draws the armor and backpack on the mount. It is a display setting. Turning it off does not remove the armor's protection. Restart after changing it. If the stats work but the equipment is invisible, check the Mixin before replacing the armor.

---

[Mod index](#mod-index) · [Home](Home)
