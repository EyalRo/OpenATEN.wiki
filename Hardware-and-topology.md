# Hardware and topology

Tested: ATEN US3342 (Genesys GL3590 hub + host bridge; hub firmware rev 6891, bridge `bcdDevice` 0x6893) on a Dell XPS 15 9500 (NixOS).

## What the switch presents to a host
- Hub `0557:2414` (USB 2) and `0557:2415` (USB 3): ordinary hubs for the shared peripherals; no driver needed.
- **Only when both upstream ports are connected to live hosts**, a bridge device `05e3:0627` ("590A01 / USB Storage") appears per upstream link:
  - interface 0: mass storage (virtual CD-ROM LUN by default) — carries the vendor commands;
  - interface 1: HID mouse+keyboard (one 9-byte interrupt-IN endpoint) — receives the *other* computer's injected input.
- Connecting both upstream cables to **two ports of one computer** is a working loopback and is how everything was developed.

## Roles
INQUIRY vendor bytes (CD-ROM mode, 0x34 bytes): `+0x24 05e3 0627`, `+0x28 "GENE"`, `+0x2E` role `H` (master) / `S` (slave), `+0x2F` fw protocol (2), `+0x30` chip ('E'), `+0x31` fw version (0x6893).
The end behind the ATEN hub was `H` in every setup so far.

## Modes
- Default: LUN is a virtual **CD-ROM**. The data channel works in this mode with no setup.
- `SWITCH(2)` (vendor command 0x07) re-enumerates **both ends at once** and turns the LUN into a "Virtual Storage DEVICE" disk. The vendor app does this on start-up. Not needed for loopback.
- After a switch both ends keep their USB port path but get new device addresses → find ends by port path.

## Controllers on the test machine
Two xHCI controllers: chipset (00:14.0, also webcam/Bluetooth, USB 2 half of the USB-C ports) and Thunderbolt 3 (38:00.0, USB 3 half). No IOMMU groups unless enabled by kernel parameter.

## Hazards (learned the hard way)
1. Kernel `usb-storage` re-probing the bridge repeatedly wedged the firmware (processes hung for minutes in `usb_stor_disconnect`). Detach the driver and keep it detached.
2. **Turn-taking**: one end does TX→RX, the other RX→TX; out-of-turn commands are refused until the owed exchange is done (survives process exit and resets). The receiver must read its status block immediately or the sender never completes. See [Protocol cheat sheet](Protocol-cheat-sheet) and the [Experiment log](Experiment-log).
3. After any failed/timed-out transfer: bulk-only reset (class request 0xFF) + clear both halts.
4. udev rule must be numbered < 73 for `uaccess`.
5. Recovery from anything weird: power-cycle the switch (power + both USB-C cables).
