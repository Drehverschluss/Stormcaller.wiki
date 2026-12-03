# Loot, trades and advancements

![Loot and trades](https://raw.githubusercontent.com/Drehverschluss/Stormcaller/main/docs/images/0.3.0/10-loot-haendler.png)

## Loot

Stormcaller has no loot tables of its own. Its items are in the **loot tier tags of the RPG Series**, and the loot
config of the RPG Series (`config/rpg_series/loot_equipment_v2.json`) decides which chests and bosses drop which tier.
So lightning items drop wherever the gear of the other schools of that tier drops.

| Loot tag | Stormcaller items |
|---|---|
| `#rpg_series:loot_tier/tier_2_weapons` | Lightning Wand, Lightning Staff |
| `#rpg_series:loot_tier/tier_2_armors` | Lightning Robe (4 pieces) |
| `#rpg_series:loot_tier/tier_3_weapons` | Netherite Lightning Wand, Netherite Lightning Staff |
| `#rpg_series:loot_tier/tier_3_armors` | Netherite Lightning Robe (4 pieces) |
| `#rpg_series:loot_tier/tier_4_weapons` | Amber Lightning Staff (with Better End) |
| `#rpg_series:loot_tier/tier_5_weapons` | Stormbringer Staff |
| `#rpg_series:loot_tier/tier_5_armors` | Stormbringer Upgrade, Stormbringer's Lost Crystal, Stormbringer's Forgotten Crystal |
| `#rpg_series:loot_tier/tier_4_accessories` | Stormheart Signet and Amulet, Thunderstrike Band and Pendant (Curios API or Trinkets) |
| `#rpg_series:loot_tier/tier_1_relics` | Static Lodestone (Curios API or Trinkets) |
| `#rpg_series:loot_tier/tier_2_relics` | Storm Orb (Curios API or Trinkets) |
| `#rpg_series:loot_tier/tier_3_relics` | Caged Ball Lightning (Curios API or Trinkets) |
| `#rpg_series:loot_theme/generic` | Stormbringer Staff, Static Lodestone, Storm Orb, Caged Ball Lightning |

Some vanilla examples with the default loot config:

| Tier | For example |
|---|---|
| Tier 2 weapons and robes | ancient city (robes), bastion treasure (robes), stronghold, rare trial chamber rewards, Warden |
| Tier 3 weapons and robes | bastion treasure (weapons), unique trial chamber rewards (weapons), Wither |
| Tier 4 weapons (Amber Lightning Staff) | end city treasure, Ender Dragon |
| Tier 5 (Stormbringer Staff, template, crystals) | end city treasure, Ender Dragon, Wither, Warden |

Many structure and boss mods are in that config too, and packs often change it.

### Spell scrolls

**Lightning Spell Scrolls** are in the spell tag `#spell_engine:treasure`, so they drop as often as the scrolls of the
other schools (the scroll loot of the RPG Series picks from that pool, in `config/rpg_series/loot_scrolls_v2.json`).

### More lightning loot for lightning players

The RPG Series gives players more loot of their own class (option `class_affiliation_enabled` in the loot config).
The tag `#stormcaller:loot_affiliation/lightning` tells it which items belong to Lightning: staves, wands, lightning
robes, the tier 4 materials, jewelry and relics. A player with a **Tome of Lightning** in the off hand gets them more
often (three times the weight by default).

### Other tags

| Tag | Content |
|---|---|
| `#wizards:staves`, `#wizards:wands` | The lightning staves and wands |
| `#wizards:wizard_robes` | Lightning Robe and Netherite Lightning Robe |
| `#wizards:wizard_runes` | Lightning Rune |
| `#rpg_series:armor_type/magic` | All lightning robes |
| `#rpg_series:weapon_type/damage_staff`, `damage_wand` | The lightning staves and wands |
| `#stormcaller:armor_type/lightning_robes` | All 16 lightning robe pieces |
| `#spell_engine:spell_ring`, `spell_necklace`, `spell_trinket` | Rings, amulets, relics |

New tag entries take effect from the **second start**: the RPG Series caches the loot tags in
`config/rpg_series/tag_cache.json`.

## Wizard Merchant

The Wizard Merchant of Wizards (in the wizard towers of villages) also offers lightning items, made like the frost
offers:

| Level | Offer |
|---|---|
| 1 (Novice) | 8 Lightning Runes for 2 Emeralds |
| 2 (Apprentice) | Lightning Wand for 18 Emeralds |
| 5 (Master) | Enchanted Lightning Staff for about 45 to 59 Emeralds |

![Wizard Merchant](https://raw.githubusercontent.com/Drehverschluss/Stormcaller/main/docs/images/0.3.0/wiki/wizard-merchant.png)

- Like Wizards, there are no robes for sale.
- A merchant picks 2 offers per level from all schools, so each school's offers become a bit rarer.
- Switch: `wizard_merchant` in `config/stormcaller/server.json`, section `trades`. It applies to offers rolled from then on;
  merchants keep the offers they already have.

## Advancements

A chain like the one of each Wizards school, in the "Spells" tab of Spell Engine under "Choose your path":

| Advancement | How |
|---|---|
| Path of Lightning | Create a Tome of Lightning |
| A Spark of Talent | Learn your first Lightning spell (bind one to the tome) |
| Charged Practice | Cast a spell with a Lightning Wand (Spark) |
| Gathering Storm | Cast a spell from the Tome of Lightning |
| Stormcaller (challenge) | Fill a Tome of Lightning (one spell per tier) |

There are no rewards. Every recipe also has a hidden advancement that unlocks it in the recipe book.
