# Open questions

Tracked as issues; this page just states them. (Answered questions move to the [Experiment log](Experiment-log).)

**Answered**
- Flow control / bidirectional use → strict turn-taking + master-driven polling (issue #3 partly, #2).
- Throughput → ~116 MB/s one-way at 2 MiB (issue #4).

**Open**
1. **Shorter-than-buffer transfers**: can a sender send fewer bytes than the receiver's armed buffer (variable-length frames)? Sizes above 2 MiB?
2. **Start-up resync** after a crash: stale pending RX / owed reply in the firmware. Algorithm sketched in `docs/design.md`; needs implementation and tests.
3. **(Answered)** The mode-switch hang was a QEMU `usb-host` artefact; whole-controller passthrough works (see Experiment log).
4. **Interop with the vendor app** on two physical computers (nice to have, not MVP). The vendor's receive/state-bit logic (bits 4/7) should now be re-read in light of the turn rules.
5. **Unknown fields**: CDB byte 3 (tag), command 06 INIT, unused INQUIRY vendor bytes, clipboard `kind` values, file-transfer tree format.
6. **Windows/macOS clients**: SCSI pass-through (Windows) / IOKit (macOS) instead of libusb.

**New (vendor interop on a real controller)**
- Why is our Connect reply never accepted by the real master? Hypotheses: its receive window is too short, it only polls the state byte when connected, or it expects a different reply type. See the Experiment log entry "vendor app on a real passed-through controller".
- What exactly does state bit 4 mean (set on the receiver while the peer's TX is pending), and what sets bit 7/bit 3?

**Edge hand-off (see [Edge hand-off](Edge-hand-off))**
- Does the layer-shell strip behave under niri exactly as under sway (size, input region, pointer enter at the clamped edge, over fullscreen windows)?
- Can the local pointer be warped on niri (uinput absolute device, libei via the portal)? It would remove the row mismatch on return and the HID slam on entry.
- Can the receiver be positioned without assuming a flat acceleration profile there (e.g. the receiving agent warps its own pointer)?
- Is the permanently held bridge end (link mode) compatible with using other tools on the same end?
