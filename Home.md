![Stormcaller](https://raw.githubusercontent.com/Drehverschluss/Stormcaller/main/docs/images/0.3.0/00-banner.png)

# Stormcaller (RPG Series Plus)

Stormcaller adds **Lightning as a fourth school of magic** to Wizards (RPG Series), next to Arcane, Fire and Frost:
bolts that jump from enemy to enemy, strikes from the sky, a storm cloud, a storm elemental, robes from tier 2 to 4,
wands, staves and a spell book. Minecraft 1.21.1, for **NeoForge** and **Fabric** with the same content on both loaders.

There is also a version for **Minecraft 1.20.1**, for **Forge** and **Fabric**, with the same content (bug fixes only).
What is different there is on the page [Minecraft 1.20.1](Minecraft-1.20.1).

> Stormcaller is an unofficial addon for **[Wizards (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/wizards)**
> by Daedelus. It is built on Spell Engine and follows the style of the RPG Series, but it is not made by or affiliated
> with the original author.

## At a glance

- **8 lightning spells**: Spark (wand), Lightning Bolt (staff) and six spells in the **Tome of Lightning**. See
  [[Spells]].
- **Shock**: every lightning hit can shock. Shocked targets take more lightning damage and are stunned for a moment,
  bosses are slowed instead. New attribute **Shock Chance**. See [[Shock]].
- **Equipment**: Lightning Robe (tier 2), Netherite Lightning Robe (tier 3), two tier 4 sets with set bonuses
  (Fulgurite and Stormweave), wands, staves, the Amber Lightning Staff with its passive Stored Charge and the unique
  Stormbringer Staff with Ball Lightning and Skyfall. The Wizard Robe and the Wizard Staff of Wizards get lightning power
  too. Since 0.3.0 the robes have a new look; the old one is a built-in resource pack. See [[Equipment]].
- **Jewelry and relics** (with Curios API on NeoForge or Trinkets on Fabric): two unique ring and amulet pairs and
  three relics. See
  [Jewelry and relics](Jewelry-and-Relics).
- **Skill tree** (with Skill Tree (RPG Series)): Stormcaller is a class in the Class Skills tab (28 nodes), and
  Lightning Bolt has three nodes in the Weapon Skills tab. See [Skill tree](Skill-Tree).
- **Loot, trades, advancements**: lightning items drop through the RPG Series loot tiers, the Wizard Merchant sells
  lightning offers, and a chain of advancements follows your path. See
  [Loot, trades and advancements](Loot-Trades-and-Advancements).

## Quick start

1. Install NeoForge or Fabric for Minecraft 1.21.1 and the required mods below.
2. Put the Stormcaller jar for your loader (`stormcaller-neoforge-…` or `stormcaller-fabric-…`) into the `mods` folder
   of the **server and every client**.
3. Craft a Lightning Wand or a Lightning Staff and start casting. See [Getting started](Getting-Started).

### Required

| Mod | Version | Loader |
|---|---|---|
| [Wizards (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/wizards) | 3.1.3 or newer | both |
| [Spell Engine](https://www.curseforge.com/minecraft/mc-mods/spell-engine) | 1.10.9 or newer | both |
| [Spell Power Attributes](https://www.curseforge.com/minecraft/mc-mods/spell-power) | 1.6.0 or newer (needed by Spell Engine anyway) | both |
| [Armor Model API](https://www.curseforge.com/minecraft/mc-mods/armor-model-api) | 1.1.0 or newer (needed by Wizards anyway) | both |
| [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api) | 0.115.6 or newer (needed by Spell Engine anyway) | Fabric only |

Wizards also needs Runes. Without RunelessRPG every lightning spell costs a Lightning Rune (on Fabric and on Forge 1.20.1
always, RunelessRPG only exists for NeoForge 1.21.1).

### Recommended

| Mod | What it adds |
|---|---|
| [Better Combat](https://www.curseforge.com/minecraft/mc-mods/better-combat-by-daedelus) | Proper weapon mechanics for the wands and staves |
| [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg) | Cast with mana instead of runes. The lightning spells cost mana by their tier, like the Wizards spells (NeoForge 1.21.1 only) |

### Optional

| Mod | What it adds | Without it |
|---|---|---|
| [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios) (NeoForge) | Rings, amulets and relics (Accessories works too, through a Curios compatibility layer) | The jewelry and relic items do not exist |
| [Trinkets](https://www.curseforge.com/minecraft/mc-mods/trinkets) (Fabric) | Rings, amulets and relics | The jewelry and relic items do not exist |
| [Skill Tree (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/skill-tree) | Stormcaller as a class in the Class Skills tab, Lightning Bolt nodes in the Weapon Skills tab | No Stormcaller nodes |
| [Combat Roll](https://www.curseforge.com/minecraft/mc-mods/combat-roll) | The two roll passives of the skill tree | They can be taken, but never trigger (red note in the tooltip) |
| [BetterEnd: New Dawn](https://www.curseforge.com/minecraft/mc-mods/betterend-neoforge) (NeoForge and Fabric 1.21.1; on 1.20.1: [BetterEnd: Before Dawn](https://www.curseforge.com/minecraft/mc-mods/betterend-forge)) | The Amber Lightning Staff and its recipe | No Amber Lightning Staff |

![Battle](https://raw.githubusercontent.com/Drehverschluss/Stormcaller/main/docs/images/0.3.0/01-kampfbild.png)

## Pages

| Page | Content |
|---|---|
| [Getting started](Getting-Started) | Tier 1 from Wizards, first recipes, Tome of Lightning, recipe book |
| [[Spells]] | All 8 spells with their values and costs |
| [[Shock]] | Shock chance, Shocked, stun, bosses |
| [[Equipment]] | Robes, set bonuses, weapons, smithing |
| [Jewelry and relics](Jewelry-and-Relics) | Rings, amulets and relics (Curios API or Trinkets) |
| [Skill tree](Skill-Tree) | The Stormcaller class and the Lightning Bolt nodes (Skill Tree) |
| [Loot, trades and advancements](Loot-Trades-and-Advancements) | Loot tiers and tags, Wizard Merchant, advancements |
| [[Configuration]] | All config files and options |
| [Changing spell values](Changing-Spell-Values) | Spell values with a datapack, shock and target markers |
| [[Compatibility]] | Tested versions on NeoForge and Fabric, other mods, shaders, servers |
| [Minecraft 1.20.1](Minecraft-1.20.1) | The version for Forge and Fabric 1.20.1: versions and differences |
| [[FAQ]] | Common questions |
| [[Credits]] | Dependencies and license |
