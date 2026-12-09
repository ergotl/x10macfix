# x10mac — restore the MAC address of the second NIC on X10SLM-F boards

## The problem
BIOS 3.4 (`X10SLM1.308`) was flashed with `ami.bat` (AFU with `/ME`). The image contains a GbE region
(`0x10000-0x1FFFF`). It holds the NVM of the NIC built into the PCH (i217 PHY, `e1000e` driver). Supermicro's
version of this region is a template with the MAC `88:88:88:88:87:88`, so the flash replaced the original MAC.
The i210 (`igb` driver) has its own NVM and keeps its MAC.

The flash descriptor lets the CPU write to the GbE region (FLMSTR1), so the repair can be done from Linux.

## Requirements
`python3`, `ethtool` and root privileges. `flashrom` is only needed for the fallback method.

## Main method (online, through the driver)
By default, `e1000e` write-protects its NVM (`WriteProtectNVM=1`). It then rejects `ethtool -E` with
`Invalid argument` and locks the GbE flash region until the next reboot. So boot with the kernel parameter
`e1000e.WriteProtectNVM=0`:
- SystemRescue booted locally: press Tab or `e` in the boot menu and add the parameter to the kernel line.
- SystemRescue booted from netboot.xyz: open **iPXE shell** in the main menu, type
  `set params e1000e.WriteProtectNVM=0` then `exit`, and boot **Live CDs** > **SystemRescue**.
  Do not toggle "Enable rootpass" afterwards: it overwrites `${params}`.

Check with `cat /proc/cmdline`, then:
```bash
sudo ./x10mac list                          # finds the port showing 88:88:88:88:87:88
sudo ./x10mac read eno2                     # NVM details (MAC, bank, checksum)
sudo ./x10mac write eno2 00:25:90:xx:xx:xx  # automatic backup, then write through ethtool -E
```
Then power the server off completely (unplug it) and boot again. Check with `ip link` and `ethtool -P eno2`.
The driver recomputes the NVM checksum itself.

Use the MAC printed on the board's label. `list` suggests "the other NIC ±1", but that is only a hint.

## Fallback method (flash image + flashrom)
Use this if `ethtool -E` is still rejected. Boot with `modprobe.blacklist=e1000e`, otherwise the driver
locks the GbE region and flashrom cannot write it:
```bash
sudo flashrom -p internal -r dump.bin
./x10mac image show dump.bin
./x10mac image patch dump.bin 00:25:90:xx:xx:xx -o fixed.bin
sudo flashrom -p internal --ifd -i gbe -w fixed.bin
```
`image patch` writes the MAC into the valid GbE bank, sets the "checksum valid" bit and recomputes word
0x3F (words 0x00 to 0x3F must sum to 0xBABA). Only the GbE region is rewritten.

## IPMI page ("System LAN2 MAC Address")
The BMC does not read the NIC itself. The BIOS sends it the SMBIOS tables at every POST, and the `sys_info`
web page takes the MACs from them (`ParseSMBiosFile` / `get_all_sys_mac` in `ipmi.cgi`). After the rewrite,
a full POST is needed, then refresh the IPMI page. Nothing needs to change in the BMC firmware.

## Notes
- Keep the `x10mac-backup-*.bin` files created by `write`.
- Flashing the BIOS again with `/ME` will bring the problem back. With AFU, do not use `/ME`, or run this
  procedure again afterwards.
