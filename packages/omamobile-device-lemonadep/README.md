# omamobile-device-lemonadep

The OnePlus 9 Pro's device package: USB networking and SSH, the Adreno
userland, storage rules, and the pieces that make its hardware work:

- **Modem:** `rmtfs` with `-r -P -s`, so the modem's storage partitions are
  only read, plus `tqftpserv` and ModemManager. Its drop-in refuses to start
  unless those partitions are read-only at the block level.
- **Wi-Fi and Bluetooth addresses:** read from the modem at boot.
- **Sensors:** `hexagonrpcd` serves the sensor DSP this phone's own registry
  (`tools/lemonadep-firmware`), then `iio-sensor-proxy` reads it.
- **Audio:** the sound card profile, a 16-bit rule and a speaker limiter. They
  are fetched at build time, with `sns_reg.conf`, from the GPL-2.0 port the
  kernel comes from (LuCiLuna/oneplus9pro-arch, pinned by commit and sha256).
- **Cameras:** a sensor that times out at boot is probed again; without it no
  camera appears.
- **Haptics:** a udev rule so feedbackd finds the motor.
- **Login:** `omamobile-sddm-guard` is turned on, since the autologin loop it
  stops was seen once on this phone.

GPS and two SIM cards need the patched `packages/modemmanager` (the recipe asks
for that version); the cameras need `packages/libcamera` 0.7.2-4.24.

`test/all` checks the recipe without building it. What was tried on a phone is
in `device/lemonadep/NOTES.md`.
