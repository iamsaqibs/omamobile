<!-- SPDX-License-Identifier: MIT -->

# OnePlus 9 Pro (`lemonadep`): notes

One phone: an LE2120 (China model) on `LE2120_14.0.0.1901(CN01)`, ColorOS 14, bootloader unlocked. Kernel: [LuCiLuna/oneplus9pro-arch](https://github.com/LuCiLuna/oneplus9pro-arch) (GPL-2.0) at the commit `tools/lemonadep-kernel` pins, not linux-omamobile.

## 2026-12-25: installed on `boot_a`, hardware pass

`boot_a` flashed on 2026-12-24 with the header-v2 `boot.img` built without `CMDLINE_EXTRA`; root on `userdata`. "Seen" means read from the running phone. Nobody has yet judged the screen, the sound or the camera picture by eye or ear.

| Block | Seen on the phone | Not tried |
| --- | --- | --- |
| Boot | kernel `7.4.0-omamobile-lemonadep+` from flash; one autologin, no failed units | cold boot with the cable out |
| Storage | ext4 root on `userdata`; only `userdata` writable | |
| Display | 1440x3216 and 1080x2412 at 120, 90 and 60 Hz, vsync counts match each, no underruns; rotations; DPMS off and on; brightness | how it looks |
| GPU, touch | Hyprland on freedreno `FD660`; PIN typed on the lock screen | |
| Wi-Fi | connects with the address the modem holds; ping | |
| Bluetooth | powered with the modem's address; a scan found devices | pairing, audio |
| NFC | `neard` started: `nfc0` powered and polling | reading a tag |
| Modem | one stable modem with two SIM cards, registered while roaming, only 2G (EDGE) seen; 2G, 3G and 4G allowed, and the network rejects this SIM on LTE (cause 15, no suitable cells in the location area) and on UMTS (cause 15; packet service, cause 14, not allowed in this PLMN). Registration took more than 40 s after boot | another SIM, another network, calls, SMS, mobile data, 5G, eSIM |
| GNSS | NMEA, up to 4 satellites with signal indoors | a position fix, GeoClue, apps |
| Sensors | accelerometer, light, proximity and compass through `ssccli` and `iio-sensor-proxy` | turning the phone, covering the sensor; no gyroscope is exposed |
| Speakers, mics | both speakers (left is the top one) through the limiter, measured with the mics; both mics; earpiece as the card profile `HiFi (Earpiece, Headphones, Mic)` | call audio, USB-C headphones |
| Haptics | `feedbackd`'s effects accepted by the driver | feeling it |
| Torch | lights (the back cameras see it); the quick-settings tile turns it on and off with the `white:flash` fallback in `omamobile-shell` 0.2.190 | the tile by finger |
| Cameras | all five capture at about 30 fps; colour frames from `imx789` (main), `imx766`, `imx471` (front) and `ov08a10`; `gc02m1b` (mono) raw only. The Camera app finds all five and streams the main one | picture quality, focus, photos from the app; there are no tuning files |
| Battery | gauge reads; charging over USB | wireless charging |
| Buttons | power, volume and alert-slider input devices exist | pressing them |
| Suspend | turned off (`packages/omamobile-device-lemonadep/no-suspend.conf`) | |
| Fingerprint | no | |

Needs, beyond the device package: `packages/modemmanager` (two SIMs, GPS), `packages/libcamera` 0.7.2-4.24 (the sensors' gain models; without them every frame is black) and `packages/omamobile-shell` 0.2.190 (the torch tile). The first two were built on the phone with `makepkg`, and the tile's change was applied by hand to the installed shell; none was built with `tools/build-packages`.

Open problems:

- **Compositor crash, seen once.** Turning the screen on with `hyprctl` dpms killed Hyprland, which came back in safe mode (no config, no shell) until the next boot. No core dump or signal record; eight more off/on cycles under `strace`, some locked, did not repeat it.
- **Login loop, seen once** on the first boot of the installed system: the first autologin session died and every later try failed with `sddm-helper exited with 5`, more than 3000 times, until `sddm` was restarted by hand. Why the first one died is not known. The device package now turns on `omamobile-sddm-guard`, which restarts `sddm` when that happens; the guard has not had to act on this phone.
- **A camera sensor timed out at boot, once** (`ov08a10`, I2C error -110), and no camera appeared at all. Binding it again by hand brought all five back. `omamobile-lemonadep-cameras` now probes such a sensor again at boot; it has not had to act on a real failure yet, only in its test.
- **Two modem backup files are not served.** `rmtfs` looks for `oem_stanvbk` and `oem_dycnvbk`; this phone's partitions are `oplusstanvbk_a`/`_b` and `oplusdycnvbk`. The modem registers without them; what they would change is not known.
- **Earpiece:** the first sound right after switching to the earpiece profile also came from the bottom speaker.
- **Slot not marked successful**, see [Persistent install](#persistent-install).

## 2026-12-24: first boot of Omarchy, from a RAM-booted image

`fastboot boot` of the same image format, `boot_a` untouched: USB network and SSH, the msm panel, freedreno, touch, Wi-Fi and the battery gauge worked first time; the root filesystem was 218 GB.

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
tools/lemonadep-host tools/build-packages --local lemonadep packages/modemmanager packages/libcamera \
  packages/omamobile-shell packages/omamobile-device-lemonadep   # libcamera is very slow under emulation; see the note above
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
- **Reaching fastboot.** From the installed system `systemctl reboot --reboot-argument=bootloader` works. `reboot-to bootloader` was ignored on the first RAM boot. From Android, `adb reboot bootloader`; by hand, hold Volume Up + Volume Down with Power.
- **Never `--set-active=b`.** Slot B is marked unbootable on the tested phone. Work only on slot A.
- **`vendor_boot`'s DTB must be in the image.** ABL refuses it otherwise; the kernel ignores the blob and uses its built-in tree. The custom `dtbo` is refused too.
- **A host-mounted image didn't grow.** The phone's clock reads 1970 in the initramfs, so `resize2fs` saw a mount time newer than the last check. `tools/lemonadep-provision` clears the mount time. Not yet tried on a fresh flash: the phone above was grown by hand with `resize2fs /dev/sda20`.
- **`aquamarine` 0.16.0-1 no longer installs** (built for `libdisplay-info.so=3`): the pin moved to `-2`.
- **The modem partitions are only read.** `rmtfs` runs with `-r`, and its drop-in refuses to start unless `modemst1`, `modemst2`, `fsg` and `fsc` are read-only at the block level. So what the modem writes, the lifted GPS engine lock included, should not outlive a reboot (not checked).
- **GPS answered `GeneralError`** until ModemManager registered as the engine's master client and then lifted the engine lock Android had left (session status 7).
- **Mic capture was noise** at the default 24-bit format; the sound card needs 16-bit (`51-lemonadep-s16.conf`).
- **Two SIM cards made ModemManager re-probe the modem forever** (`packages/modemmanager` `0001`).
- **The CMA pool is 32 MB,** too small for camera buffers: only the `system` DMA heap is open to the `video` group.
- Two of Omarchy's `hardware/qualcomm` steps fail at first boot (`dtb-uki`, `firmware`): they are for Windows-on-ARM laptops and need a package index the phone doesn't trust yet.

## Back to stock

```sh
fastboot flash boot_a STOCK/boot.img
fastboot erase userdata                # ColorOS formats it on the next boot
fastboot reboot
```

## Persistent install

Done on the tested phone on 2026-12-24, with the owner's consent: `fastboot flash boot_a boot.img`, no `vbmeta` write. To repeat it, build the image with `VENDOR_BOOT=STOCK/vendor_boot.img tools/lemonadep-boot` and no `CMDLINE_EXTRA` (`panic=10`; `INITRAMFS_USB_RECOVERY=no` is in `device.conf`).

**The slot is not marked successful.** Flashing cleared the flag, nothing on the phone sets it, and `boot_b` is unbootable. Each boot uses one of `boot_a`'s tries (7 after `fastboot --set-active=a`); when they run out the bootloader is expected to give up on the slot, so until it is marked, run `fastboot --set-active=a` every few boots.

**Marking it** writes four GPT sectors on `sde` (the `CONTRIBUTING.md` §3.1 entry). **It has not been run:** the bootloader (`abl_a`) is on `sde` too, and no unbrick package for the China LE2120 was confirmed, so the owner has to accept that a bad write may not be recoverable. Flags read from the phone before, on 2026-12-25: `boot_a` priority 3, active, retry 6, successful no, unbootable no; `boot_b` priority 2, not active, retry 5, successful yes, unbootable yes. The dry run plans one change, `boot_a`'s attributes `0x0037000000000000` to `0x0077000000000000`, with the CRCs.

```sh
# the phone running from boot_a; the storage guard keeps sde read-only
tools/mark-slot-b --device lemonadep                  # the plan; writes nothing
tools/phone-ssh blockdev --setrw /dev/sde
tools/mark-slot-b --device lemonadep --write          # asks you to type: mark boot_a
tools/mark-slot-b --device lemonadep                  # must say "already marked successful"
tools/phone-ssh blockdev --setro /dev/sde
tools/phone-ssh systemctl reboot
```

`fastboot --set-active=a` and flashing `boot_a` are both expected to clear the mark: run this again after either.

**Rollback.** The tool saves the four old and new sectors on the computer before writing (`~/android/reference/lemonadep/mark-slot-a-sde/`); run again after an interrupted write, it finishes it or puts the old sectors back. That needs Linux still running, so **do not restart the phone after a failed write**. If the phone no longer starts but still reaches fastboot (Volume Up + Volume Down + Power), `fastboot flash boot_a STOCK/boot.img` is the way back to stock. If the table itself is damaged the bootloader may not load at all; what is left then is Qualcomm's emergency download mode with a package for this model, not confirmed to exist.

## Test suite

`tests/all`, run test by test in `tools/lemonadep-host` on 2026-12-24: `boot-method`, `initramfs-steps`, `images-layout` pass with these changes. `kernel-pr-check`, `local-builds` and the felix, lynx and panther package tests fail the same way on a clean upstream checkout in that container. `kexec` failed once in the full run and passed alone, both clean and changed.

On 2026-12-25, rebased on upstream `5e3e8752`, in the same container (no `cc`, `make`, `patch` or `dbus`):

- `tests/packages`: 567 ok and 40 not ok on this branch; 565 ok and the same 40 not ok lines on the upstream base. `omamobile-device-lemonadep` passes; `omamobile-shell` fails at `omamobile-setup-user` on both.
- The tests that read device descriptors pass, except `local-builds`, which fails the same way on the base.
- `tests/mark-slot-b` passes in the Arch build image; this container's `sfdisk` is too old and it skips.
- `tools/pr-check upstream/main` passes.
- `tools/phone-smoke` on the phone, with the packages built before the rebase: the one required check not ok is `boot` (slot `a`; the project's builds boot from `b`). Also not ok: new `dmesg` errors, and the compositor's unit failed on the first boot.
