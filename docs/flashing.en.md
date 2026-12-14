# FiberHome LG6851F Pro 2.1.1 installation and recovery

[Project overview](../README.en.md) · [中文](flashing.zh-CN.md)

**For the LG6851F Pro with MediaTek T830 (MT6990), eMMC and slot B only.** The earlier installation used a 2024 unit with hardware revision `WKE2.094.410A01`. Other revisions have not been verified. Both 2.1.1 release candidates passed offline checks. A status report dated November 7, 2026 confirmed that one LG6851F was running 2.1.1. The report does not identify the archive or installation method used.

| Current system | Download | How to use it |
| --- | --- | --- |
| Compatible V2.10 or 2.1.1 OpenWrt running in slot B | `LG6851F-OpenWrt-2.1.1-B-sysupgrade.tar.gz` | Upload directly to LuCI without extracting it |
| First installation from stock firmware or USB recovery of slot B | `LG6851F-OpenWrt-2.1.1-B.zip` | Extract the ZIP and use the Windows MTK utility |
| Unknown slot, different partition layout, OpenWrt in slot A only, or NAND/UBI | Stop here | Confirm the hardware and recovery path before proceeding. Do not force an upgrade. |

## Back up the router and verify the download

Use a device you are authorized to maintain. Connect stable power and a LAN cable. Record the current management address and active slot. Confirm that stock firmware in slot A can boot and that you have working maintenance access. Keep this unit’s stock backup, partition table and checksums. A user-area backup of `mmcblk0` excludes eMMC `boot0`, `boot1` and RPMB. Never restore a disk image, device identity or calibration data from another router.

Download the selected file and its matching `.sha256` file from the same release. In Windows PowerShell, run the command for your file and compare the entire SHA-256 value.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\LG6851F-OpenWrt-2.1.1-B-sysupgrade.tar.gz
Get-FileHash -Algorithm SHA256 -LiteralPath .\LG6851F-OpenWrt-2.1.1-B.zip
```

## Option 1 · Upgrade slot B in LuCI

1. Open the current router address. Go to **System → Backup / Flash Firmware**, generate a configuration archive and download it to your computer. Keep the backup private. It can contain passwords and subscription details.
2. Confirm that the device is running slot B and uses the LG6851F same-slot updater. If you have shell access, check for `bootslot=b` and `root=/dev/mmcblk0p39` in `cat /proc/cmdline`.
3. Under **Flash new firmware image**, upload the intact `-sysupgrade.tar.gz` file. Do not use the backup restore form or upload the MTK ZIP.
4. Wait for validation. Compare the displayed file size and SHA-256 with your download. Leave **Keep settings** selected. Cancel if the format is unsupported, the file is too large, validation fails or LuCI requests a forced upgrade.
5. Click **Continue** only after validation passes. Leave the router powered until it reboots. If you kept your settings, reconnect using your previous address and password.

The web updater handles the B images, boot priorities and slot B retry counter. It saves an upgrade log and any requested settings backup to shared storage. Slot A firmware stays intact. The updater checks only the headers of `boot_b` and `rootfs_b` after writing them, so verify the SHA-256 of the entire uploaded archive before confirming.

## Option 2 · Write slot B using MTK

Before a first installation, confirm that you can inspect boot status and read back partitions from stock slot A. The compact ZIP includes `Verify-Package.ps1` and eight files under `firmware/download_package/`. It excludes the flashing utility, drivers, stock firmware and device backups. Obtain the matching MediaTek drivers and Thin Modem Flash Tool separately and use a reliable USB data cable. The earlier installation used tool version `v5.2132.00`.

1. Extract the ZIP to a short ASCII path. From the folder containing `Verify-Package.ps1`, run `.\Verify-Package.ps1` and confirm that the offline checks pass. Extract the flashing utility elsewhere and keep the firmware folder structure intact.
2. Load `firmware/download_package/download_agent/flash.xml` from this release in the flashing utility. Select **Download Only**. Do not use Format, Format All + Download or Firmware Upgrade.
3. Compare your actual partition table with the table below. Offsets are relative to `EMMC_USER`. Select only these three entries, totaling 168 MiB. Leave slot A, GPT, preloader, misc, calibration and user data unselected.

| Partition | Device node on the test unit | Start offset | Size |
| --- | --- | --- | ---: |
| `connsys_gnss_b` | `/dev/mmcblk0p27` | `0x1ba08000` | 8 MiB |
| `boot_b` | `/dev/mmcblk0p38` | `0x22408000` | 32 MiB |
| `rootfs_b` | `/dev/mmcblk0p39` | `0x24408000` | 128 MiB |

4. Select USB / Preloader and let the tool wait for the device. Connect the data port and power the router back on using the procedure for your hardware. Use the port detected on your computer. Keep power and USB connected during the write and save the tool log.
5. If the router still boots stock slot A, inspect the active slot from your existing stock maintenance shell and read back all three partitions. Match each result by partition name against `firmware/download_package/SHA256SUMS.txt` in this release.

```sh
cat /proc/cmdline
/sbin/quec_bootctrl -r
sha256sum /dev/mmcblk0p27 /dev/mmcblk0p38 /dev/mmcblk0p39
```

**Run the following slot switch only while booted into stock A, after all three hashes match and you have confirmed that the stock utility on your unit uses `-F` to switch slots.** Skip this step if B is already active. Stop if you cannot verify the utility or interpret the result.

```sh
grep -qw 'bootslot=a' /proc/cmdline || exit 1
/sbin/quec_bootctrl -F
sync
/sbin/quec_bootctrl -r
```

Check the final output. Reboot normally only after confirming that B is the next boot target. Do not repeatedly toggle the slot or copy another unit’s `misc` image.

## First login and factory defaults

Connect to the LAN port and let the computer obtain an IPv4 address automatically. On a clean installation, open [192.168.8.1](http://192.168.8.1/). **Both `LG6851F-Pro-2G` and `LG6851F-Pro-5G` are open by default. Anyone nearby can join.** Complete setup in a trusted environment, set the root password immediately and secure both wireless networks with encryption and passwords.

Stock firmware and OpenWrt share `mmcblk0p46` (`user_data`). Existing settings there can override the new defaults. Clearing **Keep settings** skips creation of a new backup. MTK writes only the three partitions above. Neither method guarantees removal of the old writable layer. **Do not format p46.**

To return to defaults, back up your settings, confirm that 2.1.1 has booted and then use **Reset to defaults** in LuCI. This removes personal passwords, wireless settings, subscriptions and add-ons installed later. The reset scripts should preserve the APN, Wi-Fi and web interface fixes, HomeBox and the antenna page because they are part of the read-only image. The physical Reset button follows a different path and remains untested.

## Checks and troubleshooting

- **Cannot sign in** — Check the LAN cable, the gateway assigned to your computer and the active slot. Try the previous address if you kept settings. Disconnect other networks that also route `192.168.8.0/24`.
- **Wi-Fi or cellular service is down** — Use Ethernet to check for firmware 2.1.1, kernel 6.18.44 and slot B. Review wireless startup logs and confirm the router can read its own calibration from `fh_data`. Check the SIM and APN. Disable mobile data on your phone before testing internet access over Wi-Fi.
- **Feature checks** — Test Ethernet and both radios. Open LuCI and OpenClash, then run a LAN test in [HomeBox](http://192.168.8.1:3300/). Check the antenna status page. Connect the correct antenna before switching the external path on. Automatic band selection and NFC Wi-Fi pairing are unavailable.
- **Boot failure** — Keep the logs and use the verified stock slot A and your own recovery backup. Avoid repeated blind writes. Once networking works, test a normal reboot and a separate cold boot.

## What was tested

| Date | Evidence |
| --- | --- |
| 2026-11-02 | A 2024 unit received the three V2.10 B images via MTK. All three were read back from stock A before switching to B. After repairs to automatic APN handling and the Wi-Fi calibration path, both radios, cellular service, Ethernet and one normal reboot passed. |
| 2026-11-03 | A LuCI request-handling change reduced timeouts from 16 in 20 requests to zero in 29 during a short test. HomeBox was installed. The N78/N77 external path was switched on and off and left off. No RF gain was established. |
| 2026-11-05 | The fixes were integrated into the read-only 2.1.1 image. Offline checks covered file contents, defaults, sizes and hashes. The updater accepted simulated matching B hardware and rejected slot A, the wrong board and an invalid format. |
| 2026-11-07 | A read-only status query on the router returned `FiberHome Pro LG6851F`, Linux `6.18.44` and `LG6851F OpenWrt 2.1.1 (OpenWrt SNAPSHOT r35183-10631d244c)`. |

The November 2–3 functional tests used the earlier system with fixes applied in stages. Both the LuCI and MTK release files still need separate end-to-end installation tests on hardware. Factory reset, cold boot, IPv6, long-term stability and compatibility with another unit also remain unverified.
