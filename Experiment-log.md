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

## 2026-10-16 (later) — turn-taking, polling and throughput (all V)
Setup: one end on the chipset xHCI, the other on the Thunderbolt xHCI of the same computer (the two controllers also give us a future passthrough option).
- A TX only completes after the peer's RX has fully finished, including the host reading the RX status block. An earlier "TX needs an RX pending" hazard was really "the receiver must read its status block immediately". With that fixed a send takes ~2 ms.
- With an RX armed on one end, that end cannot send; cancelling the RX or BOT-resetting does not free it (the firmware still considers it pending), and a USB device reset did not either. Short receive windows (≤ 400 ms) therefore never worked.
- **Strict alternation**: one end TX→RX, the other RX→TX. A second RX without a TX in between is refused (CBW write times out); the state survives process exit, BOT reset and device reset. Recovery: the owing end sends its reply while the other end has an RX armed. Either physical end can start (the `H`/`S` INQUIRY role did not matter).
- **Master-driven polling**: slave RX→TX, master TX→RX. 200/200 round trips, 477 Hz, 2 ms (p95 2.1 ms).
- **Throughput** (sha256-verified): echo, both directions combined: 2 KiB 2.0, 8 KiB 7.6, 32 KiB 28, 64 KiB 48, 128 KiB 79, 256 KiB 106 MB/s. One-way push with a 2 KiB ack: 64 KiB 28, 256 KiB 61, 512 KiB 83, 1 MiB 101, 2 MiB 116 MB/s.
- Not yet tested: shorter-than-buffer transfers, sizes above 2 MiB, behaviour with stale pending RX after a crash (needs the start-up resync).
- Test code lives in the OpenATEN repo history/issues (#2, #4); prototype used python-libusb1 async transfers.

## 2026-10-16 (evening) — link layer on hardware (all V)
- `openaten link`: both roles in one process over the two real ends. 8 MiB and 64 MiB messages in each direction concurrently, SHA-256 verified: 75-90 MB/s combined, 0 errors.
- Variable-length transfers are **not** supported: sending fewer bytes than the receiver armed hangs/refuses, more overflows. So every frame announces the wire length of the sender's *next* frame (this mirrors the vendor header's rx-length field) and the receiver arms exactly that.
- **Crash recovery** (SIGKILL of a 2 GiB-per-direction transfer 4 s in, then a fresh run): the first design failed with `Overflow` because the surviving peer still expected a 1 MiB frame. Fix: any refused/overflowing/failed command → reset + default lengths; an idle firmware stall also resets lengths. After the fix 5/5 recoveries.
- A refused command block takes as long as the host timeout to detect; use a short CBW timeout (1 s) separate from the data timeout (> 6 s) so loops stay responsive.
- Process-exit crash: pyusb finalizers segfault if a thread is still blocked in libusb. Close ends explicitly; if a link thread cannot be stopped, `os._exit` instead of normal teardown.

## 2026-10-16 (night) — vendor app on a real passed-through controller (all V)
Setup: IOMMU enabled (`intel_iommu=on iommu=pt`); the Thunderbolt 3 xHCI (`0000:38:00.0`, alone in IOMMU group 22) passed whole to the Windows VM via VFIO. The bridge end behind it (the `H` end) belongs to the VM; the other end (`S`, on the chipset xHCI) stays with the host.
- **The mode-switch hang was a QEMU `usb-host` passthrough artefact.** With a real controller the vendor app initialises normally on the master end and starts sending Connect packets (about one per second).
- Host end stayed in CD-ROM mode (INQUIRY type 5) while the vendor master ran.
- **First real vendor packet received**: DpConnect (type 0xC1, 2 KiB): `+0x10 u32 max transfer = 0x00010000`, `+0x14 u16 = 0x0300`, `+0x16 u16 = 0x0102`, `+0x18 = 1` (flag), `+0x19 = 1` (layout), `+0x1A = 1` (connection type; our own packets used 2). `+0x08` stream id **increments per attempt** (1, 2, 3, ...); the first one carried resp=3.
- **State bit 4 (0x10, "data waiting") observed for the first time**, on the slave end while the real master's TX was pending. Polling the state byte and issuing RX when bit 4 is set receives the master's packet.
- The master's TX blocks up to 4 s waiting for us to receive; when it fails the app logs "other side disconnected" and retries a second later. It does not wait for a Response before sending the next Connect.
- **Not yet working:** our reply (a Connect, as the slave does in the vendor design) is never accepted; our TX command block times out (3 s) because the master's receive is not armed. The master's own pipe is busy with its next pending TX almost all the time, so it probably only gets a short window (~1 s between attempts) to see our bit 4 and receive. Untested: a much longer pending reply, or answering with a Response (0x85, same stream id).

## 2026-10-16 (late night) — input forwarding groundwork (V = verified on hardware)
- HID injection (cmd 0x02) can be issued from either end between exchanges without disturbing the turn-taking (39/39 master, 20/20 slave reports, all exchanges kept working) (V). Back-to-back injection: 180/180 at 0-50 ms spacing, ~0.8 ms per command (V).
- The receiving end's HID **interrupt endpoint must be polled** (OS driver with an open input device) or the firmware refuses further injections. Test tools that detach `usbhid` must re-attach it.
- Unit-tested (no hardware): key/mouse translation, hotkey toggle, release-all, HID injection through the link on both roles, "poll fast while input is flowing" flag.
- **Unresolved**: intermittent refusal of the first stand-alone command after a session, and of HID injection in an end-to-end script (see issue "Intermittent refusal..."). The kernel is not bound to the bridge ends in those states. Likely needs a real second computer to separate loopback artefacts from firmware behaviour.
- Not testable here: real evdev devices (user not in the `input` group; NixOS config edit pending rebuild).

## 2026-10-17 — first real run of `openaten forward` (V)
- Real keyboards/mice (laptop keyboard, Preonic, touchpad) are found and watched; hotkey toggling works.
- **Bug found:** grabbing evdev devices while a key is physically down (the hotkey's own modifiers) leaves the desktop without the key's release event, so it treats the key as held: stuck modifiers (every `g` produced `^G`). Fixed by applying grab/ungrab only when no key or button is down (tracked from events and confirmed with `active_keys()`), releasing the peer's keys immediately on toggle-off, and draining until keys are up on exit.
- Recovery if it ever happens: tap Ctrl, Shift, Alt and Super once each.
- In loopback (both ends on this host) forwarded input re-enters this desktop through the other end's HID devices, so a real run shows the cursor moving/typing in the focused window.

## 2026-10-17 (later) — why forwarded input did nothing (V)
- **Wrong report layout.** The bridge's HID descriptor (interface 1) defines two top-level collections with report IDs: mouse = ID 1 (5 buttons, wheel, X, Y as signed bytes, no horizontal scroll), keyboard = ID 2 (modifier byte + 6 key bytes, no reserved byte). Reports without the leading ID byte arrive intact at the interrupt endpoint but the kernel drops them, which is why raw-endpoint tests passed while the desktop saw nothing.
- Verified fix: with `usbhid` bound, injecting `01 00 00 0a 00` yields `REL_X=10` on the peer's mouse evdev node and `02 02 00...`/`02 00 00...` yields `KEY_LEFTSHIFT` 1/0 on the peer's keyboard node; the injecting end's own nodes stay silent. (Method: passive evdev reads of the four `590A01 USB Storage` nodes, mapped to ends via sysfs.)
- **Touchpad**: the user's pointer was the laptop touchpad (`DELL097D:00 ... Touchpad`, absolute), which the first forwarder ignored (so the local cursor kept moving). Now translated to relative motion.
- Passive per-second event counting over all input devices is a good way to tell whether a grab is in effect (a grabbed device goes silent for other readers).

## 2026-10-17 — input forwarding verified in loopback (V)
Two on/off cycles with a passive per-second event counter over all input devices:
- **OFF**: physical touchpad and laptop keyboard active, bridge input devices silent.
- **ON**: physical devices silent (the grab is in effect), the receiving end's `590A01 USB Storage Mouse` carries the touchpad motion (tens to hundreds of events/s) and its `Keyboard` carries the typing; the desktop consumes them, so the user can still type and point (loopback: the other computer is this machine).
- The path: evdev (grabbed) -> forwarder (hotkey, touchpad/keyboard translation) -> HID command on one bridge end -> firmware -> the other end's HID interface -> kernel input devices -> compositor.
- Still open: test with a real second computer; edge-based hand-off.

## 2026-10-17 — background daemon and Noctalia bar widget (V on this host)
- `openaten daemon` owns the input forwarder (`EvdevRunner`), publishes `$XDG_RUNTIME_DIR/openaten/status.json` (atomic, heartbeat every 2 s) and listens on `ctl.sock`; `openaten ctl {status,on,off,toggle,quit}` talks to it. The bridge end is claimed lazily when forwarding turns on and released 2 s after it turns off, so other tools can use it meanwhile.
- `nix build .#default` packages `openaten` (pyusb + evdev, libusb wrapped).
- Noctalia v5 widget (`stags/openaten` in the personal plugins repo): polls `status.json` every second (dim = no daemon/bridge, primary = forwarding, red = error); click runs `openaten ctl toggle`.
- Noctalia notes: a plugin needs `plugin_api` (integer) in both `plugin.toml` and its catalog row or it is silently ignored (see `~/.cache/noctalia/noctalia.log`); the shell's `PATH` does not include ad-hoc builds, so use an absolute path to `openaten`.
- Default hotkey changed to `ctrl+alt+shift+k` (the Preonic has no Scroll Lock; `ctrl+alt+Fn` switches TTYs).

## 2026-10-17 — first test on two real computers (V)
Setup: xps15 and z590i (both NixOS, same `openaten` build), each on one ATEN upstream port. Each sees exactly one bridge end (`05e3:0627`); roles are **S on xps15, H on z590i** (the role reflects which port, not who initiated). No VM, no loopback.
- **Link layer**: `openaten link --role master` (xps15) and `--role slave` (z590i), 8 MiB each way plus a hello message each way: delivered and checksum-intact both ways, 0 errors, 0 resyncs, 0 bad frames (11 frames each side). The data is deterministic, so each side verifies the other's payload independently.
- **HID injection across computers**: a script on xps15 injected 20 mouse moves and shift/`a` key taps; on z590i the `590A01 USB Storage Mouse` evdev node received the motion and the `Keyboard` node the key events (passive evdev watcher over SSH). The injecting side's own devices stayed silent.
- **Issue #17 observed with a real peer**: right after the link run, the first command on the xps15 end (state, then the HID injection) timed out, even though the z590i end answered normally. The end recovered by itself after roughly 10 s idle (consistent with the firmware idle-stall of a pending RX), after which injection worked. So it is not a loopback artefact; the workaround is to wait or to reset/retry.

## 2026-10-17 (night) — border strip under headless sway (V, compositor only; no niri, no second computer)
- Rig: sway 1.12 with the headless wlroots backend (one 1280x720 output), a virtual pointer client (wlr-virtual-pointer via pywayland) for motion, `openaten strip` with a layout whose shared segment is y 100..500 on the left edge, and a stub listening on `ctl.sock`.
- Result: moving to (0,300) sends `edge enter` with row 300.0 (exact), moving away `leave`, moving back `enter` again, nothing outside y 100..500.
- Bugs found with it: (1) with `background: transparent` or opacity 0 GTK never resizes the window, so the layer surface stays at the initial 200x200 (gtk4-layer-shell sets that first) and covers a large patch; fixed with `rgba(0,0,0,0.01)`. (2) `LD_PRELOAD=libgtk4-layer-shell.so` is required (Python loads libwayland first) so the strip has its own wrapper (`nix run .#strip`).
- A headless compositor has no real input devices, so the seat has no pointer capability until a virtual pointer exists; a client only gets `wl_pointer` events while one is alive.
