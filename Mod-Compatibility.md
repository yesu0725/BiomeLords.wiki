# Mod Compatibility

BiomeLords touches the player inventory in exactly one place — the **Featherweight** blessing's two extra rows — so that's where it can meet other mods. Everything else (Lords, trophies, blessings, powers, boss scaling) is self-contained.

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

Because it uses **only vanilla assets** — every Lord is a scaled, tinted clone of a creature already in the game — it doesn't ship models, textures, or asset bundles, so it can't collide with mods that replace those.
