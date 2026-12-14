# FiberHome LG6851F Pro 2.1.1 installation and recovery

[Project overview](../README.en.md) · [中文](flashing.zh-CN.md)

This guide covers installation, upgrades and recovery on slot B of the **2024 FiberHome LG6851F Pro**.

| Item | Specification |
| --- | --- |
| Hardware revision | `WKE2.094.410A01` |
| Platform and storage | MediaTek T830 (MT6990) · eMMC |
| Firmware | OpenWrt 2.1.1 · Linux 6.18.44 |
| Target partitions | `connsys_gnss_b`, `boot_b`, `rootfs_b` |

[Stock firmware and backups](#stock-firmware-access-and-backups) · [LuCI upgrade](#luci-upgrade) · [MTK installation](#mtk-installation) · [Installation history](#what-was-tested)

## Choose an installation method

| Current system | Download | How to use it |
| --- | --- | --- |
| Compatible V2.10 or 2.1.1 OpenWrt running in slot B | `LG6851F-OpenWrt-2.1.1-B-sysupgrade.tar.gz` | Upload directly to LuCI without extracting it |
| First installation from stock firmware or USB recovery of slot B | `LG6851F-OpenWrt-2.1.1-B.zip` | Extract the ZIP and use the Windows MTK utility |
| Unknown slot, different partition layout, OpenWrt in slot A only, or NAND/UBI | Stop here | Confirm the hardware and recovery path before proceeding. Do not force an upgrade. |

## Stock firmware access and backups

**Complete these checks before installing from stock firmware.** If you already run compatible OpenWrt on slot B, go to [download verification](#verify-the-download) and export your settings in LuCI.

1. **Identify the router.** Record the model, hardware revision, software version and LAN address from the stock management page. Connect reliable power, a USB data cable for flashing and an Ethernet cable for initial setup.
2. **Confirm maintenance access.** Use an authorized local maintenance session to check the active slot and read the partition table and partition contents. If you only have web access, contact the device provider for maintenance access. Confirm that stock slot A is available for recovery.
3. **Back up the eMMC user area.** Use an authorized read-only backup tool to save this unit’s `mmcblk0` and partition table to your computer. This excludes `boot0`, `boot1` and RPMB. Record the byte count and compare the SHA-256 digests of the device stream, received stream and saved file. Check the primary and backup GPTs for consistency.
4. **Prepare recovery files.** Use the saved partition table to extract the stock `connsys_gnss_b`, `boot_b` and `rootfs_b` images. Record the size and SHA-256 of each image. Keep the recovery files and checksums separate from the installation files. These three images exclude boot-slot metadata.
5. **Verify the layout.** Read the partition table in MTK without writing to the device. Compare the storage type, offsets and sizes with the [partition table](#partition-table). Stop on any mismatch or failed backup check.

> The backup contains device identifiers, calibration data and personal settings. Store it offline. Never write another unit’s disk image or calibration data to this router.

### SMS injection test and USB maintenance

The initial stock backup used an authorized USB/ADB administrator session. A separate test then confirmed command execution through the stock SMS feature. This test did not enable SSH. USB administrator access was checked separately before MTK read the partition table. With maintenance access in place, proceed directly to installation without repeating the SMS test.

## Verify the download

Download the selected file and its matching `.sha256` file from the same release. In Windows PowerShell, run the command for your file and compare the entire SHA-256 value.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\LG6851F-OpenWrt-2.1.1-B-sysupgrade.tar.gz
Get-FileHash -Algorithm SHA256 -LiteralPath .\LG6851F-OpenWrt-2.1.1-B.zip
```

## LuCI upgrade

1. Open the current router address. Go to **System → Backup / Flash Firmware**, generate a configuration archive and download it to your computer. Keep the backup private. It can contain passwords and subscription details.
2. Confirm that the device is running slot B and uses the LG6851F same-slot updater. If you have shell access, check for `bootslot=b` and `root=/dev/mmcblk0p39` in `cat /proc/cmdline`.
3. Under **Flash new firmware image**, upload the intact `-sysupgrade.tar.gz` file. Do not use the backup restore form or upload the MTK ZIP.
4. Wait for validation. Compare the displayed file size and SHA-256 with your download. Leave **Keep settings** selected. Cancel if the format is unsupported, the file is too large, validation fails or LuCI requests a forced upgrade.
5. Click **Continue** only after validation passes. Leave the router powered until it reboots. If you kept your settings, reconnect using your previous address and password.

The web updater handles the B images, boot priorities and slot B retry counter. It saves an upgrade log and any requested settings backup to shared storage. Slot A firmware stays intact. The updater checks only the headers of `boot_b` and `rootfs_b` after writing them, so verify the SHA-256 of the entire uploaded archive before confirming.

## MTK installation

Before a first installation, confirm that you can inspect boot status and read back partitions from stock slot A. The compact ZIP includes `Verify-Package.ps1` and eight files under `firmware/download_package/`. It excludes the flashing utility, drivers, stock firmware and device backups. Obtain the matching MediaTek drivers and Thin Modem Flash Tool separately and use a reliable USB data cable. The reference installation used tool version `v5.2132.00`.

1. Extract the ZIP to a short ASCII path. From the folder containing `Verify-Package.ps1`, run `.\Verify-Package.ps1` and confirm that the offline checks pass. Extract the flashing utility elsewhere and keep the firmware folder structure intact.
2. Load `firmware/download_package/download_agent/flash.xml` from this release in the flashing utility. Select **Download Only**. Do not use Format, Format All + Download or Firmware Upgrade.
3. Compare your actual partition table with the table below. Offsets are relative to `EMMC_USER`. Select only these three entries, totaling 168 MiB. Leave slot A, GPT, preloader, misc, calibration and user data unselected.

### Partition table

| Partition | Device node | Start offset | Size |
| --- | --- | --- | ---: |
| `connsys_gnss_b` | `/dev/mmcblk0p27` | `0x1ba08000` | 8 MiB |
| `boot_b` | `/dev/mmcblk0p38` | `0x22408000` | 32 MiB |
| `rootfs_b` | `/dev/mmcblk0p39` | `0x24408000` | 128 MiB |

### Write and read back

1. Select USB / Preloader and let the tool wait for the device. Connect the data port and power the router back on using the procedure for your hardware. Use the port detected on your computer. Keep power and USB connected during the write and save the tool log.
2. If the router still boots stock slot A, inspect the active slot from your existing stock maintenance shell and read back all three partitions. Match each result by partition name against `firmware/download_package/SHA256SUMS.txt` in this release.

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

Back up your settings and confirm that 2.1.1 has booted before selecting **Reset to defaults** in LuCI. The reset clears personal passwords, wireless settings, subscriptions and add-ons in the writable layer. The APN, Wi-Fi and LuCI fixes, HomeBox and external antenna controls reside in the read-only `rootfs_b` image. This procedure applies only to the LuCI reset function.

## Checks and troubleshooting

- **Cannot sign in** — Check the LAN cable, the gateway assigned to your computer and the active slot. Try the previous address if you kept settings. Disconnect other networks that also route `192.168.8.0/24`.
- **Wi-Fi or cellular service is down** — Use Ethernet to check for firmware 2.1.1, kernel 6.18.44 and slot B. Review wireless startup logs and confirm the router can read its own calibration from `fh_data`. Check the SIM and APN. Disable mobile data on your phone before testing internet access over Wi-Fi.
- **Feature checks** — Test Ethernet and both radios. Open LuCI and OpenClash, then run a LAN test in [HomeBox](http://192.168.8.1:3300/). Check the antenna status page. Connect the correct antenna before switching the external path on. Automatic band selection and NFC Wi-Fi pairing are unavailable.
- **Boot failure** — Keep the logs and use the verified stock slot A and your own recovery backup. Avoid repeated blind writes. Once networking works, test a normal reboot and a separate cold boot.

## What was tested

### Stock firmware and installation

The dates below refer to November 2026, China Standard Time (UTC+8). The November 2 installation used V2.10 on slot B. The subsequent fixes were integrated into 2.1.1.

| Date | Stage | Result |
| --- | --- | --- |
| Nov 1–2 | Stock configuration | The 2024 LG6851F Pro ran stock `RP0109` on slot B with `RP0106` on slot A. |
| Nov 2 | Stock backup | A read-only USB/ADB backup captured 3,909,091,328 bytes of eMMC user storage across 46 partitions. SHA-256 digests matched at the device, receiver and saved file. Both GPTs passed validation. |
| Nov 2 | Access and layout | The SMS test and USB administrator access checks completed separately. The MTK partition table matched the backup. Three stock B recovery images were saved for this unit. |
| Nov 2 | First write and fallback | A wireless driver fault followed the first test build. The router automatically returned to stock slot A on `RP0106`. The manual recovery job was cancelled while waiting for USB and wrote no data. |
| Nov 2, 14:02 | Slot B installation | MTK wrote the three V2.10 images totaling 168 MiB. All three partitions were read back in full from stock slot A. Their SHA-256 hashes matched before the boot target was switched to B. |
| Nov 2 | First login | A wired connection confirmed that OpenWrt was running on B. Shared `user_data` retained older settings. The configuration was exported before restoring wireless defaults for comparison. |

### Fixes and verification

| Date | Component | Result |
| --- | --- | --- |
| Nov 2, 19:15–19:35 | Cellular, wireless and reboot | Fixed APN argument handling for an empty PLMN and corrected the Wi-Fi EEPROM path. Both radios, Ethernet and cellular connectivity passed checks before and after a normal reboot. |
| Nov 3 | LuCI and OpenClash | Removing the old LuCI mappings reduced timeouts from 16 of 20 requests to 0 of 29 in a short test. The system overview and OpenClash status and configuration pages were checked. |
| Nov 3 | HomeBox and antenna controls | HomeBox 0.2.0 passed LAN upload, download and UI checks. The N78/N77 external path was switched on and off manually. The final hardware reading was off. |
| Nov 5 | 2.1.1 build | Integrated the fixes into the read-only image and checked defaults, files, image sizes and checksums. Simulated validation accepted the matching B layout and rejected slot A, an incorrect board and a malformed archive. |
| Nov 7 | Installed version | The router ran LG6851F OpenWrt 2.1.1 with Linux `6.18.44` and OpenWrt SNAPSHOT `r35183-10631d244c`. |

The three B images match across both packages. Verify the downloaded archive against the [published checksums](../SHA256SUMS.txt).
