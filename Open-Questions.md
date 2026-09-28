# Open Questions & Unverified Discoveries

Working theories and unresolved findings. Mirrors `docs/UNVERIFIED_DISCOVERIES.md`.

## 1. Game-state segment: ES (`0x2A0F`) vs DS (`0x1DE9`) — RESOLVED

**Status (2026-09-28): RESOLVED.** BattleTech switches data segments at runtime; the `bt_*` tools
had read everything from one fixed segment (`0x1DE9`). Corrected mapping:

| Segment | Role | Structures |
|---------|------|------------|
| `0x1DE9` | world-map / render data | cursor `0xA44B`, tile buffer `0x0F00` |
| `0x2A0F` | **game state** | state array `0xD30C`, credits `0xD370`, story `0xC724`, unit `0xC614`, flags `0xD450` |
| `0x3858` | UI/viewport struct (+ stack) | `w4FBA 0x4FBA`, `w4FBC 0x4FBC`, `a4FC4/a4FCC/a4FD4` |

Evidence: `0x2A0F:0xD370` = 20 (matched the on-screen C-Bills) and story/unit slots were populated,
while `0x1DE9` held zeros there; the cursor matched at `0x1DE9:0xA44B`.

**Fix applied**: `BattleTechMcpTools` now reads state/credits/story/units/flags (and combat grids/units)
from `0x2A0F`, and the cursor from `0x1DE9`. Verified live for state/credits/cursor. Combat grids/units
are **inferred** at `0x2A0F` from the fog pointer `[0x3858:0x55D8] = 0x2A0F` (`DS:[0x55D8]→0x40B4`);
a live in-combat capture is still pending (the degraded state spawns no encounters).

## 2. Story-state semantics (`aC744[].b0057`)

`b0057` (values 0/1/2, "Citadel attack") is inferred; neighbouring `b0055/56/58` and property
IDs `0x1C–0x23` in `fn1631_11AB` are undecoded. Needs live tracing.

## 3. Tile attributes / terrain collision

`3000:32C6` holds tile properties; which bit is "water", which is "wall", and the movement-cost
reader (distinct from the damage check at `13DDC`) are not confirmed.

## 4. World-map data load path

Where `TRAINING.BLD` / tile data get loaded (heap `384B` vs seg `2A02`); visibility is bit-packed
128×128 at save offset `0x04F9`.

## 5. Ammo "bridge"

Resolved: there is **no** bridge between `aD374` and mech ammo bins — ammo is per-mech + credits.

## 6. Sound / music

Format undecoded — **WONT_DO** (replaceable with modern audio).

## 7. Westwood engine viewport abstraction — how complete is our coverage?

The game was written by **Westwood Associates**. Westwood's engine is viewport-centric: later
titles (Eye of the Beholder, Kyrandia, Lands of Lore) use an explicit viewport/page system
(set-viewport, clipped blit, page flip). It is **unclear whether BattleTech (1988) uses the same
primitive and whether we have fully mapped its workflow**.

**What we have** (see the repo `docs/story/story-system.md` §"Viewport Clipping System"):
- 3-pass render pipeline (right-panel tiles → left-panel border → text overlay).
- Mode flags `w4FBA` (startup only), `w4FBC` (narrow-panel flag — the real dynamic mechanism),
  `tB764` (pixel-format/blitter selector at seg `246C`).
- Clipping via `fn207F_24D7` (4 cases by `tB764`); left panel width hardcoded `0x50` (80px).
- Corrected earlier error: `fn207F_1B80` ("configure viewport dimensions") does not exist.

**Unverified / gaps**:
- Is there a canonical **viewport struct** (`x, y, w, h, buffer, page`) + set/clip function, or is
  the viewport implicit in the fixed panel widths?
- The **rendering-config struct at segment `0x246C`** (holding `tB764`) is only partially mapped.
- How viewports are **pushed/popped** per screen (modal/combat/stat) — we know `w4FBC`/`w014A`,
  not a general save/restore.
- Relationship to the later Westwood engine viewport model.
- Whether a viewport primitive lives in the **not-decompiled segments** (`19EF`/`1000`).

**Investigation needed**: trace `fn207F_24D7` callers and the seg-`0x246C` config struct.

## 8. New-game start state & reaching combat (open)

- **No main menu observed**: boot goes title → copyright + "Is this your first time playing
  BattleTech? Yes/No" → gameplay (auto-starts/continues).
- A fresh boot with all `GAME*` saves removed still starts on the world map at ~(34,12) with
  `Jason` and **C-Bills 20** (not `NEW_GAME_INIT`'s 1500), so `NEW_GAME_INIT` may not run on this path.
- **Combat not reachable this session** (random encounters unset; training building tile not located),
  so the combat segment stays **inferred** at `0x2A0F`. Finishing it needs a training mission or the arena.
