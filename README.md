# armbian-sun8i-t153

External `USERPATCHES_PATH` tree for unmodified upstream [`armbian/build`](https://github.com/armbian/build) (`v26.11.0-trunk.176`), targeting **Allwinner T153 (`sun8i-t153`) / Alientek ATK-DLT153S** (Debian 13 `trixie`, `armhf`, minimal CLI).

- Mainline U-Boot `v2026.10` (open-source SPL + ARMv7 PSCI v1.0 + U-Boot Proper)
- Mainline Linux `v7.3.11` (peripheral drivers built as `=m`, ESP-Hosted SPI included)

Full workspace instructions are maintained in [`docs/armbian.md`](https://github.com/0b1000/manifest-sun8i-t153/blob/main/docs/armbian.md).

## Using Release Images

Each [GitHub Release](https://github.com/0b1000/armbian-sun8i-t153/releases) (e.g. `v26.11.0-trunk.176`) provides 3 timestamped files per build (`<ver>` = `<tag>-<YYYYMMDD-HHMM>` UTC):

- `atk-dlt153s-armbian-trixie-<ver>.img.xz` — bootable TF / SD card image (single MBR `ext4` partition starting at sector `8192`)
- `atk-dlt153s-armbian-debs-<ver>.tar.xz` — upgradeable `.deb` packages (`linux-image`, `linux-dtb`, `linux-u-boot`, inner `SHA256SUMS`)
- `SHA256SUMS-<ver>.txt` — checksums for the two archives above

Verify downloaded archives:

```bash
sha256sum -c SHA256SUMS-<ver>.txt
```

- **TF / SD Card** (replace `/dev/sdX` with your card device):
  ```bash
  xz -dc atk-dlt153s-armbian-trixie-<ver>.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync
  ```
- **In-place `.deb` upgrade** (on running Armbian):
  ```bash
  tar -xf atk-dlt153s-armbian-debs-<ver>.tar.xz && cd atk-dlt153s-armbian-debs-<ver>
  sha256sum -c SHA256SUMS
  sudo dpkg -i linux-image-current-sun8i-t153_*.deb linux-dtb-current-sun8i-t153_*.deb
  sudo dpkg -i linux-u-boot-atk-dlt153s-current_*.deb
  sudo bash -c 'source /usr/lib/u-boot/platform_install.sh && write_uboot_platform "$DIR" /dev/mmcblk0 && sync'
  sudo reboot
  ```

## Local Build & GitHub Actions

- **Standalone local build** (clone upstream `armbian/build` at `v26.11.0-trunk.176` into `../armbian-build`):
  ```bash
  (cd ../armbian-build && ./compile.sh USERPATCHES_PATH="$OLDPWD" \
    BOARD=atk-dlt153s BRANCH=current RELEASE=trixie \
    BUILD_MINIMAL=yes BUILD_DESKTOP=no KERNEL_CONFIGURE=no \
    COMPRESS_OUTPUTIMAGE="sha,xz" PREFER_DOCKER=no SYNC_CLOCK=no \
    KERNEL_GIT=shallow PESTER_TERMINAL=no)
  ```
- **GitHub Actions Release**: `.github/workflows/build.yml` runs on version tag pushes (e.g. `v26.11.0-trunk.176`) or manual `workflow_dispatch` using native `PREFER_DOCKER=no` on `ubuntu-latest` (no custom Dockerfile needed) and publishes the TF card image, `.deb` bundle, and `SHA256SUMS` to the release.
