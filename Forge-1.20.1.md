# Forge 1.20.1

Stormcaller is made for **NeoForge and Fabric 1.21.1**. There is also a version for **Forge 1.20.1**, for players and
packs that stay on 1.20.1. It has the same spells, items, values and skill tree as 0.4.1 for NeoForge 1.21.1. This page
lists everything that is different on Forge 1.20.1. All other pages of this wiki apply to it too, except what they say
about the JSON configs of 0.5.0 (see [Config files](#config-files)).

- **Where:** the same [CurseForge page](https://www.curseforge.com/minecraft/mc-mods/stormcaller-rpg-series-plus),
  the files for 1.20.1 (version names like `0.4.1+1.20.1`). The source is in the branch
  [1.20.1](https://github.com/Drehverschluss/Stormcaller/tree/1.20.1).
- **Bug fixes only.** The 1.20.1 version gets bug fixes, but no new features. New content comes to the 1.21.1 versions.
- **Forge only.** NeoForge 1.20.1 is not supported (Stormcaller needs Forge 47.4 or newer, and several mods it works
  with are not made for NeoForge 1.20.1). The Fabric version is for 1.21.1 only.

## Versions

The versions I tested with. The required ones are the lower limits in the mod file.

| Mod | Version | Note |
|---|---|---|
| Forge | 47.4.28 (47.4 or newer) | Minecraft 1.20.1 |
| [Wizards (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/wizards) | 3.1.3 | Required; brings Armor Model API and Structure Pool API |
| [Runes](https://www.curseforge.com/minecraft/mc-mods/rune-crafting) | 1.3.2 | Install it: the lightning spells cost its Lightning Rune. On 1.20.1 Wizards lists Runes as optional, so it may not come along by itself |
| [Spell Engine](https://www.curseforge.com/minecraft/mc-mods/spell-engine) | 1.10.10 | Required; brings Cloth Config and playerAnimator |
| [Spell Power Attributes](https://www.curseforge.com/minecraft/mc-mods/spell-power) | 1.6.1 | Required |
| [Armor Model API](https://www.curseforge.com/minecraft/mc-mods/armor-model-api) | 1.0.0 | Required |
| [Better Combat](https://www.curseforge.com/minecraft/mc-mods/better-combat-by-daedelus) | 1.9.0 | Recommended |
| [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios) | 5.14.1 | Optional: rings, amulets and relics |
| [Skill Tree (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/skill-tree) with Pufferfish's Skills | 1.6.2, 0.19.2 | Optional: the skill tree, see [Skill tree](Skill-Tree) |
| [Combat Roll](https://www.curseforge.com/minecraft/mc-mods/combat-roll) | 1.3.3 | Optional: the roll passives of the skill tree |
| [BetterEnd: Before Dawn](https://www.curseforge.com/minecraft/mc-mods/betterend-forge) | 20.0.13 (with BCLib 20.0.16 and WunderLib 20.0.1: Before Dawn) | Optional: the Amber Lightning Staff |
| More RPG Classes – Skill Tree | 1.3.0 (with More RPG Library 2.7.3) | Optional: Stormcaller joins its class circle, see [Skill tree](Skill-Tree) |
| Oculus with Embeddium | 1.8.0, 0.3.31 | Shaders, tested with Complementary Unbound |

Also tested together with Archers, Paladins, Rogues, Berserker (RPG Series), Ranged Weapon API and JEI.

Not tested on 1.20.1: Accessories (with its Curios layer).

**Samurai RPG Class** (tested 1.0.4 for Forge 1.20.1): Stormcaller adds its nodes to Samurai's skill tree tabs, like on
1.21.1. On 1.20.1 Samurai itself needs [Armory (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/armory-rpg-series):
without Armory the world fails to load ("Failed to load registries", with `samurai_rpg:equipment_set/black_oni.json`
and `crimson_moon.json` in the log). Samurai only adds its Black Oni and Crimson Moon armor when Armory is installed,
but always ships their equipment sets, and Spell Engine on 1.20.1 can't load a set with missing items. This is not
caused by Stormcaller.

**Client and server need the same Stormcaller version.**

## Differences for players

- **No mana, runes only.** RunelessRPG only exists for NeoForge 1.21.1. On 1.20.1 every lightning spell costs one Lightning Rune,
  like the Wizards spells. The recipes for Lightning Runes and the runes of the Wizard Merchant are the same. Everything
  this wiki says about mana costs only applies to NeoForge 1.21.1.
- **Amber Lightning Staff:** it needs [BetterEnd: Before Dawn](https://www.curseforge.com/minecraft/mc-mods/betterend-forge),
  the Forge port of Better End. It has the same mod id (`betterend`) and the same Amber Gem and Aeternium Ingot, so the
  staff, its recipe and its loot work the same.
- **No dynamic light:** on 1.21.1 the Ball Lightning lights up its surroundings with LambDynamicLights. On Forge 1.20.1
  there is no dynamic lights mod that reads this, so the ball gives off no light.
- **Shaders:** tested with Oculus (Iris for Forge) and Complementary Unbound. The storm cloud and the Storm Elemental
  switch to their shader look just like with Iris.
- Everything else is the same: spells and their values, shock, robes and set bonuses, weapons, jewelry and relics,
  loot, trades, advancements, the skill tree (Class Skills tab, Weapon Skills tab, separate tab, More RPG Classes).

## Differences for pack makers

### Config files

| What | 1.21.1 (NeoForge and Fabric, since 0.5.0) | Forge 1.20.1 |
|---|---|---|
| Server config | `config/stormcaller/server.json` | TOML, per world: `<world>/serverconfig/stormcaller-server.toml`. Defaults for new worlds: `defaultconfigs/stormcaller-server.toml` |
| Client config | `config/stormcaller/client.json` | TOML: `config/stormcaller-client.toml` |
| The five other JSON configs | `config/stormcaller/` | `config/stormcaller/` (same) |
| Operations in the JSON configs and in attribute modifiers of spell files | `ADD_VALUE`, `ADD_MULTIPLIED_BASE`, `ADD_MULTIPLIED_TOTAL` | `ADDITION`, `MULTIPLY_BASE`, `MULTIPLY_TOTAL` |

The sections, keys and default values of all config files are the same, see [[Configuration]]. In the TOML files a
section is written as `[shock]`, a value as `stun_seconds = 0.5`; in `server.json` the same is
`"shock": { "stun_seconds": 0.5 }`.

### Datapacks

| What | NeoForge 1.21.1 | Forge 1.20.1 |
|---|---|---|
| `pack_format` in `pack.mcmeta` | 48 | 15 |
| Recipes | `data/<namespace>/recipe/` | `data/<namespace>/recipes/` |
| Advancements | `data/<namespace>/advancement/` | `data/<namespace>/advancements/` |
| Item tags | `tags/item/` | `tags/items/` |
| Entity type tags | `tags/entity_type/` | `tags/entity_types/` |
| Loot tables | `loot_table/` | `loot_tables/` |
| Spells, spell tags, equipment sets | `data/<namespace>/spell/`, `tags/spell/`, `equipment_set/` | the same |
| Conditions in recipes and advancements | `neoforge:mod_loaded` | `forge:mod_loaded` |
| Built-in skill tree datapack (only with Skill Tree) | `mod/stormcaller:resourcepacks/skill_tree` | `builtin/stormcaller_skill_tab` |
| Built-in resource pack Stormcaller_Original_Armor | `mod/stormcaller:resourcepacks/stormcaller_original_armor` | the same |

On Fabric 1.21.1 the folders and `pack_format` are the same as on NeoForge 1.21.1; the conditions there are
`fabric:load_conditions`, and the built-in packs have the ids `stormcaller:skill_tree` and
`stormcaller:stormcaller_original_armor`.

- The files of the skill tree datapack have the same paths on both versions
  (`data/stormcaller/stormcaller_skill_tree/class_branch.json` and `weapon_branch.json`,
  `data/stormcaller/puffish_skills/categories/stormcaller/`). A datapack or KubeJS replaces them the same way, see
  [For pack makers](Skill-Tree#for-pack-makers).
- Spell files have the same format. Only the attribute modifiers inside them (for example in `storm_elemental.json`)
  use the operation names of 1.20.1, see above. See [Changing spell values](Changing-Spell-Values).
- **A broken spell or equipment set file stops the world from loading.** On 1.20.1 one spell file or equipment set file
  that Spell Engine cannot read (for example from a datapack) makes the whole world fail to load ("Failed to load
  registries"). Check the log for the file name, fix or remove it, and the world loads again.

### Tags and mod ids

- `#stormcaller:shock_resistant` contains `#forge:bosses` as well as `#c:bosses`, so the Ender Dragon and the Wither are
  in it like on 1.21.1.
- `#stormcaller:static_shield/ignored` contains `#forge:is_magic` as well as `#c:is_magic`.
- Combat Roll has the mod id `combatroll` on 1.20.1 (`combat_roll` on 1.21.1).
- The jar contains MixinExtras (MIT), which Forge 1.20.1 does not bring itself. See [[Credits]].
