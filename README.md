# Moinen's Assorted Dice

[![Foundry VTT v13-v14](https://img.shields.io/badge/Foundry_VTT-v13--v14-f06a2f)](https://foundryvtt.com)
[![Latest release](https://img.shields.io/github/v/release/Hexnen/moinens-assorted-dice?label=release)](https://github.com/Hexnen/moinens-assorted-dice/releases/latest)

Custom 3D dice for [Dice So Nice!](https://foundryvtt.com/packages/dice-so-nice/), bundled in one module. It looks at
the game system of your world and makes the matching set the default, so a Stonetop world rolls carved stone and a
Mythic Bastionland world rolls illuminated parchment. Every other set stays in the Dice So Nice library for anyone who
wants a different look.

![A roll mixing the Stonetop, Mythic Bastionland and Salvage Union dice on the table](docs/images/mixed-roll.webp)
<sub>One roll with three sets side by side: carved stone, illuminated parchment and the blue salvage crate. Rendered by Dice So Nice in Foundry.</sub>

## Features

| | |
|---|---|
| **Matches your system** | The set for your game system becomes the preferred Dice So Nice preset when the world loads |
| **Nine sets** | Three tied to a system, six extra looks you can choose by hand |
| **Full polyhedral sets** | d4, d6, d8, d10, d12 and d20 with their own face art and bump maps; the Stonetop sets add a d2 |
| **One heading** | All sets appear together under **Moinen's Assorted Dice** in the Dice So Nice preset list |
| **Per player** | Each player can still pick any set, theme or colour in their own 3D Dice Settings |

## Sets for game systems

When the world's system is one of these, its set is preferred automatically:

| Game system (`id`) | Set |
|---|---|
| Stonetop (`stonetop`) | **Stonetop**: carved parchment stone, spiral pips on the d6 |
| Mythic Bastionland (`mythicbastionland`) | **Mythic Bastionland**: parchment with a gold-and-green foliate border and blackletter numerals |
| Salvage Union (`salvage-union`, `salvageunion`) | **Salvage Union**: weathered sky-blue crate with rust-orange stamped numerals |

![The Stonetop, Mythic Bastionland and Salvage Union dice](docs/images/sets-by-system.webp)
<sub>Each set as Dice So Nice shows it in its 3D Dice Settings preview.</sub>

## Extra sets

Not tied to any system; pick them in **3D Dice Settings → Dice Presets (Faces)**.

| Set | Dice | Look |
|---|---|---|
| **Stonetop (Brown)** | d2-d20 | The carved-stone faces tinted to a darker brown |
| **Stonetop (Brown Body)** | d2-d20 | The original faces on a brown die body (the colour shows on the edges and between the faces) |
| **Stonetop Bone** | d4-d20 | Aged bone faces with a beaded border, spiral-pip d6, rune numerals, matte |
| **Stonetop Amber** | d4-d20 | The bone faces with a glossy resin finish |
| **Amanojaku Niebo (天)** | d6 | Night-blue sky, white brush numerals; the 6 is a koi |
| **Amanojaku Ziemia (地)** | d6 | Cream paper with waves, black brush numerals; the 6 is a koi |

![The extra sets: two brown Stonetop variants, Bone, Amber and the Amanojaku d6 pair](docs/images/sets-extra.webp)
<sub>The Amanojaku pair are two single d6 meant to be rolled together.</sub>

## Choosing a set

![3D Dice Settings in a Mythic Bastionland world, with the Mythic Bastionland set already selected](docs/images/dice-settings.webp)
<sub>A fresh Mythic Bastionland world: the module has already made Mythic Bastionland the preset and theme.</sub>

Open **Configure Settings → Dice So Nice! → 3D Dice Settings**. **Dice Presets (Faces)** picks the set and **Theme**
picks its colours. The presets list groups this module's sets under **Moinen's Assorted Dice**; the themes sit
under the game's name (Stonetop, Mythic Bastionland, Salvage Union, Amanojaku). Your choice is saved for
you only and overrides the automatic default.

## Installation

In Foundry: **Add-on Modules → Install Module**, paste this manifest URL and click **Install**:

```
https://github.com/Hexnen/moinens-assorted-dice/releases/latest/download/module.json
```

Then enable **Moinen's Assorted Dice** in your world.

**Requirements**

- Foundry VTT **v13** or **v14** (verified on v14).
- [Dice So Nice!](https://foundryvtt.com/packages/dice-so-nice/) (required).

This module replaces the standalone `stonetop-dice`, `mb-dice` and `salvage-union-dice`. You can leave them enabled:
`mb-dice` and `salvage-union-dice` step aside when this module is active, and `stonetop-dice` then registers only its
own Decal sets. Disabling them is simpler.

## Getting started

1. Install and enable Dice So Nice! and this module.
2. Make a roll. In a Stonetop, Mythic Bastionland or Salvage Union world the matching set is used.
3. In any other world, open **3D Dice Settings** and choose a set under **Dice Presets (Faces)**.

## For module developers

Each set is registered by one function in `scripts/moinens-assorted-dice.mjs` during `diceSoNiceReady`; the active
system's set is registered as `"preferred"`, all others as `"default"`. To add a set, put its faces in
`textures/<set>/`, add a register function to `BRANDS` and, if it belongs to a system, an entry to `SYSTEM_MAP`.
Releases are built by CI on a tag push; see [RELEASING.md](RELEASING.md).

## Credits

Unofficial fan-made dice skins. Game names are trademarks of their owners and are used only to say which game a set
was styled after. Numerals use the AnglicanText (Mythic Bastionland), Typo Draft (Salvage Union) and Amanojaku Demo
(Amanojaku) fonts. The code is under the [MIT License](LICENSE); the dice textures are for personal use with the
respective games.
