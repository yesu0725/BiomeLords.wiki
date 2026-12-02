# Changelog

Player-facing summary of what's changed in each release.

## 0.6.16

The Fallen Valkyrie Lord gets a new Blessing.

- **New Blessing — Chooser's Reprieve** (replaces Featherweight). Once every 15 minutes, a blow that would kill you leaves you at **1 HP** instead and wraps you in **Valkyrie's Aegis**, a Staff of Protection barrier (absorbs 200 damage for up to 60 seconds). A *Reprieve spent* icon counts down until it's ready again; logging out, dying or switching blessings doesn't reset it. Works against any damage. See [Blessings](Blessings).
- **Valkyrie's Sight**, part of the same Blessing: the map reveals land up to **200 m** around you as you travel, instead of 100 m.
- **Why Featherweight is gone.** Its extra inventory rows did the same job as the rows Valheim 1.0 sells at Haldor, its carry limit overlapped Moder, Megingjord and the Mead of Strength, and the rows kept clashing with inventory mods. BiomeLords no longer touches your inventory, so it now works alongside PackPanel, ComfyQuickSlots, ExtraSlots and AzuExtendedPlayerInventory. See [Mod Compatibility](Mod-Compatibility).
- **Upgrading from Featherweight.** You keep the Fallen Valkyrie's Blessing and get the new effects. Anything left in its two extra rows is put in a **crate at your feet** the first time you log in on 0.6.16. This happens only once.
- **Settings:** new `ChoosersReprieveCooldown`, `ChoosersReprieveShieldAbsorb`, `ChoosersReprieveShieldDuration` and `ValkyrieSightRadiusMultiplier`; `FallerValkyrieWeightCap` and `FallerValkyrieExtraRows` removed. `StorageUiOffsetRows` now defaults to `0` (the chest window's vanilla spot); an existing config keeps its value. See [Server Settings](Server-Settings).

## 0.6.15

Maintenance release. No gameplay changes.

## 0.6.14

Bug fix for Valheim 1.0's purchasable inventory rows.

- **Featherweight now works alongside the inventory rows Haldor sells.** Valheim 1.0 lets you buy extra inventory rows from Haldor, and on every login (and every purchase) the game resets your inventory to exactly the rows you've bought and throws anything beyond them on the ground. That collided with Featherweight's two extra rows in three ways: everything stored in the Featherweight rows was dumped on the floor at your feet each time you logged in or bought a row; if you'd bought rows from Haldor and were on any *other* Blessing, BiomeLords shrank your inventory back to four rows on login and crated the items in the rows you'd paid for; and with Featherweight active the bought rows and the Blessing rows overlapped, so you didn't get both. All three are fixed. Your bought rows are now the baseline and Featherweight's rows stack **below** them, so with two rows bought you have 4 + 2 + 2 = 8. Buying a row while blessed simply grows the grid by one — nothing moves and nothing is dropped. Switching Blessings still crates only the Featherweight rows, never the ones you bought. See [Blessings](Blessings).
- **The inventory window is sized by the game's own row-count routine**, so bought rows and Featherweight rows are framed identically and the panel no longer double-counts the rows you bought.

## 0.6.13

The Deep North, and configuration.

- **A Lord for the Deep North: the Gammeltroll Lord.** Valheim 1.0's final biome gets its own Lord — a 1.3× glacial Gammeltroll with **47,000 base health** (Kall Fimbulbringer's three forms combined) and the frost troll's 220-damage swing. Prove yourself on 20 Gammeltrolls, Barka or Bjorn, then use the Horn at night in the Deep North. Three times in the fight it **petrifies**: rooted, frozen mid-pose, grey as stone, shrugging off 90% of everything you throw at it — except **pickaxes**, which bite as hard as ever. When the shell breaks it **shatters** in a frost burst that hurls you back and sheds a pair of Tiny Pulp; after the third shatter it enters **Fimbul Fury**. Drops its trophy plus Bjorn Hide, Barka Branch, Dead Pulp and Frozen Fuel. See [The Lords](The-Seven-Lords), [Blessings](Blessings) and [Forsaken Powers](Forsaken-Powers).
- **New Blessing — Fimbul Hide.** Deep snow no longer slows you, and in the Deep North every building piece within 30 m of you sheds its snow buildup, so heavy snow never crushes a roof while you're home. Radius is configurable.
- **New Forsaken Power — Petrify.** Turn to stone for 6 s: −75% damage of every kind, stagger-immune, slowed. When it ends, the shell shatters for 80 frost damage and heavy knockback to everything hostile within 8 m. Duration, radius and damage are configurable.
- **Tier 8.** The difficulty ladder now runs to the Deep North, so defeating the Gammeltroll Lord raises every lower Lord and vanilla boss to tier 8 the same way the Fallen Valkyrie Lord raised them to 7.
- **Set each Lord's health directly.** A new `LordStats.BaseHealth` config section has one entry per Lord, defaulting to the biome boss's health the Lord was matched to (Neck Lord 500 … Fallen Valkyrie Lord 25000). Change it and the automatic tier scaling and `HealthMultiplier` build on your number instead. Admin-only and server-synced like the rest. See [Server Settings](Server-Settings).
- **Blessing and Forsaken Power descriptions now show your server's actual settings.** The compendium and hover text used to quote the built-in defaults — "carry up to 1000", "+2 inventory rows", "+100% longer", "20 m", "20-minute Rested" — no matter what an admin had configured. Every number in those descriptions is now read live from the config, so Featherweight's weight cap and extra rows, Hearth Master's food bonus, Refiner's Touch and Fisher's Boon chances, and Valkyrie's Rally radius and Rested duration always match what the server is running. Fisher's Boon and Refiner's Touch now state their chance instead of just "a chance".
- **Lord's Horn crafting clarified.** The Horn requires a Workbench of level 1 *or higher* — it was never locked to a level-1 bench, but the recipe now says so explicitly in code. No change in play.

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

- **The Neck Lord's summons keep their behaviour in multiplayer.** In 0.6.9 the summons were ordinary Necks adjusted the moment they spawned, and those adjustments only existed on the machine that spawned them — so when a summon's ownership passed to another player mid-fight (which happens routinely as people move around), it quietly reverted to fleeing fire. The Lord now summons a proper creature of its own that carries both traits itself, so they hold no matter who ends up in charge of it, and they survive a zone reload or a relog. It still looks and behaves exactly like a Neck otherwise, and killing one gives no Lord credit. See [The Lords](The-Seven-Lords).

**Everyone on a server should update together.** This release adds a new creature, and a player still on 0.6.9 will not be able to see the Lord's summons.

## 0.6.9

Neck Lord tuning.

- **The Necks the Neck Lord summons are no longer afraid of fire either.** 0.6.8 freed the Lord itself; its Tide Caller summons were still ordinary Necks and would still scatter from a torch or campfire, which made a lit arena trivial to hold. They now hold their ground the way the Lord does. Necks elsewhere in the world are unchanged — only the ones the Lord calls up.
- **Summoned Necks arrive already hunting you.** They used to spawn idle and drift until they happened to notice a player. They now spawn alert and lock straight onto whoever the Lord is fighting, and they'll keep coming rather than losing interest when you break line of sight. See [The Lords](The-Seven-Lords).

## 0.6.8

Bug fix.

- **The Neck Lord no longer runs from fire.** It inherited the ordinary Neck's fear of flame, so a torch, campfire or firepit would send it fleeing and make it forget who it was fighting — you could hold a boss off with a torch. The Lord now ignores fire entirely and will walk straight through a lit base to reach you. It takes fire damage the same as before; only the panic is gone. See [The Lords](The-Seven-Lords).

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
