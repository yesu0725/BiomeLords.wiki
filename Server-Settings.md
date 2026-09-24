# Server Settings

All settings live in `BepInEx/config/com.taeguk.BiomeLords.cfg`, generated on first launch.

**Almost everything here is admin-only and server-authoritative.** On a dedicated server the server's values are pushed to every client, and clients cannot override them locally. The one exception is the `UI` section, which is a local per-player preference.

Most settings apply immediately. The two recipe settings need a restart, and are marked below.

## General

| Key | Default | What it does |
|---|---|---|
| `GlobalLordDefeats` | `false` | When `false`, each player's Lord progression is tracked individually — only *your* kills raise *your* scaling tier. When `true`, any Lord kill on the server advances scaling for everyone. See [How Difficulty Scales](How-Difficulty-Scales). |
| `EnableKillTracking` | `true` | Master switch for kill counting. Turning it off freezes counters without losing existing progress. |
| `DebugLogging` | `false` | Verbose logging for kill tracking and summon checks. Very noisy — leave off in normal play. |
| `ShowCropGrowTimes` | `false` | Debug aid: planted crops show their remaining grow time in hover text. |

## Blessings

| Key | Default | What it does |
|---|---|---|
| `ChargesPerTrophy` | `5` | How many times a mounted trophy can grant its blessing before crumbling to dust. |
| `FisherBoonBonusFishChance` | `0.25` | Fisher's Boon: chance (0–1) of a bonus fish on pickup. |
| `FisherBoonBaitSaveChance` | `0.50` | Fisher's Boon: chance (0–1) that a cast doesn't consume bait. |
| `HearthMasterMultiplier` | `2.0` | Hearth Master: multiplier on food buff duration. `2.0` = twice as long. |
| `RefinersTouchChance` | `0.5` | Refiner's Touch: chance (0–1) of a bonus output when a nearby refiner finishes a job. |
| `FallerValkyrieWeightCap` | `1000` | Featherweight: the raised carry-weight cap. Below this there's no encumbrance penalty at all. |
| `FallerValkyrieExtraRows` | `2` | Featherweight: extra inventory rows while the blessing is active (8 slots each). Set `0` to disable the extra-rows half entirely. |
| `FimbulHideSnowShedRadius` | `30` | Fimbul Hide: radius in metres within which your building pieces shed snow buildup (Deep North only). `0` turns shedding off; the deep-snow walking immunity stays. |

> Raising `FallerValkyrieExtraRows` above `2` means the chest window's default position no longer clears the extra rows — players should raise `StorageUiOffsetRows` to match, or just drag the chest window down. See [Mod Compatibility](Mod-Compatibility). The same applies to players who have bought inventory rows from Haldor in Valheim 1.0: those rows count on top of the default four, so a player with two bought rows and this setting at `2` has a grid four rows taller than vanilla's.

> Lowering `FallerValkyrieExtraRows` while players have items in the extra rows is safe: on their next login the surplus is packed into a cargo crate at their feet rather than lost. Rows players bought from Haldor are never affected by this setting.

> `FallerValkyrieExtraRows` is ignored when Shudnal ExtraSlots or AzuExtendedPlayerInventory is installed — those mods own the inventory grid.

## Forsaken Powers

| Key | Default | What it does |
|---|---|---|
| `ValkyrieRallyRadius` | `20` | Valkyrie's Rally: radius in metres within which players are fully restored. |
| `ValkyrieRallyRestedSeconds` | `1200` | Valkyrie's Rally: duration of the Rested buff granted, in seconds. `1200` = 20 minutes. |
| `PetrifyDuration` | `6` | Petrify: seconds the stone skin lasts before it shatters. |
| `PetrifyShatterRadius` | `8` | Petrify: radius in metres of the shatter burst. |
| `PetrifyShatterDamage` | `80` | Petrify: frost damage dealt to every hostile inside the shatter radius. |

## Kill requirements

Section `KillRequirements`, one key per Lord — how many kills before the Horn will summon it.

| Key | Default |
|---|---|
| `neck_lord` | `20` |
| `greydwarf_lord` | `30` |
| `draugr_lord` | `25` |
| `fenring_lord` | `20` |
| `lox_lord` | `10` |
| `seeker_lord` | `20` |
| `faller_valkyrie_lord` | `25` |
| `gammeltroll_lord` | `20` |

## Per-Lord difficulty

Three sections, one key per Lord:

- **`LordStats.BaseHealth`** — that Lord's base health at its own tier, before the automatic tier scaling. Defaults to the health of the biome's vanilla boss (Neck Lord 500 … Gammeltroll Lord 47000). Set it to any number you like; `0` or below means "use the default".
- **`LordStats.HealthMultiplier`** — multiplier on that Lord's tier-scaled health (default `1.0`). `2.0` = twice as tough, `0.5` = half.
- **`LordStats.DamageMultiplier`** — multiplier on that Lord's resolved damage (default `1.0`). Same scale.

These stack on top of the automatic tier scaling, so they're the right knob for tuning a specific Lord that feels off for your group without disturbing the progression curve.

Lord IDs are the same as in the kill-requirements table above.

## Recipes

Both take a comma-separated list of `ItemPrefab:Amount` pairs, using vanilla prefab names. An amount of `0` or less skips that requirement. **Both require a server restart to take effect.**

| Section | Key | Default |
|---|---|---|
| `LordsHorn` | `Recipe` | `NeckTail:5,TrophyDeer:1,Bronze:1` |
| `Hall` | `Recipe` | `Stone:40,FineWood:20,Flint:10,SurtlingCore:3` |

`Hall.Recipe` is the build cost of the **Lord's Pedestal**. If a recipe string is malformed, BiomeLords logs a warning and falls back to the default rather than failing to load.

## UI — local, not server-synced

The only section that is **not** admin-only. Each player keeps their own values, and a server never overwrites them. See [Mod Compatibility](Mod-Compatibility) for the full explanation.

| Key | Default | What it does |
|---|---|---|
| `StorageUiOffsetColumns` | `0` | Horizontal position of the chest/storage window, in inventory cell widths from vanilla. Positive = right. |
| `StorageUiOffsetRows` | `2` | Vertical position of the chest/storage window, in inventory row heights below vanilla. Positive = down. |

Both are rewritten automatically when a player drags the storage window, so most people will never edit them by hand.

## Admin console commands

Enable the console with `F5` (developer mode required).

### `biomelords_intrinsic`

Live-tune a Lord's damage for the current session, without a restart. Changes take effect immediately on every live instance of that Lord.

```
biomelords_intrinsic                        # list all Lords and current values
biomelords_intrinsic fenring_lord 0.40      # set a value
biomelords_intrinsic fenring_lord reset     # reset one Lord
biomelords_intrinsic reset                  # reset everything
```

Session-only — the next launch starts from the baked defaults. Use `LordStats.DamageMultiplier` for a permanent change.

### `biomelords_tame_time [radius]`

Lists every untamed tameable creature within `radius` (default 10 m), showing name, distance, remaining tame time, and percent tamed. Handy for verifying the Pack Whisperer blessing's taming-speed bonus is actually applying.
