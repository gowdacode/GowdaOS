# Gowda OS

A lightweight, privacy-first, open-source Linux desktop operating system built directly from the official Linux Kernel and Alpine Linux, with automated weekly cloud builds for **x86_64** (Intel/AMD PCs & VMs) and **ARM64** (Apple Silicon VMs & ARM devices).

## Features
- **Universal Boot:** Supports BIOS, UEFI, Portable USB, Permanent Install, VirtualBox, and VMware.
- **Clean Desktop:** Slim top bar, floating bottom dock, macOS-style window buttons, Windows-style snapping (`Super + Arrows`), Spotlight launcher (`Super + Space`), and Task Manager (`Ctrl + Shift + Esc`).
- **Curated App Store (`gowda-store`):** 30+ free, open-source, privacy-first apps plus 1-click Flathub support.
- **Automatic Kernel Updates & Rollback:** `gowda-update` pulls SHA-256 verified kernels from GitHub Releases; `gowda-rollback` restores the previous kernel.
- **Built-in VM Support:** Preconfigured VirtualBox Guest Additions and Open VM Tools (smooth mouse, auto-resize, and 2-way copy-paste).

## Default Login
- **Username:** `Gowda`
- **Password:** `Gowda@Linux`

## Quick Start (VirtualBox / VMware)
1. Download the latest `gowda-desktop.vdi.gz` (VirtualBox) or `gowda-desktop.vmdk.gz` (VMware) from [Releases](https://github.com/gowdacode/GowdaOS/releases/latest).
2. Unzip it (`gunzip gowda-desktop.vdi.gz`).
3. Create a Linux 64-bit VM with **2 GB+ RAM**, **2 CPUs**, **EFI enabled**, and **128 MB Video Memory (VMSVGA)**, then attach the disk.
