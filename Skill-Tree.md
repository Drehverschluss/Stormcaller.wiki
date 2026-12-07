# Skill tree

**Only with [Skill Tree (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/skill-tree)** (it brings
Pufferfish's Skills). Without Skill Tree there are no Stormcaller nodes.

Since 0.4.0, Stormcaller adds its nodes to the tabs of Skill Tree while they load:

- the **Stormcaller branch** in the **Class Skills** tab, as a class next to the others,
- three **Lightning Bolt nodes** in the **Weapon Skills** tab, like the staves of the other schools.

Where the branch goes is set with `mode` in `config/stormcaller/server.json`, section `skill_tree` (see [[Configuration]]):

| Mods | `mode` | Stormcaller branch | Lightning Bolt nodes |
|---|---|---|---|
| Skill Tree | `class_tree` (default) or `auto` | Class Skills tab | Weapon Skills tab |
| Skill Tree | `own_tab` | Separate Stormcaller tab | Weapon Skills tab |
| + More RPG Classes – Skill Tree | `class_tree` (default) | Its class circle | Its Weapon Skills tab |
| + More RPG Classes – Skill Tree | `auto` or `own_tab` | Separate Stormcaller tab | none |
| + Samurai RPG Class | `class_tree` or `auto` | Class Skills tab (next to the Samurai) | Weapon Skills tab (next to the katana) |

`"weapon_skills": false` turns the Lightning Bolt nodes off.

## Class Skills tab

Stormcaller is the **ninth class** in the circle of the Class Skills tab, between Archer and Arcane. In that tab you can
take **one class** only, so you choose Stormcaller or one of the others. The branch uses the points of the Class Skills
tab: at most **13 points**, which is exactly one path from the root to the end.

![Class Skills tab](https://raw.githubusercontent.com/Drehverschluss/Stormcaller/main/docs/images/0.4.0/09-skilltree-class.png)

To make room, all branches of the circle are spread out evenly again and move a little further out (only their
positions change, no ids or saved nodes). With `"class_tree_layout": "gap"` the other branches stay where they are and
the Stormcaller branch starts further out between two of them.

![The whole circle with nine branches](https://raw.githubusercontent.com/Drehverschluss/Stormcaller/main/docs/images/0.4.0/wiki/skill-tree-class-overview.png)

## The Stormcaller branch

- **28 nodes**, each costs 1 point. You can spend at most **13 points**, which is exactly one path from the root to the
  end.
- At each step you choose one of two sides; the other side is closed then. The same goes for the two modifiers of
  each spell upgrade.
- The spell upgrades change the spells of the Tome of Lightning.
- The branch is the same in the Class Skills tab and in the separate tab. In the Class Skills tab of Skill Tree the
  passives sit next to the boosts, like in the other branches there.

| Step | Side A | Side B |
|---|---|---|
| Root: Path of the Storm | +1 % Lightning Spell Power | |
| Passive 1 | Forked Spark | Galvanic Rush |
| Boost: Storm Attunement | +1 % Lightning Spell Power | |
| Tier 2 spell | Improved Chain Lightning, then Long Arc or Conductive Chain | Improved Lightning Nova, then Thunderclap or Quick Discharge |
| Boost: Storm Attunement | +1 % Lightning Spell Power | |
| Passive 2 (needs Combat Roll) | Static Trap | Charged Roll |
| Tier 3 spell | Improved Static Shield, then Lasting Charge or Arc Retort | Improved Lightning Strike, then Double Strike or Charged Ground |
| Boost: Storm Attunement | +1 % Lightning Spell Power | |
| Passive 3 | Eye of the Storm | Storm Ward |
| Tier 4 spell | Improved Thunderstorm, then Static Rain or Rolling Thunder | Improved Storm Elemental, then Twin Storms or Chain Conductor |

### Passives

| Passive | Effect |
|---|---|
| Forked Spark | Lightning spell hits have a 20 % chance to fork to the nearest other enemy within 6 blocks for 0.3 × Lightning Spell Power (10 % shock chance). At most once per second |
| Galvanic Rush | Lightning spell hits have a 15 % chance to give you +5 % movement speed for 4 s, stacking up to 3 times |
| Static Trap | When you roll, a static field stays behind for 4 s: 0.25 per second to enemies within 2.5 blocks, 25 % shock chance. Cooldown 4 s |
| Charged Roll | When you roll, your next lightning spell hit within 3 s is sure to shock |
| Eye of the Storm | Casting a lightning spell has a 15 % chance to make your next lightning spell within 6 s instant. Cooldown 10 s |
| Storm Ward | Casting a lightning spell has a 10 % chance to give you Storm Ward for 6 s: it absorbs 2 × (1 + ⌊0.2 × Lightning Spell Power⌋) damage, and melee attackers may be shocked (50 %) while it holds. Cooldown 15 s |

- Eye of the Storm makes the spells in the tag `#stormcaller:eye_of_the_storm` instant: Spark, Lightning Bolt, Chain
  Lightning, Lightning Nova and Lightning Strike.
- **Static Trap and Charged Roll need [Combat Roll](https://www.curseforge.com/minecraft/mc-mods/combat-roll).** Without
  it they can still be taken, but they never trigger; their tooltip shows a red note.

### Spell upgrades

| Spell | Upgrade | Modifier A | Modifier B |
|---|---|---|---|
| Chain Lightning | +10 % damage | **Long Arc**: jumps to targets up to 4 blocks farther away (8 → 12) | **Conductive Chain**: every hit rolls twice for a shock, a hit still shocks at most once (20 % → 36 %) |
| Lightning Nova | Radius +1 (6 → 7) | **Thunderclap**: stun 0.5 s longer (1.5 → 2), bosses are slowed 0.5 s longer | **Quick Discharge**: cooldown −3 s (10 → 7) |
| Static Shield | Cooldown −5 s (30 → 25) | **Lasting Charge**: lasts 4 s longer (8 → 12) | **Arc Retort**: the counter-strike also arcs to one more enemy within 4 blocks |
| Lightning Strike | Radius 3 → 4 | **Double Strike**: half a second later a second bolt strikes the same spot | **Charged Ground**: the ground stays charged for 3 s, 0.2 per second to enemies within 3 blocks, 20 % shock chance |
| Thunderstorm | +10 % damage (0.28 → 0.308) | **Static Rain**: every hit slows by 30 % for 1.5 s, bosses by 15 % | **Rolling Thunder**: every third hit of a cloud strikes twice as hard |
| Storm Elemental | Lasts 5 s longer (30 → 35) | **Twin Storms**: summons a second elemental | **Chain Conductor**: the elemental also casts Chain Lightning, at most every 8 s |

The skill tree upgrades and the tier 4 set bonuses do not overlap: Fulgurite gives Chain Lightning one more jump, and
Stormweave makes the Thunderstorm longer and larger.

## Weapon Skills tab

Lightning Bolt gets three nodes, like the staves of Arcane, Fire and Frost: a fixed node and a choice of two. They sit
above the Fire and Frost staves and use the points of the Weapon Skills tab (at most 6 there, shared by all weapons).

![Weapon Skills tab](https://raw.githubusercontent.com/Drehverschluss/Stormcaller/main/docs/images/0.4.0/09-skilltree-weapon.png)

| Node | Effect |
|---|---|
| **Lightning Staff Specialisation** (fixed) | Lightning Bolt deals 5 % more damage |
| **Arc Jump** (choice) | Lightning Bolt jumps to 1 more target |
| **Static Burst** (choice) | Every Lightning Bolt hit discharges into the other enemies within 1.5 blocks of the target, for 0.15 × Lightning Spell Power each |

- **Arc Jump** is the pick against spread-out groups (in my tests about +35 to +45 % damage against 10 spread-out
  targets, as much as the extra Frostbolt bounce of Skill Tree with the ricochet fix).
- **Static Burst** is the pick against tight groups (about +35 to +40 % against 3 close targets). It deals the same damage up
  to the edge of the 1.5 blocks and never hits the target of the bolt itself. It has no shock chance of its own; like any
  lightning damage it can still shock with your Shock Chance (see [[Shock]]). Against enemies that stand further apart
  it does nothing.
- They work with **every staff that casts Lightning Bolt** (Lightning Staff, Netherite Lightning Staff, Amber Lightning
  Staff, Stormbringer Staff), not with the wands (Spark).
- The root icon is the Lightning Staff, the two choices use the Lightning Bolt icon.

## With More RPG Classes – Skill Tree

More RPG Classes – Skill Tree has its own, larger class circle and its own Weapon Skills tab.

- **`"mode": "class_tree"` (default):** the Stormcaller branch goes into its circle (between Frost and Air, 20 branches),
  the Lightning Bolt nodes go into its Weapon Skills tab, next to the wands.
- **`"mode": "auto"` or `"own_tab"`:** Stormcaller keeps its separate tab (see below), and there are no Lightning Bolt
  nodes in the Weapon Skills tab.

## With Samurai RPG Class

Samurai RPG Class brings its own versions of the Class Skills and Weapon Skills tabs. Stormcaller adds its nodes there
the same way: ten classes in the circle, and the Lightning Bolt nodes next to the katana. This also works together with
More RPG Classes.

## Separate Stormcaller tab

With `"mode": "own_tab"`, and with More RPG Classes and `"mode": "auto"`, Stormcaller has its own tab **"Stormcaller"**
with the same 28 nodes, as up to 0.3.0. It is also used when the branch cannot be added to the Class Skills tab (see
[If something goes wrong](#if-something-goes-wrong)).

![Separate Stormcaller tab](https://raw.githubusercontent.com/Drehverschluss/Stormcaller/main/docs/images/0.3.0/wiki/skill-tree.png)

### Lock against the class tab

In the separate tab, Stormcaller counts as a class of its own:

- A player who has a class (any node) in the Class Skills tab **cannot take the Stormcaller root**, and a player with the
  Stormcaller root cannot take a class. The locked root is shown gray, with a note in its tooltip and a toast.
- Without the lock a player could fill both tabs and have twice the points.
- Players who already have both keep them.
- Leftover Stormcaller nodes in the Class Skills tab (see below) do not count as another class.
- Switch it off with `"class_lock": false` in `server.json`, section `skill_tree` (see [[Configuration]]).
  In the Class Skills tab itself the lock is not needed, there you can only take one class anyway.

## Switching between the tabs

Pufferfish's Skills keeps nodes of tabs that are not loaded in the saved data. So when the Stormcaller branch moves,
Stormcaller cleans up after every login and `/reload`:

| What happened | What Stormcaller does | Chat message |
|---|---|---|
| The branch is now in the Class Skills tab (e.g. a world from 0.3.0) | Nodes in the separate tab are reset; their points can be spent again. The experience of the separate tab stays saved | "Stormcaller is now part of the Class Skills tab. Nodes reset in the Stormcaller tab: n. …" |
| The branch is now in the separate tab on purpose (`mode` changed, or More RPG Classes added while `"mode": "auto"`) | Stormcaller nodes in the Class Skills tab are reset. The experience of the separate tab is raised once to that of the Class Skills tab (it never adds up) | "Stormcaller has its own tab again. Stormcaller nodes reset in Class Skills: n. …" |
| The Lightning Bolt nodes are off on purpose (`"weapon_skills": false`, More RPG Classes without `class_tree`) | Our nodes in the Weapon Skills tab are reset | "Lightning Bolt nodes were removed from Weapon Skills: n. …" |

- Points are never lost: they are counted from the nodes you have, so reset nodes give their points back.
- A change of `mode`, `class_tree_layout` or `weapon_skills` applies after `/reload` or a restart.
- Configs that already have a `mode` keep it. Configs from 0.3.0 get `mode = "class_tree"`, so worlds with More RPG
  Classes move into its circle on the first start with 0.4.0.

## If something goes wrong

Stormcaller checks the changed tab with the parser of Pufferfish's Skills before it is used. If something does not fit
(another pack already uses one of the ids, broken data, no room in the circle), the original tab loads unchanged and the
log says why:

- **Class Skills tab:** the separate Stormcaller tab is used instead.
- **Weapon Skills tab:** it loads without the Lightning Bolt nodes. The class branch is not affected.

This is not a switch on purpose: **nodes you took stay saved** and are back as soon as the problem is fixed. Meanwhile
the separate tab can be used normally. If you take the Stormcaller root there, that node is removed again once the
branch is back in the Class Skills tab. If you take **another class** in the Class Skills tab during that time, your
Stormcaller nodes in the Class Skills tab are reset after the fix, with a chat message ("You took another class in Class
Skills while Stormcaller had its own tab. …"), because only one class is allowed there.

## Respec

The **Orb of Oblivion** of Skill Tree resets the Class Skills tab, the Weapon Skills tab and the separate Stormcaller tab
together. Effects that are running end with their duration.

## For pack makers

- **Place of the class branch:** `data/stormcaller/stormcaller_skill_tree/class_branch.json`: the place in each circle
  (`after` / `before` a root), the room between branches (`min_node_distance`, `min_line_distance`), how far the branches
  may move out (`max_shift`), and the places of the nodes for the circle of Skill Tree and the one of More RPG Classes.
  Titles, texts, icons and rewards come from the separate tab (`definitions.json`).
- **Lightning Bolt nodes:** `data/stormcaller/stormcaller_skill_tree/weapon_branch.json`: their definitions, links and
  the rule for their place (near which roots, how far from other nodes).
- **Values of the Lightning Bolt nodes:** the spell files `data/stormcaller/spell/weapon_lightning_root.json`,
  `weapon_lightning_jump.json` and `weapon_lightning_burst.json` (see [Changing spell values](Changing-Spell-Values)).
- Both layout files are in the built-in datapack `resourcepacks/skill_tree`, which only loads with Skill Tree. Replace
  them with a datapack or KubeJS; they are read on every load and `/reload`. Datapack id: `mod/stormcaller:resourcepacks/skill_tree`
  on NeoForge, `stormcaller:skill_tree` on Fabric (on Forge 1.20.1 `builtin/stormcaller_skill_tab`, on Fabric 1.20.1 also
  `stormcaller:skill_tree`, see [Minecraft 1.20.1](Minecraft-1.20.1#for-pack-makers)).
- The separate tab is in the same datapack, under `data/stormcaller/puffish_skills/categories/stormcaller/`. Datapacks and
  KubeJS can replace single files there.
- A pack that changes the Class Skills or Weapon Skills tab still gets the Stormcaller nodes, as long as the result is
  valid. Otherwise the tab loads without them (see [If something goes wrong](#if-something-goes-wrong)), with a line in
  the log.
- If any datapack for Pufferfish's Skills has an error, Pufferfish's Skills loads no category at all, also not the
  Stormcaller one.
- **Commands:** do not reset and unlock nodes in the same tick (for example `puffish_skills skills reset` and `… unlock`
  in one function). Pufferfish's Skills then fails while it sends the tab, and the player is disconnected. Run the unlock
  a tick or two later, e.g. with `schedule function … 2t`.
