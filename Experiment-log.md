# Experiment log

Dated findings. Newest last. "V" = verified on hardware.

## 2026-10-15 — enumeration
- Single-host connection: only the two hubs appear; no bridge function (V). Hypothesis: bridge needs both upstream ports connected.

## 2026-10-16 — loopback proves the bridge
- Connecting the switch's second upstream port to a second USB-C port on the *same* computer makes two `05e3:0627` devices appear, each with a CD-ROM LUN and a HID interface (V).
- INQUIRY vendor bytes decode to roles `H`/`S`, protocol 2 (V).
- Kernel cannot send opcode `0xF2` unprivileged (EPERM; needs CAP_SYS_RAWIO). **Workaround:** talk bulk-only transport over libusb; needs a `uaccess` udev rule (number < 73) (V).
- `GetState` returns 0x00 / 0x08 / 0x40 only. `SWITCH(2)` flips both LUNs to disk mode (V).
- **Packets cross**: tx on one end with rx pending on the other → byte-identical 2 KiB packet, instant, both directions, both modes (V). Types tried: Connect, Alive, Disconnect, MouseCross(+Rsp), Response, Clipboard hdr, Data.
- **HID injection**: reports sent with cmd 02 arrive byte-identical on the peer's HID interrupt endpoint (V).
- Hazard: kernel re-probing + stale pending tx wedged the firmware twice; fixed by a long-lived process holding the interfaces and power-cycling the switch.

## 2026-10-16 — flow control
- TX with no RX pending: even the CBW times out (3 s), then the pipe stalls (5.5 s). State byte stays 0x00 throughout (V).
- Polling design test (loopback, one sender, receiver cycling rx windows + BOT reset): windows ≤ 400 ms → 0/5 delivered; ≥ 1 s → 5/5 but ~1.6 s per packet (V). Shorter windows fail, possibly because each reset/re-arm drops the firmware's armed state.

## 2026-10-16 — vendor app in a Windows VM
- Windows 10 Enterprise evaluation in QEMU/KVM, bridge end passed through (`usb-host`). Windows sees CD-ROM + HID + composite + storage devices as expected (V).
- As the **slave ('S') end**: app initialises, switches mode, logs "ready", never initiates; our host-as-master TX never completes (VM end keeps no read pending) (V).
- As the **master ('H') end**: app's mode-switch command times out after ~5 s with Win32 error 6; Windows resets the device every ~8 s and the app retries forever. Same command works from libusb. Unresolved: passthrough quirk vs real incompatibility.
- See [Vendor software behaviour](Vendor-software-behaviour) and [Dev environment and test rigs](Dev-environment-and-test-rigs).
