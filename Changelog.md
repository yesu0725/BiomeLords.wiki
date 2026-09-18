# Changelog

Player-facing summary of what's changed in each release.

## 0.6.12

Bug fix.

- **The chest/storage window can be dragged to the bottom of the screen again.** It could only be moved around the upper part of the screen — drag it lower and it crept back up as you dragged. The window was being kept inside the wrong rectangle, and it was re-checked on every frame of the drag, so it was pushed back faster than you could pull it down. It is now checked against the actual screen, and only once you let go, so the window goes where you put it and only gets nudged if you genuinely drop it off the edge. If you run Lost Scrolls II as well, this is the same window its companion inventory uses — BiomeLords owns that window's position when both mods are installed, so this fixes the companion inventory too. See [Mod Compatibility](Mod-Compatibility).

**Now requires Jotunn 2.30.1 or newer.** Jotunn 2.30 is the release that was updated for Valheim 1.0, and it brings BiomeLords' admin console commands back. Thunderstore installs it for you; if you manage mods by hand, update Jotunn alongside this release.

## 0.6.11

Valheim 1.0 compatibility.

- **The mod works again on Valheim 1.0.** The 1.0 update changed a number of the game's own methods that BiomeLords hooks into, and the mod was still built against the pre-1.0 game. Four of its hooks could no longer find what they were attaching to and switched themselves off, and several others threw errors every frame — the pedestal ceremony and blessing hover text, the Lord's Horn tooltip, the Featherweight extra rows for crafting output, and the Forsaken Power on-screen messages all stopped working, with errors spamming the log on every respawn. All of it is rebuilt against 1.0 and working again.
- **Lord's Pedestals read their mounted trophy correctly again.** 1.0 changed item stands to store the mounted item as an id rather than a name, which broke the pedestal's trophy lookup — blessings, charge counts and the mount ceremony all keyed off it. Existing pedestals with trophies already mounted are unaffected and pick up where they left off.

**Update Jotunn as well.** Jotunn 2.29.2 cannot register console commands on Valheim 1.0 — that is a Jotunn limitation, not a BiomeLords one, and it affects every mod that uses it. Until Jotunn ships a 1.0-compatible release, BiomeLords' admin console commands are unavailable. Everything else in the mod works. See [Mod Compatibility](Mod-Compatibility).

## 0.6.10

Multiplayer fix.

- **The Neck Lord's summons keep their behaviour in multiplayer.** In 0.6.9 the summons were ordinary Necks adjusted the moment they spawned, and those adjustments only existed on the machine that spawned them — so when a summon's ownership passed to another player mid-fight (which happens routinely as people move around), it quietly reverted to fleeing fire. The Lord now summons a proper creature of its own that carries both traits itself, so they hold no matter who ends up in charge of it, and they survive a zone reload or a relog. It still looks and behaves exactly like a Neck otherwise, and killing one gives no Lord credit. See [The Seven Lords](The-Seven-Lords).

**Everyone on a server should update together.** This release adds a new creature, and a player still on 0.6.9 will not be able to see the Lord's summons.

## 0.6.9

Neck Lord tuning.

- **The Necks the Neck Lord summons are no longer afraid of fire either.** 0.6.8 freed the Lord itself; its Tide Caller summons were still ordinary Necks and would still scatter from a torch or campfire, which made a lit arena trivial to hold. They now hold their ground the way the Lord does. Necks elsewhere in the world are unchanged — only the ones the Lord calls up.
- **Summoned Necks arrive already hunting you.** They used to spawn idle and drift until they happened to notice a player. They now spawn alert and lock straight onto whoever the Lord is fighting, and they'll keep coming rather than losing interest when you break line of sight. See [The Seven Lords](The-Seven-Lords).

## 0.6.8

Bug fix.

- **The Neck Lord no longer runs from fire.** It inherited the ordinary Neck's fear of flame, so a torch, campfire or firepit would send it fleeing and make it forget who it was fighting — you could hold a boss off with a torch. The Lord now ignores fire entirely and will walk straight through a lit base to reach you. It takes fire damage the same as before; only the panic is gone. See [The Seven Lords](The-Seven-Lords).

## 0.6.7

Bug fix.

- **Fixed Featherweight's extra rows still not accepting picked-up items when ComfyQuickSlots is installed.** ComfyQuickSlots replaces Valheim's "find me a free slot" routine with its own, and that routine only ever looks at the first five rows — so with ComfyQuickSlots loaded the Featherweight rows showed up, counted toward your free space, and took hand-dragged items, but auto-pickup, manual pickup and crafting output all reported "inventory full" the moment the rows above them filled. The extra rows are now offered to that routine as well, so every pickup path uses them. Unequipping armour with a full base grid no longer risks stranding the piece either. Installs without ComfyQuickSlots were unaffected and are unchanged. See [Blessings](Blessings) and [Mod Compatibility](Mod-Compatibility).

## 0.6.6

Bug fix.

- **Fixed Featherweight's extra rows not accepting picked-up items.** The rows were visible and you could drag items into them by hand, but the game didn't count them as real space — with your normal slots full you'd get "inventory full" and nothing would be auto-picked up, even with the extra rows empty. They now behave like any other row: auto-pickup, manual pickup, crafting output and a container's "take all" all fill them. See [Blessings](Blessings).

## 0.6.5

Quality-of-life and balance.

- **The chest/storage window can now be dragged anywhere on screen.** Click and hold anywhere on the window that isn't an item slot and move it wherever you like; the position is saved and restored across sessions. See [Mod Compatibility](Mod-Compatibility).
- **New settings for the storage window position.** `UI.StorageUiOffsetColumns` and `UI.StorageUiOffsetRows` place the window numerically, in inventory cells, so it looks the same at any UI scale. The default now puts it two rows below the player inventory, clear of Featherweight's extra rows. Both are **local to each player** — a server never overwrites them.
- **Removed the automatic ComfyQuickSlots detection for chest window placement.** The window used to be shifted automatically depending on which inventory mods you had. It's now positioned purely by your own setting or your own drag, and behaves the same regardless of your modlist. ComfyQuickSlots is fully compatible in every other respect.
- **Forest's Embrace grants Rested faster.** The time you need to stay seated beside a mature tree dropped from **60 seconds to 30**. See [Blessings](Blessings).

## 0.6.4

Config addition.

- **The Lord's Horn recipe is now admin-configurable.** A new `LordsHorn.Recipe` setting lets admins change what the Horn costs at the Workbench (default `NeckTail:5,TrophyDeer:1,Bronze:1`), using the same format as the Hall of the Lords recipe. Takes effect on restart.

## 0.6.3

Greydwarf Shaman Lord rework — blessing and Forsaken Power.

- **Blessing renamed to Forest's Embrace.** The old *Quick Sprout* blessing (faster crop growth) now also carries the tree-rest effect: sit beside a mature tree with no monsters nearby to heal over time and earn an extended Rested buff, scaled by the tree's age. Both halves are active together.
- **New Forsaken Power: Rootward.** Replaces the old Forest's Embrace power. On activation it heals you for 100 HP and erupts a protective TentaRoot on each of your closest enemies — up to 5. The roots fight on your side and can never harm you. Characters carrying the old power were upgraded automatically.

## 0.6.2

Compatibility fix.

- **Fixed a stretched inventory panel with Shudnal ExtraSlots or AzuExtendedPlayerInventory.** Both mods grow the player inventory themselves. BiomeLords now detects either one and stops adding its own Featherweight rows, which previously left a large empty area below your slots. Featherweight's raised carry-weight cap still works — only the extra-row half is disabled. ComfyQuickSlots is unaffected and remains fully compatible.

## 0.6.1

Compatibility fix.

- **Fixed a crash and item-loss bug with ComfyQuickSlots.** Featherweight's extra rows now account for ComfyQuickSlots' 5-row layout: no more crash when opening the inventory, equipped armor is no longer swept into a crate when switching blessings, and extra-row items survive logout.

## 0.6.0

Initial public release.

- **Seven Biome Lords**, one per biome from Meadows through Ashlands, each with its own look, attacks, and personality.
- **Lord's Horn** — a craftable relic that summons the Lord matching your current biome, once you've hunted enough of that biome's creatures and night has fallen.
- **Lord's Pedestal** — mount a Lord's trophy to draw its Blessing. Place several together to build your own Hall of the Lords.
- **Seven Blessings** — better fishing luck, faster crops and forest rest, extra ore, a hardier and faster-breeding wolf pack, longer food buffs, bonus refining output, and a much higher carry limit.
- **Seven Forsaken Powers** — earned automatically by landing the killing blow on a Lord.
- **Difficulty that follows you** — Lords scale up as you defeat more Lords, so they stay a real challenge for veterans without overwhelming newer players.
- **No new art assets** — every Lord, item, and effect is built entirely from Valheim's own creatures and visuals.
