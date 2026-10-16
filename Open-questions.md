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
