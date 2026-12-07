# Minecraft 1.20.1

Stormcaller is made for **NeoForge and Fabric 1.21.1**. There is also a version for **Minecraft 1.20.1**, for players
and packs that stay on 1.20.1, on **Forge** and (since 0.5.0+1.20.1) on **Fabric**. It has the same spells, items,
values and skill tree as 0.4.1 for NeoForge 1.21.1, and the same JSON configs as 0.5.0. This page lists everything that
is different on 1.20.1. All other pages of this wiki apply to it too.

- **Where:** the same [CurseForge page](https://www.curseforge.com/minecraft/mc-mods/stormcaller-rpg-series-plus),
  the files for 1.20.1: `stormcaller-forge-0.5.0+1.20.1.jar` for Forge and `stormcaller-fabric-0.5.0+1.20.1.jar` for
  Fabric (up to 0.4.1+1.20.1 there was only a Forge file, `stormcaller-0.4.1+1.20.1.jar`). The source is in the branch
  [1.20.1](https://github.com/Drehverschluss/Stormcaller/tree/1.20.1).
- **Bug fixes only.** The 1.20.1 version gets bug fixes, but no new features. New content comes to the 1.21.1 versions.
- **Forge and Fabric, the same content on both.** NeoForge 1.20.1 is not supported (Stormcaller needs Forge 47.4 or
  newer, and several mods it works with are not made for NeoForge 1.20.1). The Fabric version runs natively on Fabric;
  it does not need, and is not made for, Forgified Fabric API or Sinytra Connector.
- **Client and server need the same Stormcaller version.** A client with 0.4.1+1.20.1 cannot join a server with
  0.5.0+1.20.1, and the other way round.

## Versions

The versions I tested with. For the required mods they are the lower limits in the mod file (`mods.toml` on Forge,
`fabric.mod.json` on Fabric). Both loaders need Java 17 or newer.

| Mod | Forge | Fabric | Note |
|---|---|---|---|
| Loader | Forge 47.4.28 (47.4 or newer) | Fabric Loader 0.20.1 (0.16.10 or newer) | Minecraft 1.20.1 |
| [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api) | – | 0.92.12 | Required on Fabric |
| [Wizards (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/wizards) | 3.1.3 | 3.1.3 | Required; brings Armor Model API and Structure Pool API |
| [Runes](https://www.curseforge.com/minecraft/mc-mods/rune-crafting) | 1.3.2 | 1.3.2 | Install it: the lightning spells cost its Lightning Rune. On 1.20.1 Wizards lists Runes as optional, so it may not come along by itself |
| [Spell Engine](https://www.curseforge.com/minecraft/mc-mods/spell-engine) | 1.10.10 | 1.10.10 | Required; brings Cloth Config and playerAnimator |
| [Spell Power Attributes](https://www.curseforge.com/minecraft/mc-mods/spell-power) | 1.6.1 | 1.6.1 | Required |
| [Armor Model API](https://www.curseforge.com/minecraft/mc-mods/armor-model-api) | 1.0.0 | 1.0.0 | Required |
| [Better Combat](https://www.curseforge.com/minecraft/mc-mods/better-combat-by-daedelus) | 1.9.0 | 1.9.0 | Recommended |
| [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios) | 5.14.1 | – | Optional on Forge: rings, amulets and relics |
| [Trinkets](https://www.curseforge.com/minecraft/mc-mods/trinkets) | – | 3.7.2 | Optional on Fabric: rings, amulets and relics |
| [Skill Tree (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/skill-tree) with Pufferfish's Skills | 1.6.2, 0.19.2 | 1.6.2, 0.19.2 | Optional: the skill tree, see [Skill tree](Skill-Tree) |
| [Combat Roll](https://www.curseforge.com/minecraft/mc-mods/combat-roll) | 1.3.3 | 1.3.3 | Optional: the roll passives of the skill tree |
| [BetterEnd: Before Dawn](https://www.curseforge.com/minecraft/mc-mods/betterend-forge) | 20.0.13 and 20.0.14 | 20.0.14 | Optional: the Amber Lightning Staff. Needs BCLib (tested 20.0.16) and WunderLib: Before Dawn (tested 20.0.1) |
| More RPG Classes – Skill Tree | 1.3.0 (with More RPG Library 2.7.3) | 1.3.0 (with More RPG Library 2.7.3) | Optional: Stormcaller joins its class circle, see [Skill tree](Skill-Tree) |
| LambDynamicLights | – | 4.4.0 | Optional on Fabric: the Ball Lightning gives off light |
| Shaders | Oculus 1.8.0 with Embeddium 0.3.31 | Iris 1.7.6 with Sodium 0.5.13 | Tested with Complementary Unbound (on Fabric also with Euphoria Patches) |

Also tested together with Archers, Paladins, Rogues, Berserker (RPG Series), Ranged Weapon API and JEI on Forge, and
with Jewelry, Relics, Armory (RPG Series), Ranged Weapon API, Critical Strike and JEI on Fabric.

Not tested on 1.20.1: Accessories (with its Curios layer).

**Samurai RPG Class** (tested 1.0.4 and 1.0.5 for Forge 1.20.1, not tested on Fabric): Stormcaller adds its nodes to
Samurai's skill tree tabs, like on 1.21.1. On 1.20.1 Samurai itself needs
[Armory (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/armory-rpg-series): without Armory the world fails to
load ("Failed to load registries", with `samurai_rpg:equipment_set/black_oni.json` and `crimson_moon.json` in the log).
Samurai only adds its Black Oni and Crimson Moon armor when Armory is installed, but always ships their equipment sets,
and Spell Engine on 1.20.1 can't load a set with missing items. This is not caused by Stormcaller.

## Differences for players

- **No mana, runes only.** RunelessRPG only exists for NeoForge 1.21.1. On 1.20.1 every lightning spell costs one
  Lightning Rune, like the Wizards spells. The recipes for Lightning Runes and the runes of the Wizard Merchant are the
  same. Everything this wiki says about mana costs only applies to NeoForge 1.21.1.
- **Amber Lightning Staff:** on both loaders it needs
  [BetterEnd: Before Dawn](https://www.curseforge.com/minecraft/mc-mods/betterend-forge), the 1.20.1 port of Better End
  with files for Forge and Fabric. It has the same mod id (`betterend`) and the same Amber Gem and Aeternium Ingot, so
  the staff, its recipe and its loot work the same.
- **Jewelry and relics:** with [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios) on Forge and
  [Trinkets](https://www.curseforge.com/minecraft/mc-mods/trinkets) on Fabric, the same slots as on 1.21.1:

  | | Ring | Necklace | Relic |
  |---|---|---|---|
  | Forge, Curios API | `ring` | `necklace` | `spell_trinket` |
  | Fabric, Trinkets | `hand/ring` | `chest/necklace` | `spell/trinket` |

  On Fabric all three slots come from Spell Engine's built-in Trinkets data (`trinkets_compat`), Stormcaller has no
  slot data of its own. Without a slot mod there are no rings, amulets and relics. See
  [Jewelry and relics](Jewelry-and-Relics).
- **Dynamic light only on Fabric:** with LambDynamicLights the Ball Lightning lights up its surroundings, like on
  1.21.1. On Forge 1.20.1 there is no dynamic lights mod that reads this, so the ball gives off no light there.
- **Shaders:** on Forge tested with Oculus (Iris for Forge), on Fabric with Iris and Sodium, both with Complementary
  Unbound. The storm cloud and the Storm Elemental switch to their shader look like on 1.21.1.
- Everything else is the same on both loaders: spells and their values, shock, robes and set bonuses, weapons, the
  Stormbringer Staff with its 3D model, jewelry and relics, loot, trades, advancements, the skill tree (Class Skills tab,
  Weapon Skills tab, separate tab, More RPG Classes) and the built-in resource pack Stormcaller_Original_Armor.

## Differences for pack makers

### Config files

Since 0.5.0+1.20.1 the config files are the same as on 1.21.1, on Forge and on Fabric, see [[Configuration]]:

| What | All versions since 0.5.0 | Forge 1.20.1 up to 0.4.1+1.20.1 |
|---|---|---|
| Server config | `config/stormcaller/server.json`, one file for all worlds | TOML, per world: `<world>/serverconfig/stormcaller-server.toml`; defaults for new worlds: `defaultconfigs/stormcaller-server.toml` |
| Client config | `config/stormcaller/client.json` | `config/stormcaller-client.toml` |
| The five other JSON configs | `config/stormcaller/` | `config/stormcaller/` (same) |

The operations in the JSON configs and in attribute modifiers of spell files have the 1.20.1 names on both loaders:
`ADDITION`, `MULTIPLY_BASE` and `MULTIPLY_TOTAL` (on 1.21.1: `ADD_VALUE`, `ADD_MULTIPLIED_BASE`,
`ADD_MULTIPLIED_TOTAL`).

The server config used to be one file per world on Forge 1.20.1. Now it is one file for all worlds, like the configs of
Spell Engine and Wizards. Server values take effect on `/reload`, client values on F3+T, like on 1.21.1.

**Moving from 0.4.1+1.20.1 (Forge).** Stormcaller takes your old values over by itself:

- On the first start, as long as `server.json` does not exist: from `config/stormcaller-server.toml`, else from
  `defaultconfigs/stormcaller-server.toml`. A file in `defaultconfigs/` stays where it is; the log says it is no longer
  used.
- When you open the first world that still has `serverconfig/stormcaller-server.toml`: on Forge 1.20.1 that file was
  the one that counted, so its values override `server.json`, and the file is renamed to
  `stormcaller-server.toml.migrated`. The log lists every value that changed. A file
  `config/stormcaller/server_world_toml_taken_over.txt` notes this.
- Every other world with such a file is not taken over (`server.json` counts for every world). The log names the file
  and the values that differ on every start; copy them into `server.json` by hand if you want them. To take over the
  file of another world instead, delete `server_world_toml_taken_over.txt`.
- `config/stormcaller-client.toml` becomes `client.json` on the first start of the game, the old file
  `stormcaller-client.toml.migrated`.

The Fabric version started with the JSON files, there is nothing to take over.

### For pack makers

- Ship `config/stormcaller/server.json` (and `client.json` and the five others you changed) instead of
  `defaultconfigs/stormcaller-server.toml`. `defaultconfigs/` is not used anymore.
- Forge: if the values of your `server.json` should win over the old world files of your players, ship
  `config/stormcaller/server_world_toml_taken_over.txt` too. Then no world file is taken over, the log only lists the
  values that differ.
- The built-in packs have different ids on the two loaders:

  | Pack | Forge 1.20.1 | Fabric 1.20.1 |
  |---|---|---|
  | Skill tree datapack (only with Skill Tree) | `builtin/stormcaller_skill_tab` | `stormcaller:skill_tree` |
  | Resource pack Stormcaller_Original_Armor | `mod/stormcaller:resourcepacks/stormcaller_original_armor` | `stormcaller:stormcaller_original_armor` |

- Fabric: Minecraft writes the data packs that are on when `server.properties` is created into its line
  `initial-enabled-packs`. If that file was created before you added Stormcaller (or Skill Tree), `stormcaller:skill_tree`
  is missing there. In a world created after that, the skill tree datapack is then placed above datapacks that were
  already in the world folder, so they don't replace its files. Add `stormcaller:skill_tree` to `initial-enabled-packs`
  (or let a new `server.properties` be written) if a world datapack should replace `class_branch.json` or
  `weapon_branch.json`. Existing worlds and datapacks added later are not affected.

### Datapacks

| What | 1.21.1 | 1.20.1 (Forge and Fabric) |
|---|---|---|
| `pack_format` in `pack.mcmeta` | 48 | 15 |
| Recipes | `data/<namespace>/recipe/` | `data/<namespace>/recipes/` |
| Advancements | `data/<namespace>/advancement/` | `data/<namespace>/advancements/` |
| Item tags | `tags/item/` | `tags/items/` |
| Entity type tags | `tags/entity_type/` | `tags/entity_types/` |
| Loot tables | `loot_table/` | `loot_tables/` |
| Spells, spell tags, equipment sets | `data/<namespace>/spell/`, `tags/spell/`, `equipment_set/` | the same |
| Conditions in recipes and advancements | `neoforge:mod_loaded` (NeoForge), `fabric:load_conditions` (Fabric) | `forge:mod_loaded` (Forge), `fabric:load_conditions` (Fabric) |

- The files of the skill tree datapack have the same paths on all versions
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
- The Forge jar contains MixinExtras (MIT), which Forge 1.20.1 does not bring itself. The Fabric version uses the copy
  that comes with Fabric Loader. See [[Credits]].
