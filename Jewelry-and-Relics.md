# Jewelry and relics

![Jewelry and relics](https://raw.githubusercontent.com/Drehverschluss/Stormcaller/main/docs/images/0.3.0/08-schmuck-relikte.png)

Lightning players get the same kind of rings, amulets and relics as the other schools. They fill the gaps next to
Jewelry (RPG Series) and Relics (RPG Series); none of these mods is needed.

**Only with a slot mod:** [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios) on NeoForge and Forge 1.20.1,
[Trinkets](https://www.curseforge.com/minecraft/mc-mods/trinkets) on Fabric. Without it these items are not registered
at all, and Stormcaller loads without them (the log says "rings, amulets and relics: off"). On NeoForge Accessories
works too, through its Curios compatibility layer.

- All of them are **loot only**, there are no recipes.
- The player gets one ring, one necklace and one relic slot, on both loaders:

| | Ring | Necklace | Relic |
|---|---|---|---|
| NeoForge and Forge, Curios API | `ring` | `necklace` | `spell_trinket` |
| Fabric, Trinkets | `hand/ring` | `chest/necklace` | `spell/trinket` |

- With Curios API Stormcaller gives the player the ring and the necklace slot (Curios creates the slot types but gives them
  to nobody; usually Jewelry does that). The relic slot comes from Spell Engine.
- On Fabric all three slots come from Spell Engine's built-in Trinkets data (`trinkets_compat`), Stormcaller has no slot
  data of its own. The items are in the tags `#spell_engine:spell_ring`, `spell_necklace` and `spell_trinket`. More ring
  slots only come from other mods or datapacks, like with Curios.
- Two equal rings both count. In the hand they do nothing.

## Rings and amulets

| Item | Slot | Lightning Spell Power | Shock Chance | Third value |
|---|---|---|---|---|
| Stormheart Signet | ring | +8 % | +3 % | +3 % Spell Haste |
| Stormheart Amulet | necklace | +8 % | +3 % | +3 % Spell Haste |
| Thunderstrike Band | ring | +8 % | +3 % | +10 % Spell Critical Damage |
| Thunderstrike Pendant | necklace | +8 % | +3 % | +10 % Spell Critical Damage |

Two unique pairs: **Stormheart** for speed, **Thunderstrike** for impact. Values in `config/stormcaller/trinkets.json`.

![Stormheart Signet](https://raw.githubusercontent.com/Drehverschluss/Stormcaller/main/docs/images/0.3.0/wiki/tooltip-stormheart-signet.png)

## Relics

| Relic | Tier | Effect | Chance | Cooldown |
|---|---|---|---|---|
| Static Lodestone | 1 | Static Charge: +15 % Lightning Spell Power and +5 % Shock Chance for 6 s | 5 % per lightning spell hit | 45 s |
| Storm Orb | 2 | Use: Storm Power, +20 % Lightning Spell Power for 10 s | – (use) | 60 s |
| Caged Ball Lightning | 3 | Releases a Ball Lightning (below) | 15 % per lightning spell hit | 30 s |

- "Lightning spell hit" means a damaging hit of an active lightning spell. Hits of the relic's Ball Lightning, Skyfall
  and other passives do not count, so the relics never trigger each other in a chain. The Ball Lightning of the
  Stormbringer Staff is an active spell: its hits count and can trigger the relics (see [[Equipment]]). A relic ball
  started that way triggers nothing either.
- The **Storm Orb** costs nothing (no rune, no mana with RunelessRPG). It shows up in the spell bar with every weapon,
  like the orbs of Relics.
- Relics on cooldown cannot be taken off, like those of Relics.

![Storm Orb](https://raw.githubusercontent.com/Drehverschluss/Stormcaller/main/docs/images/0.3.0/wiki/tooltip-storm-orb.png)

### Ball Lightning

The passive of the Caged Ball Lightning:

- The ball appears 1.5 blocks in front of you and drifts **straight towards the enemy that was hit** at 2 blocks per
  second, for 10 s. It is not homing.
- Every 0.5 s it strikes up to **3 enemies within 4 blocks** (nearest first, free line of sight needed) for
  0.15 × Lightning Spell Power, 10 % shock chance.
- Enemies it passes through take 0.5 × Lightning Spell Power once, 25 % shock chance.
- It goes through enemies, stops at walls and keeps striking there.
- Only one relic ball per player at a time. Its cooldown is not shortened by Spell Haste. It ends when you die, log out
  or change dimension.
- The Stormbringer Staff casts the same ball as an active spell; its balls are counted apart (see [[Equipment]]).
- It picks its targets by the same rules as Spell Engine's area spells: animals yes (with the default
  `player_relation_to_passives`), allies, pets and friendly entities no.

Movement, lifetime, pulse, range, target count and spawn distance are in `config/stormcaller/trinkets.json`; chance,
cooldown, damage and shock chance are in the spell files.

![Caged Ball Lightning](https://raw.githubusercontent.com/Drehverschluss/Stormcaller/main/docs/images/0.3.0/wiki/tooltip-caged-ball-lightning.png)

## Where to find them

| Item | Loot tag |
|---|---|
| Stormheart Signet, Stormheart Amulet, Thunderstrike Band, Thunderstrike Pendant | `#rpg_series:loot_tier/tier_4_accessories` |
| Static Lodestone | `#rpg_series:loot_tier/tier_1_relics` |
| Storm Orb | `#rpg_series:loot_tier/tier_2_relics` |
| Caged Ball Lightning | `#rpg_series:loot_tier/tier_3_relics` |

With the default loot config of the RPG Series, for example: the relics of tier 1 in desert and jungle temples,
pillager outposts and the common trial chamber rewards; the Storm Orb in bastion treasure and the rare trial chamber
rewards; the Caged Ball Lightning in the unique trial chamber rewards and from the Ender Dragon and the Wither; the
rings and amulets in end city treasure, the unique trial chamber rewards and from the Warden. See
[Loot, trades and advancements](Loot-Trades-and-Advancements).
