# Hackintosh — Gigabyte B760 AORUS ELITE DDR4

OpenCore EFI configuration for Gigabyte B760 AORUS ELITE DDR4, Intel Core i5-13400 and AMD Radeon RX 580, running macOS Sequoia.

## Overview

| Component | Version |
|---|---|
| macOS | Sequoia 15.8.3 |
| OpenCore | 1.0.8 |
| BIOS | F18 |
| SMBIOS | MacPro7,1 |
| Architecture | x86_64 |

## Hardware

| Component | Specification |
|---|---|
| Motherboard | Gigabyte B760 AORUS ELITE DDR4 |
| Processor | Intel Core i5-13400 |
| CPU Architecture | Raptor Lake — 6P + 4E / 16 Threads |
| Graphics Card | Sapphire NITRO+ Radeon RX 580 4GB |
| Integrated Graphics | Intel UHD Graphics 730 |
| Memory | 32GB DDR4 3200 MT/s |
| Ethernet | Realtek RTL8125 2.5GbE |
| Audio | Realtek ALC897 |
| macOS Storage | ZADAK TWSG3 NVMe 512GB |
| Windows Storage | Hikvision E3000 NVMe 512GB |
| Monitor | Dell P2722H — DisplayPort |
| Wi-Fi | N/A |
| Bluetooth | N/A |

## Compatibility

### Working

- [x] macOS Sequoia
- [x] AMD GPU hardware acceleration
- [x] Metal support
- [x] DisplayPort output
- [x] Ethernet
- [x] USB 2.0
- [x] Custom USB mapping
- [x] USB audio
- [x] Onboard audio detection
- [x] Sleep and wake
- [x] Shutdown and restart
- [x] Hyper-Threading
- [x] XMP
- [x] iCloud
- [x] Windows dual boot
- [x] System Integrity Protection (SIP)
- [x] Authenticated Root
- [x] Gatekeeper

### Pending Validation

- [ ] USB 3.x SuperSpeed
- [ ] USB-C SuperSpeed
- [ ] Analog audio input and output
- [ ] Ethernet 2.5Gbps link speed
- [ ] CPU maximum Turbo Boost frequency
- [ ] Extended memory stability testing
- [ ] App Store
- [ ] iMessage
- [ ] FaceTime

### Unsupported or Unavailable

- Intel UHD Graphics 730
- Wi-Fi — no compatible hardware installed
- Bluetooth — no compatible hardware installed
- AirDrop
- Handoff
- Continuity features requiring Wi-Fi or Bluetooth

## BIOS Settings

BIOS version: **F18**

| Setting | Value |
|---|---|
| Boot Mode | UEFI |
| CSM Support | Disabled |
| Secure Boot | Disabled |
| SATA Mode | AHCI |
| Intel VMD | Disabled |
| CFG Lock | Disabled |
| Resizable BAR | Disabled |
| XMP | Enabled — 3200 MT/s |

BIOS setting names and locations may vary depending on the firmware version.

## EFI Structure

```text
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/
    ├── Drivers/
    ├── Kexts/
    ├── Resources/
    ├── Tools/
    ├── config.plist
    └── OpenCore.efi
```

## Kexts

| Kext | Description |
|---|---|
| Lilu | Kernel patching framework |
| VirtualSMC | Apple SMC emulation |
| SMCProcessor | CPU sensor monitoring |
| SMCSuperIO | Hardware sensor monitoring |
| WhateverGreen | Graphics compatibility |
| AppleALC | Native audio support |
| RTL812xLucy | Realtek Ethernet support |
| USBToolBox | USB mapping framework |
| UTBMap | Custom USB port mapping |
| XHCI-unsupported | USB controller compatibility |
| NVMeFix | NVMe compatibility and power management |
| CpuTopologyRebuild | Intel hybrid CPU topology support |
| RestrictEvents | macOS compatibility patches |

## CPU Configuration

The Intel Core i5-13400 features a hybrid CPU architecture:

- 6 Performance Cores (P-Cores)
- 4 Efficiency Cores (E-Cores)
- 16 Threads
- Up to 4.6 GHz Turbo Boost
- 20MB L3 Cache

Since macOS does not natively support Intel hybrid CPU architectures, CpuTopologyRebuild is used to improve compatibility.

Current boot arguments:

```text
ctrsmt=full
```

macOS reports 6 physical cores and 16 logical threads with the current configuration. The reported topology does not necessarily represent the actual physical core count.

## Graphics

The AMD Radeon RX 580 provides native graphics compatibility with macOS Sequoia.

| Feature | Status |
|---|---|
| Hardware Acceleration | Working |
| Metal | Working |
| DisplayPort | Working |
| VRAM | 4GB |
| Intel UHD Graphics 730 | Disabled in macOS |

The integrated Intel GPU is unsupported by macOS and is not used for graphics acceleration.

## USB Mapping

USB ports were mapped using USBToolBox on Windows.

The custom USB map respects the macOS 15-port limit.

| USB Ports | Description |
|---|---|
| HS01 / SS17 | Rear USB-C |
| HS02 / SS18 | Rear red USB-A |
| HS03 / SS19 | Front USB-C |
| HS04 / SS20 | Rear USB 3.x hub |
| HS05 / SS21 | Internal device |
| HS06 / SS22 | USB hub |
| HS10 / SS26 | Front USB-A |
| HS11 | Rear USB 2.0 hub |

USB 2.0 functionality has been tested successfully.

SuperSpeed companion ports, USB-C SuperSpeed behavior and some internal port assignments remain provisional.

The front-panel USB mapping may differ depending on the computer case.

## Audio

| Setting | Value |
|---|---|
| Codec | Realtek ALC897 |
| Kext | AppleALC |
| Layout ID | 98 |

Onboard audio devices are detected by macOS. Analog audio functionality requires additional testing.

USB audio devices work correctly.

## Benchmarks

Geekbench 7.1.0 — macOS AVX2.

| Configuration | Single-Core | Multi-Core |
|---|---:|---:|
| DDR4 2400 MT/s | 1479 | 9328 |
| DDR4 3200 MT/s | 1439 | 10095 |
| DDR4 3200 MT/s without `ctrsmt=full` | 1307 | 10129 |

Enabling XMP resulted in an observed **8.22% improvement in multi-core performance**.

The current EFI configuration uses DDR4 3200 MT/s with `ctrsmt=full`.

These results represent individual benchmark runs and may vary depending on temperatures, background processes and power management.

## Security

| Feature | Status |
|---|---|
| System Integrity Protection | Enabled |
| Authenticated Root | Enabled |
| Gatekeeper | Enabled |
| Apple Secure Boot Model | Disabled |
| UEFI Secure Boot | Disabled |
| OpenCore Vault | Optional |
| Verbose Boot | Disabled |

SIP configuration:

```text
csr-active-config: 00000000
```

No root patches are currently required for the installed hardware.

## Installation

### 1. Download the EFI

Clone this repository:

```bash
git clone https://github.com/eoisaac/hackintosh-b760-aorus-elite-ddr4.git
```

Alternatively, download the repository as a ZIP file.

### 2. Configure SMBIOS

**Important: The SMBIOS identifiers have been intentionally removed from this repository.**

Before booting macOS, generate your own unique identifiers using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).

Select the following SMBIOS model:

```text
MacPro7,1
```

Open `EFI/OC/config.plist` using [ProperTree](https://github.com/corpnewt/ProperTree).

Navigate to:

```text
PlatformInfo → Generic
```

Configure the following fields:

| Field | Repository Default | Required Value |
|---|---|---|
| SystemProductName | MacPro7,1 | MacPro7,1 |
| SystemSerialNumber | Empty | Generated serial number |
| SystemUUID | Empty | Generated UUID |
| MLB | Empty | Generated board serial |
| ROM | 000000000000 | Unique 6-byte hexadecimal value |

The ROM value must be stored as a Data field, not a String.

Keep your generated identifiers private and store them securely in a password manager such as Bitwarden.

If reinstalling macOS on the same computer, reuse your existing SMBIOS identifiers to preserve your device identity.

Never publish your personal SMBIOS identifiers.

### 3. Create the macOS Installer

Follow the [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/) to create a bootable macOS installation USB drive.

Copy the configured EFI folder to the USB drive.

### 4. Configure the BIOS

Apply the BIOS settings listed in this README.

### 5. Install macOS

1. Restart the computer.
2. Press `F12` to open the motherboard boot menu.
3. Select the USB drive.
4. Boot into macOS Recovery through OpenCore.
5. Open Disk Utility.
6. Format the target macOS drive using APFS and GUID Partition Map.
7. Install macOS.
8. Complete the initial system setup.

Formatting a drive erases its contents. Make sure you select the correct drive.

### 6. Install OpenCore to the Internal SSD

Identify the macOS EFI partition:

```bash
diskutil list
```

Mount the correct EFI partition:

```bash
sudo diskutil mount diskXs1
```

Replace `diskXs1` with the actual macOS EFI partition identifier.

Copy the working EFI folder from the USB drive to the mounted EFI partition.

Restart the computer, remove the USB drive and select the macOS SSD from the BIOS boot menu.

Always verify the disk identifier before mounting or modifying an EFI partition.

## Dual Boot

macOS and Windows are installed on separate NVMe SSDs, each containing its own EFI partition.

```text
NVMe SSD 1 — macOS
├── EFI (OpenCore)
└── APFS Container

NVMe SSD 2 — Windows
├── EFI (Windows Boot Manager)
├── Microsoft Reserved
├── Windows
└── Windows Recovery
```

Windows is configured as the default BIOS boot option.

To boot macOS, press `F12` during startup and select the SSD containing OpenCore.

Both operating systems remain independently bootable.

## Known Limitations

- Intel UHD Graphics 730 is unsupported by macOS.
- Intel hybrid CPU architecture is not natively supported.
- CPU frequency monitoring may be inaccurate.
- Maximum Turbo Boost frequency has not been independently validated.
- USB SuperSpeed functionality requires additional testing.
- Analog audio requires additional testing.
- Wi-Fi and Bluetooth require additional hardware.
- Some Apple Continuity features are unavailable.
- Windows applications requiring UEFI Secure Boot may require different BIOS settings.

## Maintenance

Before updating macOS, OpenCore or any kext:

1. Create a backup of your working EFI.
2. Check compatibility with the target macOS version.
3. Update OpenCore and the required kexts.
4. Review changes to `config.plist`.
5. Validate the configuration using the matching version of `ocvalidate`.
6. Test the updated EFI using a USB drive before replacing the internal EFI.

Do not update a working EFI without a recovery option.

## Resources

- [OpenCore](https://github.com/acidanthera/OpenCorePkg)
- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)
- [OpCore Simplify](https://github.com/lzhoang2801/OpCore-Simplify)
- [ProperTree](https://github.com/corpnewt/ProperTree)
- [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)
- [USBToolBox](https://github.com/USBToolBox/tool)
- [CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild)
- [Lilu](https://github.com/acidanthera/Lilu)
- [VirtualSMC](https://github.com/acidanthera/VirtualSMC)
- [WhateverGreen](https://github.com/acidanthera/WhateverGreen)
- [AppleALC](https://github.com/acidanthera/AppleALC)
- [NVMeFix](https://github.com/acidanthera/NVMeFix)
- [RestrictEvents](https://github.com/acidanthera/RestrictEvents)

## Credits

- Acidanthera
- Dortania
- OpCore Simplify
- USBToolBox
- All developers and contributors from the Hackintosh community.

## Disclaimer

This repository is provided for educational and informational purposes.

The EFI configuration is tailored to the specific hardware listed above. Compatibility with other hardware configurations is not guaranteed.

Use this configuration at your own risk and always maintain backups of your data and working EFI.

This project is not affiliated with Apple Inc. All trademarks and third-party components belong to their respective owners and are subject to their original licenses.