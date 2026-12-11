# Main Game Loop

Canonical repo doc: [`docs/engine/main-loop.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/engine/main-loop.md) (promoted out of `viewport.md` 2026-12-11 — the loop is the engine's integration point, rendering is only one of its phases).

`fn0800_0000` runs while `w0152 == 0`: **Input → Key Dispatch → Timer → Economy → Animation+Render+Border → BLD**.

- **Input/dispatch:** arrows scroll + move cursor (`0800:218F`), Space opens the action menu (`0800:2C50`); scancodes Up `0x48` Down `0x50` Left `0x4B` Right `0x4D` Space `0x20` Enter `0x0D`.
- **Render (Phase 5):** gated on `w014A != 0`. On EGA/VGA the per-frame `06C3` call takes the `245C` text-strip branch (trapped live, zero input); the visible commit is `24D7`'s `rep movsb` row loop (file `0x1E147`, caught twice via A000 write-bps: `ES=0xA000,DS=0xAC00`, 27 B/row @ +0x28 stride, 200 rows from col 13 = flat diffs `0xD-0x1F3F`; runs per frame via `06C3→245C→24D7`); tile grid (`18EF`) composes into the `AC00` 1-bpp plane on cursor/scroll; `1CB8` border writes go to `B800` (invisible in EGA mode — CGA-compat path).
- **`w4FBA` is constant** — boot adapter index (0=CGA, 1=Tandy, 2=EGA/VGA, 3=MCGA), only 3 writers, all in `0D27` boot. Dynamic layout = `w4FBC` + direct painter calls.
- **Suspend levels:** `w014A=1` suspends refresh; `w014A=2` suspends everything incl. timers (building transitions).

Open: what populates the composer table (combat suspected — E4 staging); planes 1–3 / color source (`1C83` programs `out 0x3CE,0x0105` itself — decode that GC programming); stacked cursor labels (reproduce on fresh boot); Ring-3b: exact `0163` in/out geometry for the BTBORDER load (loop + XLAT tables mapped, pass counts open). Closed: `18EF`, `2A93`, `1AA8`-family, `1CB8`-path and `1C83` ALL run per main-loop spin (zero-input traps); per-tile `1C83` call count still unknown (no trip counter). Closed: `18EF` runs without input (per-spin); composer `2A93` runs per spin into an empty 64-slot table on peaceful maps (paints nothing; `0377`/`28EB` silent); commit blit = `24D7` row loop per-frame via `06C3→245C` (`ES=0xA000,DS=0xAC00`, 27 B/row, cols 13–39; byte-proof `AC00==A000`); painters share ONE `ES` per pass (position variants); `ES=0x3858` trip closed as non-reproducing (8:1 re-trip campaign).
