# How Difficulty Scales

Lords don't always fight the same way twice. How tough a given Lord is depends on **which Lords you've already killed** — nothing else.

> **Important correction to older versions of this page:** scaling is driven by your **Lord** kills, *not* by Valheim's own boss progression. Killing Bonemass does nothing to a Lord. Killing the Draugr Elite Lord does.

## The tier ladder

Each Lord sits on a tier matching its biome:

| Tier | Lord | Biome | Base health |
|---|---|---|---|
| 1 | Neck Lord | Meadows | 500 |
| 2 | Greydwarf Shaman Lord | Black Forest | 2,500 |
| 3 | Draugr Elite Lord | Swamp | 5,000 |
| 4 | Fenring Lord | Mountain | 7,500 |
| 5 | Lox Lord | Plains | 10,000 |
| 6 | Seeker Lord | Mistlands | 12,500 |
| 7 | Fallen Valkyrie Lord | Ashlands | 25,000 |
| 8 | Gammeltroll Lord | Deep North | 47,000 |

Whenever you summon a Lord, the game takes **the higher** of two numbers: that Lord's own tier, or the tier of the highest Lord you've already defeated. That result is what the fight is built from.

## Health grows with you

A Lord's health is never lower than its home biome suggests, but it rises to match your best kill.

- Summon the **Neck Lord** as your first Lord and it has a Meadows-appropriate 500 health — a real early-game test, but not overwhelming.
- Summon that same Neck Lord **after** you've killed the Draugr Elite Lord (tier 3) and its health climbs to 5,000 — still a meaningful fight instead of a formality.

## Damage grows with you too

An earlier version of this wiki said a Lord's damage was capped at one tier above its own. **That is no longer the case.** A Lord's damage now converges fully to the same tier its health does.

What that means in practice: the Neck Lord's bite normally lands for about 6. Come back to it after killing the Draugr Elite Lord and that same bite lands for about 58 — the Draugr Elite Lord's own weight of blow.

The Lord keeps its **own damage type** — the Neck Lord still slashes, the Seeker Lord still pierces — only the number climbs. Roughly, per tier:

| Tier | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Hit magnitude | 6 | 17 | 58 | 85 | 100 | 120 | 160 |

## What this means for hunting order

**Going in biome order gives the most natural curve.** Each Lord is at its own tier when you meet it, so it feels appropriately dangerous for where you are.

**Coming back to an early Lord later is now a genuinely dangerous fight**, not a nostalgic one. A tier-1 Neck Lord scaled to tier 6 has a Mistlands-sized health bar *and* a Mistlands-weight bite. Don't wander into it in starting gear.

**Skipping ahead doesn't help you.** A Lord you haven't killed yet is at its own tier regardless of what you skipped, so there's no way to farm an easy high-tier trophy.

## Per-player or per-server?

By default, progression is tracked **per player**. Only your own Lord kills raise your scaling tier — a new player joining an established server still meets Lords at their natural difficulty.

Server admins can flip this so that **any** Lord kill on the server advances scaling for everyone. See `GlobalLordDefeats` in [Server Settings](Server-Settings).

## A note for multiplayer

Admins can also tune each Lord's health and damage individually. If a fight feels unusually hard or easy compared to what's written here, that's the likeliest reason.
