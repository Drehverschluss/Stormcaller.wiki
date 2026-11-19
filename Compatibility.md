# Compatibility

The tables on this page are for NeoForge 1.21.1. For Forge 1.20.1 see the section [Forge 1.20.1](#forge-1201) below.

## Required

| Mod | Version | Note |
|---|---|---|
| NeoForge | 21.1.265 or newer | Minecraft 1.21.1 |
| [Wizards (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/wizards) | 3.1.3 or newer | Stormcaller is an addon to it; brings Runes, Armor Model API and Structure Pool API |
| [Spell Engine](https://www.curseforge.com/minecraft/mc-mods/spell-engine) | 1.10.9 or newer | Spells, spell book, binding, loot of spell scrolls |
| [Spell Power Attributes](https://www.curseforge.com/minecraft/mc-mods/spell-power) | 1.6.0 or newer | The lightning school (`spell_power:lightning`), its attribute, damage type and the Energize enchantment |
| [Armor Model API](https://www.curseforge.com/minecraft/mc-mods/armor-model-api) | 1.1.0 or newer | Models of the robes |

The versions are the ones I tested with; they are the lower limits in the mod file.

**Client and server need the same Stormcaller version.** Install it on the server and on every client.

## Optional

| Mod | Tested version | What it adds |
|---|---|---|
| [Better Combat](https://www.curseforge.com/minecraft/mc-mods/better-combat-by-daedelus) | 2.4.0 | Wands one-handed, staves two-handed, proper attacks (recommended) |
| [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg) | 0.1.0 | Mana instead of runes; the lightning spells cost 4 / 5 / 7 / 10 / 14 mana by tier, the Storm Orb and all passives nothing (recommended) |
| [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios) | 9.5.1 | Rings, amulets and relics, see [Jewelry and relics](Jewelry-and-Relics) |
| Accessories with its Curios compatibility layer | 1.1.0-beta.54, layer 0.1.13 | The same items in the Accessories slots |
| [Skill Tree (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/skill-tree) with Pufferfish's Skills | 1.6.1, 0.19.2 | Stormcaller as a class in the Class Skills tab and Lightning Bolt nodes in the Weapon Skills tab, see [Skill tree](Skill-Tree) |
| [Combat Roll](https://www.curseforge.com/minecraft/mc-mods/combat-roll) | 2.0.6 | The roll passives of the skill tree |
| [Better End](https://www.curseforge.com/minecraft/mc-mods/betterend-neoforge) | 21.0.39 | The Amber Lightning Staff and its recipe |

Mods that are not installed are simply skipped: tag entries are optional, the jewelry only exists with Curios, the skill
nodes only load with Skill Tree, and the Amber Lightning Staff only with Better End.

## Other mods

- **Jewelry (RPG Series), Relics (RPG Series)**: Stormcaller's rings and relics fill the lightning gaps next to theirs
  (Jewelry already has citrine rings with lightning power). Neither is needed.
- **More RPG Classes – Skill Tree** (tested 1.3.1): by default Stormcaller joins its class circle and its Weapon Skills
  tab. With `mode = "auto"` or `"own_tab"` Stormcaller keeps its separate tab, locked against the class tab. See
  [Skill tree](Skill-Tree).
- **Samurai RPG Class** (tested 1.0.4): Stormcaller adds its nodes to its versions of the Class Skills and Weapon Skills
  tabs, also together with More RPG Classes. See [Skill tree](Skill-Tree). On Forge 1.20.1 Samurai needs Armory (RPG
  Series), see [Forge 1.20.1](Forge-1.20.1#versions).
- **Other Spell Engine addons**: their lightning damage (`spell_power:lightning`) can shock with your Shock Chance and
  is increased by Shocked.
- **Gearscope**: knows the Lightning school.
- **LambDynamicLights**: the Ball Lightning gives off light (1.21.1 only, there is no such mod for Forge 1.20.1).
- **Jade** and similar: the summons and helper entities have names (Storm Elemental, Thunder Cloud, Ball Lightning,
  Static Field).
- **Spell Engine**: Stormcaller fixes the jumps of fast projectiles with two small mixins (only for its own spells, all
  spells with `fix_ricochet_all_spells`, see [[Configuration]]). Area spells, jumps and the Ball Lightning follow Spell Engine's rules for who is an
  enemy (`player_relations` in `config/spell_engine/server.json5`).

## Shaders

The storm cloud and the Storm Elemental are drawn with own render code. With an Iris shader pack they switch to a solid
look that works with shaders (detected automatically, Iris is not needed). Tested with **Complementary** (Unbound) and
**Euphoria Patches**; other shader packs are not tested. Without shaders nothing changes. On Forge 1.20.1 the same works
with **Oculus** (tested with Complementary Unbound).

## Multiplayer and servers

- Tested on a dedicated server with two players: clouds, the elemental, the Ball Lightning, arcs and shocks are visible
  to everyone.
- The server sends its `stormcaller-server.toml` and the spell files to the clients. The JSON configs in
  `config/stormcaller/` are not sent; keep them equal on server and clients (see [[Configuration]]).
- The Storm Elemental and the storm cloud stay for their full time when their owner dies, logs out or changes dimension,
  like the Frost Elemental and the Fire Wall of Wizards. The Ball Lightning ends right away.

## Forge 1.20.1

There is a version for Forge 1.20.1 with the same content, tested with Forge 47.4.28, Spell Engine 1.10.10, Wizards
3.1.3, Curios API 5.14.1, Skill Tree 1.6.2, Combat Roll 1.3.3, Better Combat 1.9.0 and BetterEnd: Before Dawn 20.0.13.
The tested versions of all mods, what is different and the other paths for pack makers are on the page
[Forge 1.20.1](Forge-1.20.1). NeoForge 1.20.1 is not supported.
