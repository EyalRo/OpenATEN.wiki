# Protocol cheat sheet

Full reference: [`docs/protocol.md`](https://github.com/EyalRo/OpenATEN/blob/main/docs/protocol.md). This is the short version.

**Transport:** standard USB bulk-only (CBW/data/CSW) on interface 0, via libusb (the kernel blocks SCSI opcode `0xF2` for non-root).
**CDB:** 16 bytes: `F2 <checksum> <cmd> <arg> <b4..b7> ...`; checksum = `-(sum of the other bytes) & 0xFF`.

| cmd | name | data | status |
|---|---|---|---|
| 00 | TX | out, packet (len BE in b4-7) | verified, needs peer RX pending |
| 01 | RX | in, packet | verified, stalls after ~5.5 s idle |
| 02 | HID | out, 5 B mouse / 8 B keyboard | verified, appears on peer HID interface |
| 04 | STATE | in, 1 B | reads verified; bit meanings inferred |
| 06 | INIT | none | accepted, no visible effect |
| 07 | SWITCH(mode) | none | verified; re-enumerates both ends |

**HID reports (verified):** mouse `01 buttons wheel dx dy` (5 B), keyboard `02 mods k1..k6` (8 B), report IDs required.

**Packet (2 KiB, LE):** `+0 len(0x800) +4 rxlen +8 stream +C type +D resp +E flags +10 payload`.
Types: C1 Connect, C2 Disconnect, C3 Alive, 50 MouseCross, 51 MouseCrossRsp, 53 ChangeOrientation, 41 Clipboard hdr, 88 Data, 42/43 paste/abort files, 85 Response.
Connect payload: `+10 u32 maxxfer, +14 u16 0x0300, +16 u16 0x0102, +18 flag, +19 layout, +1A conn type (2)`.

**State byte (inferred):** bit7 grant-send, bit4 data waiting, bit3 peer connected, bits0-2 mode. Never observed bits 4/7 on hardware.

## Turn rules and link design (verified)
- One end: **TX then RX**. Other end: **RX then TX**. A TX completes only after the peer's RX *and its status block* are done.
- Out-of-turn commands are refused (host write times out). Recover by completing the owed exchange; power-cycle if all else fails.
- **Master-driven polling**: 2 ms round trips (477 Hz). Throughput up to ~116 MB/s one-way with 2 MiB messages.
- Don't abandon a pending RX from the host; use timeouts above the firmware's 5.5 s idle stall, then BOT reset and re-arm.
