# Open questions

Tracked as issues; this page just states them.

1. **Flow control**: how does the vendor software keep a read pending while also sending, and what do state bits 4/7 mean in practice? (The firmware accepts a TX only with an RX pending on the peer; one serial pipe per end.)
2. **Throughput**: do larger transfers (the vendor app uses > 2 KiB chunks) make files practical? Need measurements.
3. **Mode switch under VM passthrough**: why does `SWITCH` hang when issued by Windows through QEMU `usb-host`? Passthrough quirk or real difference? Test on physical hardware or with whole-controller passthrough (needs IOMMU).
4. **Interop with the vendor app** on two physical computers (nice to have, not MVP).
5. **Unknown fields**: meaning of CDB byte 3 (tag) for TX/RX, command 06 INIT, the unused INQUIRY vendor bytes, clipboard `kind` values, file-transfer tree format.
6. **Windows/macOS clients**: SCSI pass-through (Windows) / IOKit (macOS) instead of libusb.
