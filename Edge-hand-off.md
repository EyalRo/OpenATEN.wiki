# Edge hand-off (cross-screen)

Goal: push the pointer through a screen border shared with the other computer and have keyboard/mouse control move there; push back to return. Code: `src/openaten/{edges,control,strip,daemon,forward}.py`; user docs: `docs/setup.md` ("Edge hand-off"). Both computers run an OpenATEN **agent** (`openaten daemon`).

## Layout
`~/.config/openaten/screens.toml` places every screen of both computers in one shared virtual space (niri logical pixels, y down). Screens that touch exactly form a border; only the overlapping part of the shared edge hands off, and rows map across computers with different resolutions (example: xps15 to the left of and a bit below the 590i). A border has a key (`host:screen~host:screen`, sorted) that both agents derive identically.

## Two edge sources (`source` in the layout file)
| | `motion` (default) | `strip` (exact) |
|---|---|---|
| Local pointer | dead-reckoned from relative mouse motion; clamped at screen edges | 1 px layer-shell strip reports the exact enter/leave row |
| Needs | flat accel profile on both computers, one push into an edge to calibrate | `openaten daemon --role master|slave` on both + `openaten strip` (GTK4 + gtk4-layer-shell) |
| Other pointer | tracked from the HID reports sent | its own agent reports it |
| Touchpads | cannot trigger a switch | any pointer works |

niri has no pointer-position query and Wayland clients cannot read the pointer, hence these two routes. A surface can however learn exact coordinates when the pointer *enters* it, which is what the strip uses.

## Protocol (`control.py`, link channel 1, JSON)
`take-control {border,row}` (sender -> receiver), `give-back {border,row}` (receiver -> sender), `release` (sender -> receiver). `Handoff` is the pure state machine: while receiving, a strip *enter* only counts as a push-back after the pointer has left the strip since control arrived and a 0.5 s settle window passed (the pointer lands on the strip when it is placed there).

## Entry placement
The sender injects HID: slam into the receiver's top-left corner, then move to the border row (assumes a flat acceleration profile on the receiver). The local pointer stays where it left (niri cannot warp it), so it returns at the row where it went out.

## Verification status
- **V (headless sway + virtual pointer, 2026-10-17):** strip reports `enter` with the exact row inside the shared segment, `leave` when the pointer moves away, nothing outside the segment. Found: a fully transparent GTK window is never resized (stays 200x200); the strip uses `rgba(0,0,0,0.01)` instead.
- **Unit tests:** geometry, push detection, hand-off state machine, daemon link mode (fake link), socket `edge` command.
- **Not yet verified:** under niri; across the two real computers over the link; HID slam accuracy on the receiver; warping the local pointer.

See [Open questions](Open-questions) for what is left.
