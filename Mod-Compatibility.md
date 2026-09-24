# Mod Compatibility

BiomeLords touches the player inventory in exactly one place — the **Featherweight** blessing's two extra rows — so that's where it can meet other mods. (Valheim 1.0's own purchasable Haldor rows are handled: they form your baseline and Featherweight stacks below them — see [Blessings](Blessings).) Everything else (Lords, trophies, blessings, powers, boss scaling) is self-contained.

## Moving the chest window

Whenever a chest or other container is open, its window can be **dragged anywhere on screen**.

Click and hold anywhere on the storage window that **isn't an item slot** — the backdrop, the header, the weight readout — and drag. The whole window moves as one piece. Item slots keep their normal behaviour, so you can still click and drag items around without accidentally shoving the window.

Let go and the position is saved. It's remembered when you reopen the chest, and across logging out and back in.

By default the storage window sits **two rows lower than vanilla**, which leaves room for Featherweight's two extra inventory rows. If you've raised the extra-row count, drag the window further down (or edit the setting below).

Two settings control this, under the `UI` section of the config. They're **local to you** — a server never overwrites them, and every player on a server keeps their own window position.

| Setting | Default | What it does |
|---|---|---|
| `StorageUiOffsetColumns` | `0` | Horizontal position, in inventory cell widths from the vanilla spot. Positive = right. |
| `StorageUiOffsetRows` | `2` | Vertical position, in inventory row heights below the vanilla spot. Positive = down. |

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

## ComfyQuickSlots — fully compatible

[ComfyQuickSlots](https://github.com/ComfyMods/ComfyQuickSlots) adds one fixed row to the player inventory for armor and quickslots. BiomeLords recognises that row, treats it as part of your baseline, and stacks Featherweight's extra rows **above** it.

Everything works normally:

- No crash when opening the inventory.
- Your equipped armor is never swept into a crate when you switch blessings.
- Featherweight items in the extra rows survive logging out and back in.
- The inventory backdrop stretches to cover the ComfyQuickSlots row **and** your Featherweight rows.
- Auto-pickup, manual pickup and crafting output all fill the Featherweight rows. *(Fixed in 0.6.7 — before that, ComfyQuickSlots' own slot-finder stopped at its own row and everything but hand-dragging reported "inventory full".)*

If you install both, make sure ComfyQuickSlots loads first. BiomeLords declares this automatically, so in practice you don't need to do anything.

## Shudnal ExtraSlots / AzuExtendedPlayerInventory — partially disabled by design

[Shudnal ExtraSlots](https://thunderstore.io/c/valheim/p/Shudnal/ExtraSlots/) and AzuExtendedPlayerInventory both grow the player inventory themselves and manage those rows their own way. Two mods fighting over the same grid ends badly — stretched panels, empty space below your slots, and items being swept into crates that shouldn't be.

So when BiomeLords detects either mod, it **stops adding Featherweight's extra rows entirely** and leaves the inventory window completely alone.

The Featherweight blessing still works — you just get the carry-weight half:

| | With ExtraSlots / Azu | Without |
|---|---|---|
| Raised carry limit, no penalty | ✅ Yes | ✅ Yes |
| Two extra inventory rows | ❌ Disabled | ✅ Yes |

This is the same behaviour you'd get by setting `FallerValkyrieExtraRows` to `0`. The other mod's rows are yours to use as normal, and nothing of yours gets crated.

## Everything else

BiomeLords requires **Jotunn** and **BepInEx 5**.

It's marked `EveryoneMustHaveMod` with **minor** version strictness — every player on a server needs BiomeLords installed, and their major/minor version must match the server's. Patch versions can differ.

**If you join a server that doesn't have BiomeLords, you are turned away at the connect screen.** This is deliberate, and it is safe: you never spawn in, and nothing on your character or on that server's world is touched. Instead of the usual "connection failed" box you get Jötunn's mod-compatibility window, which lists BiomeLords (and Jötunn) under **Additional Mods Loaded** — worded as "was not loaded on the server". The wording is aimed at the other direction, but the meaning for you is simply that this server can't take a BiomeLords client. Either the server admin installs the mod, or you switch to a mod profile without BiomeLords to play there.

The same window appears, naming a version instead, when the server *does* have BiomeLords but a different **major.minor** — 0.6.x and 0.7.x can't mix. Two different 0.6.x builds can connect to each other, though see the version note below for why that's still worth avoiding.

### Valheim 1.0's purchasable inventory rows

Valheim 1.0 lets you buy extra inventory rows from Haldor. Those rows are treated as part of your normal inventory and Featherweight's rows stack **below** them, so the two add up (4 + 2 bought + 2 from the Blessing = 8 rows) and buying a row while blessed doesn't disturb anything you're carrying. **Update to 0.6.14 or later if you have bought rows:** before that release, the game's own row reset dumped the Featherweight rows on the ground every time you logged in or bought a row, and BiomeLords could shrink a bought inventory back to four rows and crate what was in the rows you'd paid for. See [Blessings](Blessings).

Because it uses **only vanilla assets** — every Lord is a scaled, tinted clone of a creature already in the game — it doesn't ship models, textures, or asset bundles, so it can't collide with mods that replace those.
