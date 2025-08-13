# My Hackintosh EFI – OpenCore

This is **my personal Hackintosh EFI** built with **OpenCore**, optimized for stability, performance, and full native macOS feature support.
It’s configured for my hardware but can be adapted to similar setups.

> **Disclaimer:** This EFI is for **educational purposes only**. You must own a legal copy of macOS. Hardware compatibility may vary.

---

## Table of Contents

- [My Hackintosh EFI – OpenCore](#my-hackintosh-efi--opencore)
  - [Table of Contents](#table-of-contents)
  - [BIOS Settings](#bios-settings)
    - [Disable](#disable)
    - [Enable](#enable)
  - [Features \& What’s Working](#features--whats-working)
  - [Configuration Highlights](#configuration-highlights)
  - [Notes](#notes)
  - [References](#references)

## BIOS Settings

### Disable

- Fast Boot
- Secure Boot
- Serial/COM Port
- Parallel Port
- VT-d (can be enabled if you set `DisableIoMapper` to YES)
- Compatibility Support Module (CSM).
- Thunderbolt(For initial install, as Thunderbolt can cause issues if not setup correctly)
- Intel SGX
- Intel Platform Trust
- CFG Lock (MSR 0xE2 write protection)
  - This must be off, if you can't find the option then **`ENABLE`** `AppleXcpmCfgLock`.
  - Your hack will not boot with `CFG-Lock` enabled.

### Enable

- VT-x
- Above 4G decoding.
  - This must be on, if you can't find the option then add `npci=0x2000` to `boot-args`.
  - Do not have both this option and `npci` on `boot-args` enabled at the same time.
  - 2020+ BIOS Notes: When enabling Above4G, Resizable BAR Support may become an available on some Z490 and newer motherboards. Please ensure this is **`DISABLED`** instead of set to Auto.
- Hyper-Threading
- Execute Disable Bit
- EHCI/XHCI Hand-off
- OS type: Windows 8.1/10/11 UEFI Mode
- SATA Mode: AHCI

---

## Features & What’s Working

- ✅ **Wi-Fi & Bluetooth** – Fully functional with native macOS support
- ✅ **AirDrop & Handoff** – Works between macOS and iOS devices
- ✅ **iCloud, iMessage & FaceTime** – Configured with proper SMBIOS
- ✅ **USB Mapping** – All ports mapped and recognized correctly
- ✅ **Power Management** – Sleep, wake, and CPU idle modes working smoothly
- ✅ **Audio & Network** – Functional with appropriate kexts

---

## Configuration Highlights

- **Bootloader:** OpenCore (latest stable version)
- **ACPI:** Patched for hardware compatibility
- **Kexts:** Optimized for audio, network, Wi-Fi, Bluetooth, and USB
- **SMBIOS:** Configured for full Apple services support

---

## Notes

- This EFI was created for **my exact hardware setup** — adjust `config.plist` and kexts for your build.
- Back up your data before making any changes to your system.

## References

The base for this EFI configuration was inspired and adapted from the work of [Gabriel Luchina](https://github.com/luchina-gabriel).
