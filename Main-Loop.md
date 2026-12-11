# Main Game Loop

Canonical repo doc: [`docs/engine/main-loop.md`](https://github.com/velteyn/UnBattletech/blob/main/docs/engine/main-loop.md) (promoted out of `viewport.md` 2026-12-11 — the loop is the engine's integration point, rendering is only one of its phases).

`fn0800_0000` runs while `w0152 == 0`: **Input → Key Dispatch → Timer → Economy → Animation+Render+Border → BLD**.

- **Input/dispatch:** arrows scroll + move cursor (`0800:218F`), Space opens the action menu (`0800:2C50`); scancodes Up `0x48` Down `0x50` Left `0x4B` Right `0x4D` Space `0x20` Enter `0x0D`.
- **Render (Phase 5):** gated on `w014A != 0`. On EGA/VGA the per-frame `06C3` call takes the `245C` text-strip branch (trapped live, zero input); tile grid (`18EF`) composes into the `AC00` 1-bpp plane on cursor/scroll; `1CB8` border writes go to `B800` (invisible in EGA mode — CGA-compat path).
- **`w4FBA` is constant** — boot adapter index (0=CGA, 1=Tandy, 2=EGA/VGA, 3=MCGA), only 3 writers, all in `0D27` boot. Dynamic layout = `w4FBC` + direct painter calls.
- **Suspend levels:** `w014A=1` suspends refresh; `w014A=2` suspends everything incl. timers (building transitions).

Open: `18EF` per-frame vs event-driven; composer `2A93` triggers; `AC00→A000` commit blit; color planes; stacked cursor labels (reproduce on fresh boot).
