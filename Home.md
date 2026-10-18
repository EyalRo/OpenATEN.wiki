# OpenATEN wiki

OpenATEN is open tooling for the **host-to-host bridge** inside ATEN US3342-class USB-C sharing switches (Genesys Logic, USB ID `05e3:0627`).
Goal: cross-screen keyboard/mouse hand-off, clipboard and file transfer between two computers over the switch (no network, VPN-proof), starting with Linux.

**Status (v0.1, experimental):** transport, keyboard/mouse injection and a master-driven polling link (2 ms round trips, ~116 MB/s pushes) are verified on hardware in loopback; the link layer is done and edge hand-off (cross-screen) is built: motion-based and an exact mode using layer-shell border strips. The strip is verified in a headless compositor only; clipboard and file transfer are not built yet.
Interop with the vendor software (BEZEL X) is *not* demonstrated and is *not* a goal of the MVP.

## Where things live
- **This wiki**: knowledge base — what we learned, how to reproduce it, why we decided things.
- **[Issues](https://github.com/EyalRo/OpenATEN/issues)**: all work items and next steps (labels: `mvp`, `research`, `protocol`, `help wanted`).
- **`docs/` in the repo**: the reference docs that ship with the code (protocol, hardware, design, setup).

## Pages
- [Hardware and topology](Hardware-and-topology)
- [Protocol cheat sheet](Protocol-cheat-sheet)
- [Experiment log](Experiment-log)
- [Vendor software behaviour](Vendor-software-behaviour)
- [Dev environment and test rigs](Dev-environment-and-test-rigs)
- [Edge hand-off](Edge-hand-off)
- [Open questions](Open-questions)

## Ground rules
- Mark claims as **verified** (seen on hardware) or **inferred** (from interoperability research only).
- No vendor binaries, firmware or Windows images in the repo or wiki.
- Never leave a vendor `TX` pending without a receiver armed on the peer, and never let the kernel `usb-storage` driver re-probe the bridge while testing — both can wedge the switch until power-cycled.
