# Blessings

A **Blessing** is a permanent passive perk you draw from a Lord's trophy. Unlike a Forsaken Power, you don't activate it — it simply works in the background for as long as it's active on you.

## The Lord's Pedestal

To receive a Blessing:

1. Build a **Lord's Pedestal** with your Hammer (found under the **Misc** tab).
2. Mount a Lord's trophy on it.
3. Interact with the pedestal and choose **Receive blessing**.

Default build cost: **Stone ×40, Fine Wood ×20, Flint ×10, Surtling Core ×3.** (Server admins can change this — see [Server Settings](Server-Settings).)

The pedestal glows softly once a trophy is mounted. Place several side by side to build your own **Hall of the Lords**.

## Only one Blessing at a time

Blessings are mutually exclusive — drawing a new one replaces whichever Blessing you currently have active. Pick the one that fits what you're doing.

## Your Blessing sticks with you

Once drawn, a Blessing is yours until you replace it. It is **not** tied to the trophy staying on the pedestal, and it survives logging out and dying — you get it back automatically when you respawn.

## Trophies have limited charges

Each mounted trophy can grant a Blessing a limited number of times (**5** by default) before it **crumbles to dust** — *"The Lord's spirit is spent — hunt it anew to restore the blessing."* Once that happens you'll need to defeat that Lord again for a fresh trophy.

A few other rules around the pedestal:

- There's a short cooldown between draws — *"The spirit gathers — wait a moment."*
- A mounted trophy is **bound** to its pedestal until its charges are spent. It can't be taken back early.
- The pedestal itself can't be picked up while a trophy is mounted.
- Mounting a trophy plays a golden ceremony at the altar. Drawing the blessing itself is quiet.

## The seven Blessings

### Fisher's Boon — Neck Lord
Two strokes of luck on the water: roughly **half** your casts don't consume their bait, and each fish you pick up has about a **1-in-4** chance to yield a bonus fish.

### Forest's Embrace — Greydwarf Shaman Lord
The Greydwarf Shaman's gift, in two parts. Both are active together.

- **Quick Sprout** — planted crops within **30 m** of you grow about **30% faster**.
- **Forest's Embrace** — standing near any mature tree counts as **shelter**, even under open sky. Sit down beside one (the sit emote or a chair) with no monsters within 30 m and the forest heals you every 3 seconds — the older the tree, the stronger the gift, from a gentle trickle beside a Beech up to a strong mend beside Yggdrasil shoots or a Charred tree. Stay seated **30 seconds** and the forest grants you a **Rested** buff, stretched longer by the tree's age.

> Renamed in 0.6.3. This blessing used to be called *Quick Sprout* and only sped up crops; the tree-rest half moved here from the old Forest's Embrace Forsaken Power, which was replaced by [Rootward](Forsaken-Powers).

### Iron Vein — Draugr Elite Lord
Iron and iron scrap pulled from Swamp sources — muddy scrap piles, scrap rocks, crypt deposits — have roughly a **30%** chance to yield an extra piece.

### Pack Whisperer — Fenring Lord
Purely a keeper's blessing — it does **not** make your wolves hit harder (that's [Howl of the Pack](Forsaken-Powers)).

- Tamed wolves within **30 m** of you take **half** damage.
- Anything you're taming tames **twice as fast** while you're within 30 m.
- Tamed creatures breed **twice as fast**.

### Hearth Master — Lox Lord
Food buffs you eat last **twice as long**. Stacks with vanilla cooking-quality bonuses.

### Refiner's Touch — Seeker Lord
A Smelter, Blast Furnace, Spinning Wheel, or Eitr Refinery within **30 m** of you has a **50%** chance to drop a bonus copy of its **finished product** when a job completes — an extra Copper, Linen Thread, or Eitr, not the raw ore you fed in.

### Featherweight — Fallen Valkyrie Lord
Her wings bear your burdens, in two ways:

- **A far higher carry limit with no penalty.** Below **1000 weight** you suffer nothing at all — you walk, run, dodge, auto-pickup, and regenerate stamina exactly as if unburdened, with no encumbered animation. Only at the cap does the normal encumbered state kick in. The weight readout in your inventory still shows your **base** capacity (e.g. 300, or 450 with Megingjord), not the raised cap.
- **Two extra inventory rows** (16 extra slots). They behave exactly like your normal rows — auto-pickup, manual pickup, crafting output and a container's "take all" will all fill them once your base slots are full. They use the same slot art as the rest of your grid, and the inventory window stretches to frame them.

Your extra rows are restored every time you log in. **Switch to a different Blessing** and anything left in them spills into one or more **cargo crates** dropped at your feet — the same crate a broken cart leaves behind — so nothing is ever lost. If you die, your tombstone grows to hold the full expanded inventory.

**Rows bought from Haldor (Valheim 1.0)** are part of your baseline, and Featherweight's rows stack **below** them: with two rows bought you have 4 + 2 bought + 2 Featherweight = 8. Buying a row while blessed just grows the grid by one row — nothing moves and nothing is dropped — and switching Blessings crates only the Featherweight rows, never the ones you paid for. *(Fixed in 0.6.14 — before that the game's own row reset on login dumped the Featherweight rows on the ground, and BiomeLords could shrink a bought inventory back to four rows.)*

> **Empty the extra rows before you uninstall BiomeLords** (or before playing that character on a mod profile that doesn't have it). The extra rows only exist while the mod is loaded: without it, Valheim resizes your inventory back to your normal rows on spawn and **drops whatever was in the Featherweight rows on the ground** at your feet. Nothing is deleted, so you can pick it all back up if you're standing there — but if you don't notice, it despawns like any other dropped loot. Switching Blessings in-game is the safe way to clear the rows, since that packs them into a cargo crate instead.

> Featherweight no longer grants movement speed or fall-damage immunity. Those were removed when it was reworked into a pure hauling blessing.

> If you run **Shudnal ExtraSlots** or **AzuExtendedPlayerInventory**, the extra-rows half is disabled automatically and only the carry-weight half applies. See [Mod Compatibility](Mod-Compatibility).

> **ComfyQuickSlots users:** update to **0.6.7 or later**. Before that, ComfyQuickSlots' own slot-finding only looked at the first five rows, so the Featherweight rows appeared and took hand-dragged items but auto-pickup, manual pickup and crafting output still said "inventory full". Featherweight's rows stack above the ComfyQuickSlots armor/quickslot row and now fill normally.

### Fimbul Hide — Gammeltroll Lord
*Requires Valheim 1.0.* The old troll's hide settles over your shoulders, in two ways:

- **Deep snow no longer slows you.** Vanilla drifts in the Deep North cut your speed by up to half; with Fimbul Hide you wade through them at full pace.
- **Your buildings shed snow.** In the Deep North, every building piece within **30 m** of you steadily loses its snow buildup — a fully loaded roof clears in about twenty seconds — so heavy snow never reaches the point of crushing an under-supported piece while you're home. Radius is configurable by the server admin.
