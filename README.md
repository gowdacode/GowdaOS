# Gowda OS (Pure Linux)

A minimal, pure Linux operating system built directly from the official Linux Kernel and standalone BusyBox, featuring:
- Self-booting SYSLINUX disk image (gowda-boot.img)
- Encrypted HTTPS support (curl + SSL certificates)
- Hourly atomic SHA-256 verified auto-updates (gowda-update) & rollback (gowda-rollback)
- Automated weekly cloud builds via GitHub Actions

## Run in QEMU
Download gowda-boot.img from the Latest Release (https://github.com/gowdacode/GowdaOS/releases/latest) and run:

    qemu-system-x86_64 -m 256 -hda gowda-boot.img -netdev user,id=n1 -device e1000,netdev=n1 -nographic
