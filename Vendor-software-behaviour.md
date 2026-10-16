# Vendor software behaviour (observed, paraphrased)

Observed by running the vendor's Windows app in a VM with a debug-output listener, plus static study for interoperability. Nothing proprietary is reproduced here.

## Start-up sequence (slave end, V)
1. A HID device arrival notification triggers "bridge attached" and a device-init message.
2. It enumerates CD-ROM devices, then USB-storage drives, and picks the bridge by its INQUIRY signature.
3. It reads the maximum transfer size (0x10000 via the CD-ROM path, 0x80000 via the disk path).
4. It sends the mode-switch command (CDB cmd 07, arg 2); both ends re-enumerate; the app rebuilds its list from the storage drives.
5. It logs "ready for createConnection". As a **slave** it does *not* start a connect timer and waits for the master.

## Master/slave (inferred + partly V)
- Master ('H'): after the handshake, sends Alive about every 3 s. Slave ('S'): checks for Alive about every 8 s.
- Receiving a Connect while not master → replies with its own Connect. A slave that receives Alive while not connected → answers Disconnect.
- MouseCross receiver rate-limits hand-overs (≈100/200/300 ms), sets pointer position from (x, y), releases held keys, answers MouseCrossRsp.

## Receive path (inferred)
A worker polls STATE every ~20 ms (10 ms after a grant, 50 ms after a failure). Bit 7 sets "grant send"; bit 4 triggers a receive. Window-level behaviour on hardware does not yet match this picture (see [Open questions](Open-questions)).

## Packet-level details
See [Protocol cheat sheet](Protocol-cheat-sheet).
