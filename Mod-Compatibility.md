# Mod Compatibility

As of **0.6.16** BiomeLords doesn't touch the player inventory grid at all, so inventory mods and Valheim 1.0's purchasable Haldor rows work exactly as they would without it. The one window it does move is the chest window, below. Everything else (Lords, trophies, blessings, powers, boss scaling) is self-contained.

## Moving the chest window

Whenever a chest or other container is open, its window can be **dragged anywhere on screen**.

Click and hold anywhere on the storage window that **isn't an item slot** — the backdrop, the header, the weight readout — and drag. The whole window moves as one piece. Item slots keep their normal behaviour, so you can still click and drag items around without accidentally shoving the window.

Let go and the position is saved. It's remembered when you reopen the chest, and across logging out and back in.

By default the storage window sits where vanilla puts it. *(Up to 0.6.15 the default was two rows lower, to make room for the old Featherweight rows. An existing config keeps whatever value it already has, so set `StorageUiOffsetRows` to `0` or drag the window if you'd like it back up.)*

Two settings control this, under the `UI` section of the config. They're **local to you** — a server never overwrites them, and every player on a server keeps their own window position.

| Setting | Default | What it does |
|---|---|---|
| `StorageUiOffsetColumns` | `0` | Horizontal position, in inventory cell widths from the vanilla spot. Positive = right. |
| `StorageUiOffsetRows` | `0` | Vertical position, in inventory row heights below the vanilla spot. Positive = down. |

Both are measured in inventory cells rather than pixels, so a given setting looks the same at any UI scale or resolution. Setting both to `0` puts the window exactly where vanilla puts it. Edits made in a config manager apply immediately, without reopening the chest.

> **Changed in 0.6.5.** BiomeLords used to detect ComfyQuickSlots and shift the chest window automatically to work around it. That detection is gone — the window is now positioned purely by your own setting, and dragging works the same way regardless of what else you have installed.

> **Fixed in 0.6.12.** Before this the window could only be dragged around the upper part of the screen — pull it lower and it crept back up under your cursor. It now goes wherever you drop it, and is only nudged back if you genuinely leave it hanging off the edge.

## Lost Scrolls II — shares the chest window

**Lost Scrolls II** shows its companion inventory in the **same window** BiomeLords lets you drag, and it has its own drag-to-move for that window. To stop the two from fighting over it, Lost Scrolls **hands the window over to BiomeLords whenever BiomeLords is installed** — its own positioning switches itself off and logs `container-panel positioning: OFF (… BiomeLords=True)`.

What that means for you:

- With both mods installed, the chest window **and** the companion inventory are positioned by BiomeLords' `StorageUiOffsetColumns` / `StorageUiOffsetRows` settings and by dragging, exactly as described above. Lost Scrolls' own `ContainerPanelOffset` setting is ignored.
- If the companion inventory ever misbehaves when dragged, the fix is on the BiomeLords side (0.6.12 was exactly that).
- Remove BiomeLords and Lost Scrolls takes the window back with its own settings.

## Valheim 1.0 and Jotunn

BiomeLords **0.6.11 or newer** is required on Valheim 1.0; older builds load but most of their hooks silently switch off and the log fills with errors every respawn.

BiomeLords **0.6.12 or newer requires Jotunn 2.30.1 or newer** — Jotunn 2.30 is the release that was updated for Valheim 1.0. Thunderstore installs it automatically as a dependency; if you manage mods by hand, update Jotunn alongside BiomeLords.

If you're still on Jotunn 2.29.x with Valheim 1.0, you'll see `No suitable constructor for Terminal.ConsoleCommand found` a few times at startup and BiomeLords' admin commands (`biomelords_intrinsic`, `biomelords_tame_time` and friends) won't exist. That's a Jotunn limitation affecting every mod that uses it — nothing else in BiomeLords is affected — and updating Jotunn fixes it.

## Inventory mods — PackPanel, ComfyQuickSlots, ExtraSlots, AzuExtendedPlayerInventory

All fully compatible as of **0.6.16**. Up to 0.6.15 the Fallen Valkyrie Lord's Featherweight blessing added two rows to your inventory, and each of these mods needed special handling to stop the two from fighting over the grid. Featherweight has been replaced by **Chooser's Reprieve** (see [Blessings](Blessings)), and BiomeLords no longer adds, resizes or fills any inventory rows, so these mods own your inventory outright.

If you were blessed with Featherweight, the first login on 0.6.16 puts anything left in its extra rows into a cargo crate at your feet. With **PackPanel** installed, PackPanel places those items itself instead.

## Everything else

BiomeLords requires **Jotunn** and **BepInEx 5**.

It's marked `EveryoneMustHaveMod` with **minor** version strictness — every player on a server needs BiomeLords installed, and their major/minor version must match the server's. Patch versions can differ.

**If you join a server that doesn't have BiomeLords, you are turned away at the connect screen.** This is deliberate, and it is safe: you never spawn in, and nothing on your character or on that server's world is touched. Instead of the usual "connection failed" box you get Jötunn's mod-compatibility window, which lists BiomeLords (and Jötunn) under **Additional Mods Loaded** — worded as "was not loaded on the server". The wording is aimed at the other direction, but the meaning for you is simply that this server can't take a BiomeLords client. Either the server admin installs the mod, or you switch to a mod profile without BiomeLords to play there.

The same window appears, naming a version instead, when the server *does* have BiomeLords but a different **major.minor** — 0.6.x and 0.7.x can't mix. Two different 0.6.x builds can connect to each other, though see the version note below for why that's still worth avoiding.

### Valheim 1.0's purchasable inventory rows

Rows you buy from Haldor work exactly as in vanilla. BiomeLords doesn't add or remove inventory rows as of 0.6.16.

Because it uses **only vanilla assets** — every Lord is a scaled, tinted clone of a creature already in the game — it doesn't ship models, textures, or asset bundles, so it can't collide with mods that replace those.
