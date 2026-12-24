<!-- SPDX-License-Identifier: MIT -->

# OnePlus 9 Pro (`lemonadep`): notes

One phone: an LE2120 (China model) on `LE2120_14.0.0.1901(CN01)`, ColorOS 14, bootloader unlocked. Kernel: [LuCiLuna/oneplus9pro-arch](https://github.com/LuCiLuna/oneplus9pro-arch) (GPL-2.0) at the commit `tools/lemonadep-kernel` pins, not linux-omamobile.

## 2026-12-24: first boot of Omarchy, from a RAM-booted image

`fastboot boot` of a header-v2 `boot.img`, root on `userdata`. Stock `boot_a` was not written.

| Block | Seen on the phone |
| --- | --- |
| Boot, USB | kernel `7.4.0-omamobile-lemonadep+`; USB network and serial; SSH |
| Storage | ext4 root on `userdata`, grown to 218 GB; the guard leaves only `userdata` writable |
| Display | msm DSI panel, 1440x3216 at 120 Hz, scale 3 |
| GPU | Hyprland renders on freedreno, `FD660` (Arch Linux ARM's Mesa 26.3.3) |
| Touch | PIN typed on the lock screen; Omarchy home screen |
| Wi-Fi | ath11k (QCA6490, hw2.1) connected by the owner; ping and HTTPS over it pass, time syncs |
| Bluetooth | `hci0` exists; **not scanned or paired** |
| Audio | ALSA card registers; **no sound tested** (no UCM profile) |
| DSPs | adsp, cdsp, slpi up; the modem is not started |
| Battery | gauge reads capacity and temperature; charging over USB |
| Firewall | `ufw` enabled by hand on the running phone; a new SSH connection over USB still got in |

Not tested: cameras, sensors, haptics, GNSS, NFC, modem (calls, SMS, data), buttons. Suspend is turned off (`packages/omamobile-device-lemonadep/no-suspend.conf`). There is **no persistent install**: any restart boots the stock `boot_a`, and ColorOS then finds a `userdata` it can't read and offers to wipe it.

## Build and boot

On a Mac or any host with Docker. `tools/lemonadep-host` runs the Linux-only repository tools in a container.

```sh
tools/lemonadep-kernel                                   # kernel, DTB, modules
tools/lemonadep-payload OTA.zip|URL STOCK boot vendor_boot dtbo vbmeta vendor odm
VENDOR_BOOT=STOCK/vendor_boot.img CMDLINE_EXTRA=omamobile.initramfs tools/lemonadep-boot
fastboot boot ~/omamobile-kernel/out-lemonadep/images/boot.img   # writes nothing
```

With that RAM-only image running, read every partition except `userdata`, `super` and `rawdump` off the phone over SSH and check each SHA-256. Do this before the first write: `persist` and the modem partitions are this phone's own.

```sh
tools/lemonadep-firmware STOCK BACKUP FIRMWARE           # proprietary: never commit
tools/lemonadep-host tools/local-key-init lemonadep
tools/lemonadep-host tools/fetch-published --channel stable "$PWD/out/lemonadep-published"
# delete from that folder: mesa*, vulkan-panfrost, vulkan-mesa-implicit-layers, linux-omamobile,
# omamobile-boot-update, omamobile-device-*, omamobile-telephony-*
tools/lemonadep-host tools/build-packages --local lemonadep --import "$PWD/out/lemonadep-published" \
  packages/omamobile-device-lemonadep
# a --local build does not read rootfs/packages.pinned: bring the aquamarine pin in by hand
R=out/lemonadep/repo/aarch64; pin=$(grep -E '^[0-9a-f]{64} .*/aquamarine-' rootfs/packages.pinned)
rm -f "$R"/aquamarine-*
curl -fsSL -o "$R/${pin##*/}" "${pin#* }" && echo "${pin%% *}  $R/${pin##*/}" | shasum -a 256 -c
tools/lemonadep-host tools/build-packages --local lemonadep packages/omamobile-device-lemonadep
tools/lemonadep-host tools/build-rootfs --local lemonadep --allow-missing "mesa vulkan-panfrost" --keep-raw
PHONE_USER=me PHONE_PIN=123456 tools/lemonadep-provision IMAGE.img FIRMWARE private.img
img2simg private.img private.simg                      # Debian: android-sdk-libsparse-utils
VENDOR_BOOT=STOCK/vendor_boot.img CMDLINE_EXTRA=panic=0 tools/lemonadep-boot
fastboot erase userdata && fastboot flash userdata private.simg    # ERASES ANDROID DATA
fastboot boot ~/omamobile-kernel/out-lemonadep/images/boot.img
```

`panic=0`: with stock `boot_a` in place, a panic must hang rather than restart into ColorOS.

After the first boot, `pacman` refuses the image's `[omamobile]` index until your local key is added on the phone (`docs/RELEASES.md`, contributors' builds): `pacman-key --add public.asc && pacman-key --lsign-key FINGERPRINT`.

## Things that cost time

- **Flash a sparse image.** fastboot 37.0.3 fails on the raw 12 GB file (`Failed reading from userdata`): for a raw image it splits itself, it reads the whole file into memory to move an AVB footer.
- **Don't run `reboot-to bootloader`.** This ABL ignores it. Reach fastboot with `adb reboot bootloader` from Android, or hold Volume Up + Volume Down with Power.
- **Never `--set-active=b`.** Slot B is marked unbootable on the tested phone. Work only on slot A.
- **`vendor_boot`'s DTB must be in the image.** ABL refuses it otherwise; the kernel ignores the blob and uses its built-in tree. The custom `dtbo` is refused too.
- **A host-mounted image didn't grow.** The phone's clock reads 1970 in the initramfs, so `resize2fs` saw a mount time newer than the last check. `tools/lemonadep-provision` clears the mount time. Not yet tried on a fresh flash: the phone above was grown by hand with `resize2fs /dev/sda20`.
- **`aquamarine` 0.16.0-1 no longer installs** (built for `libdisplay-info.so=3`): the pin moved to `-2`.
- Two of Omarchy's `hardware/qualcomm` steps fail at first boot (`dtb-uki`, `firmware`): they are for Windows-on-ARM laptops and need a package index the phone doesn't trust yet.

## Back to stock

```sh
fastboot flash boot_a STOCK/boot.img   # only if boot_a was ever flashed
fastboot erase userdata                # ColorOS formats it on the next boot
fastboot reboot
```

## Before a persistent install

Flashing `boot_a` is a `CONTRIBUTING.md` §3.1 event and **has not been done**.

- Image: `VENDOR_BOOT=STOCK/vendor_boot.img tools/lemonadep-boot` with no `CMDLINE_EXTRA` (`panic=10`; `INITRAMFS_USB_RECOVERY=no` is in `device.conf`). Built, not booted.
- No `vbmeta` write is planned: the RAM-booted image needed none.
- Slot flags before any flash (GPT attributes, read-only): `boot_a` successful=1 retry=6, `boot_b` unbootable=1.
- A fastboot flash of a boot partition clears `slot-successful` on Qualcomm A/B phones (`CONTRIBUTING.md` §3.1), and the bootloader gives up on an unmarked slot when its retries run out. So: check `fastboot getvar slot-successful:a` right after the flash, and the retry count on later boots. Marking the slot from Linux means writing the GPT on `sde`, which the guard keeps read-only: that write needs its own §3.1 decision.

## Test suite

`tests/all`, run test by test in `tools/lemonadep-host` on 2026-12-24: `boot-method`, `initramfs-steps`, `images-layout` pass with these changes. `kernel-pr-check`, `local-builds` and the felix, lynx and panther package tests fail the same way on a clean upstream checkout in that container. `kexec` failed once in the full run and passed alone, both clean and changed.
