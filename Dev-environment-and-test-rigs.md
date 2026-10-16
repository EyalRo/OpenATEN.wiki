# Dev environment and test rigs

## Loopback rig (recommended)
1. Connect both upstream USB-C cables of the switch to the same computer.
2. Install `udev/70-openaten.rules` (see `docs/setup.md`). On NixOS use `services.udev.extraRules`.
3. `pip install -e .` (or `nix develop`) then `openaten list`, `openaten loopback`, `openaten hid`.
4. Use a single long-lived process per end; avoid letting the kernel re-attach `usb-storage` between runs.

## Windows VM rig (to run the vendor app)
- QEMU/KVM, q35, SATA disk, e1000 NIC, xHCI. Windows 10 Enterprise **evaluation** ISO from Microsoft's evaluation centre (no form needed via the public fwlink).
- Unattended install with an `autounattend.xml` on a second CD (partition disk, install image index 1, local admin, auto-logon). Remember: omit `<ProductKey>` entirely or setup reports "cannot find the license terms".
- Drive the VM from the host with QMP: `send-key`, `screendump` (use an absolute path), `input-send-event` (absolute pointer) — enough to automate Win+R.
- Hot-add one bridge end with `device_add usb-host,hostbus=<n>,hostport=<path>` (**port path** survives re-enumeration; address does not).
- Run the vendor app by copying its files to the guest via a second ISO (`blockdev-change-medium` swaps media at runtime).

## Debug-output capture inside the guest (no downloads)
The vendor app logs through `OutputDebugString`. A ~30-line C# program compiled with the .NET Framework `csc.exe` that ships with Windows can read the debug buffer (`DBWIN_BUFFER` etc.) and forward each line over UDP to the host (`10.0.2.2:<port>` in QEMU user networking). Run it *before* starting the app. This is how the start-up sequence above was observed.

## Gotchas
- `timeout N` in a guest cmd line waits for a key press when stdin is not a console; use `ping -n N 127.0.0.1 >nul` as a delay.
- Starting a console program steals keyboard focus from the cmd window you are typing into.
- Host shell may be fish: wrap bash loops in `bash -c '...'`.
