# Hackintosh EFI — ASUS ROG Zephyrus G14 (2021)

> **Project status:** Experimental, partially functional macOS Tahoe installation. EFI upload pending inspection and removal of machine-specific identifiers. This is a record of a real installation, not a claim of full compatibility.

## Overview

This repository documents the process of getting macOS Tahoe running on an AMD-based ASUS ROG Zephyrus G14 with an NVIDIA GeForce RTX 3060. The goal is to preserve a useful recovery reference and help other owners understand the limitations before attempting their own installation.

The RTX 3060 is **not supported by macOS**. Graphics acceleration relies on the integrated AMD Radeon GPU instead. This distinction is critical: this project does not enable NVIDIA acceleration.

## Hardware and software

| Component | Configuration |
|---|---|
| Laptop | ASUS ROG Zephyrus G14, 2021 (GA401QM) |
| Processor | AMD Ryzen 5000 HS series; exact SKU to be verified |
| Integrated GPU | AMD Radeon Vega, PCI device ID 0x1638 |
| Dedicated GPU | NVIDIA GeForce RTX 3060, disabled for macOS use |
| Wireless | MediaTek MT7921 |
| Bluetooth | MediaTek combo adapter; macOS reported BCM_4350C2 / Off / NULL during troubleshooting |
| OS | macOS Tahoe (26); exact build pending verification |
| Bootloader | OpenCore; exact release pending verification |
| SMBIOS | MacBookPro16,2 (as configured during testing) |

## Compatibility matrix

Status reflects observed behavior on the original machine, not independent validation on every GA401 variant.

| Feature | Status | Notes |
|---|---|---|
| macOS installation and boot | Working | Installed and booted successfully |
| Internal SSD boot | Working | No longer dependent on installer USB |
| AMD integrated graphics | Working in testing | Initially showed 7 MB VRAM; acceleration subsequently restored using NootedRed |
| RTX 3060 acceleration | Unsupported | Disabled/unused under macOS |
| Wi-Fi | Partial | Home and another private network worked; office network authentication failed |
| Bluetooth | Not working | Controller appeared off or unavailable |
| Trackpad | Working | Gestures reported working |
| Volume keys | Working | Keyboard volume controls reported working |
| Display brightness keys | Not working | Backlight control remains unresolved |
| Keyboard backlight | Not working / unresolved | Exact behavior to be verified |
| Battery reporting | Working in testing | Full charge capacity reported as 3395 mAh; condition Normal |
| Fans and thermal management | Partial | Fans continue spinning around 2500–3000 RPM even during light usage; Windows-like zero-RPM behavior not achieved |
| USB stability | Partial | Periodic stutter associated with a connected phone disappeared after disconnecting it |
| Camera | Partial | Camera worked in Google Meet; Zoom camera permission/access issue unresolved |
| Audio output/input | Not fully validated | AppleALC configured; all endpoints not independently confirmed |
| Sleep/wake, external displays, HDMI, microphone, iServices | Not fully tested | Do not assume support |
| Native iOS development | Partial | Xcode downloaded; CLI initially pointed to Command Line Tools; complete build workflow not verified |
| Homebrew | Not working at time of testing | Installation issue unresolved; Homebrew is not inherently Apple Silicon-only |

## Architecture

```text
UEFI firmware
  -> OpenCore (EFI/BOOT and EFI/OC)
     -> ACPI tables and AMD kernel patches
     -> macOS kernel and hardware-specific kexts
        -> AMD integrated graphics via NootedRed
        -> input, audio and networking components
```

OpenCore provides the boot environment and injects hardware configuration. ACPI overrides describe or adapt platform devices. Kexts extend macOS hardware support. None of these components can make the Ampere NVIDIA GPU natively supported.

## Configuration inventory

The following inventory comes from the troubleshooting record. Exact file names, enabled flags, hashes, dependency ordering, kernel patches and versions must be reconciled against the actual EFI before a release.

### ACPI

| Entry (recorded name) | Purpose / status |
|---|---|
| SSDT-ALS0 | Ambient light sensor-related compatibility |
| SSDT-EC | Embedded controller compatibility |
| SSDT-HPET | High Precision Event Timer / interrupt compatibility |
| SSDT-PLUG-ALT | Processor power-management-related device properties |
| SSDT-USBX | USB power properties |
| SSDT-USB-Reset | USB controller/device compatibility |
| SSDT-ALIBFix | AMD platform-specific ACPI workaround |
| SSDT-RMNE | Network/device naming compatibility; exact implementation pending inspection |
| Disable_GPU_GPP0 | Recorded as disabled in the ACPI configuration |
| Disable_Network_GPP4 | Recorded as enabled; inspect AML and actual PCI path before reuse |

Names alone do not prove what an AML table does. In particular, the disabled GPU SSDT does not prove how the NVIDIA GPU was ultimately disabled. Verify the actual configuration and ACPI paths before modifying any entry.

### Kernel extensions

| Component | Purpose | Recorded version / state |
|---|---|---|
| Lilu | Patch framework used by dependent kexts | 1.7.3 |
| NootedRed | AMD Vega iGPU graphics support | Enabled during graphics fix; version pending |
| AppleALC | AppleHDA audio compatibility | Layout ID 33 recorded |
| VoodooI2C / VoodooI2CHID / VoodooInput | I2C input devices and gestures | Versions pending |
| AirportMtkWlan | Experimental MediaTek Wi-Fi support | Home Wi-Fi working; enterprise/office issue unresolved |
| BlueToolFixup | Bluetooth compatibility patch | 2.7.3, did not resolve Bluetooth |
| SimpleMtkBtFw | Experimental MediaTek Bluetooth firmware loading | 1.0.0, did not resolve Bluetooth |
| AirportMtkBt | Alternative investigated | v2 located; successful installation not confirmed |

Other boot-critical extensions, drivers and AMD kernel patches will be enumerated after the EFI is inspected. Do not interpret this table as a complete dependency list.

### Device properties and platform identity

- Audio layout-id: 33 was recorded during testing.
- SMBIOS model: MacBookPro16,2 was used during the experiment. Compatibility with the exact Tahoe build and any related patches must be verified from the final configuration.
- Generate your own unique SystemSerialNumber, MLB, SystemUUID and ROM values. Never copy another machine's identity or publish your own.
- Do not change PCI paths or inject GPU properties based solely on another laptop's configuration.

## Troubleshooting chronology

1. **Boot and installation:** OpenCore was used to install and start macOS. The EFI was subsequently moved to the internal boot partition so the laptop could start without the USB installer.
2. **Graphics:** Initially, macOS reported only 7 MB of video memory, indicating lack of acceleration. NootedRed was enabled and graphics were subsequently reported working. NVIDIA remained unsupported.
3. **Wi-Fi:** AirportMtkWlan was added for the MT7921. Home Wi-Fi and another private network worked. Office Wi-Fi repeatedly rejected authentication; logs included IOCTL e0822403. The underlying cause was not established.
4. **Bluetooth:** BlueToolFixup and SimpleMtkBtFw were investigated. The controller remained Off/NULL. AirportMtkBt v2 was identified as another avenue but not validated.
5. **Input:** Trackpad gestures and volume keys worked. Display brightness controls and keyboard backlight remained unresolved.
6. **Periodic stutter:** A recurring lag roughly every five seconds was traced in testing to a connected USB phone. Disconnecting the phone stopped the observed lag; root cause was not established.
7. **Power and thermals:** Battery statistics were visible, but sustained low-speed fan operation remained an issue. CPU, GPU power states and thermal management were not fully optimized.
8. **Development environment:** Node.js and npm were available. Xcode was downloaded after xcodebuild reported that the active developer directory pointed to Command Line Tools. Homebrew setup and Zoom camera access remained unresolved.
9. **Checkpoints:** Backups named EFI-WiFi-Working and EFI-WiFi-Graphics-Working were retained. The final active EFI and these checkpoints should be compared before publication.

## Installation and recovery guide

### Before starting

- Match your hardware against the table above, including motherboard variant, wireless card and GPU.
- Back up all user data, the original EFI, and any Windows recovery keys. Keep bootable recovery media separate from the disk you intend to modify.
- Read the [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/), including its AMD and troubleshooting sections. AMD laptop support is not the same as standard Intel or AMD desktop support.
- Review [NootedRed documentation](https://github.com/ChefKissInc/NootedRed) and [AMD kernel patches](https://github.com/AMD-OSX/AMD_Vanilla) for the exact macOS version.
- Firmware settings, partition scheme and exact installer preparation used in the original experiment are pending verification. Do not blindly change BIOS options or erase a disk.

### Prepare and validate the EFI

Once a sanitized EFI is published:

1. Obtain macOS installation/recovery media from Apple where permitted; this repository does not distribute macOS.
2. Prepare a separate UEFI bootable USB and place the EFI directory at the root of its FAT32 EFI system partition.
3. Inspect config.plist using a plist-aware editor, reconcile all ACPI, kext and driver paths, and generate your own platform identity.
4. Validate using ocvalidate from the matching OpenCore release. Validation checks configuration structure, not hardware compatibility.
5. Boot the USB from the UEFI boot menu. Keep verbose diagnostics available and preserve logs privately.
6. Test the installer and hardware before changing the internal EFI. Install only to the intended volume after confirming backups.
7. Once the USB EFI is proven, mount the internal EFI partition and back it up before copying the tested EFI. Keep a recovery USB available.

### Useful diagnostics

```bash
diskutil list
system_profiler SPHardwareDataType SPDisplaysDataType SPAirPortDataType SPBluetoothDataType SPPowerDataType
pmset -g batt
kmutil showloaded
xcode-select -p
```

Redact serial numbers, UUIDs, network addresses, personal paths and credentials before sharing output.

## Benefits and trade-offs

**Benefits:** macOS desktop and typography, native Unix-style tooling, functioning integrated graphics, working trackpad gestures, and the ability to boot without external media.

**Trade-offs:** no RTX acceleration or CUDA, incomplete wireless and Bluetooth compatibility, unresolved brightness and thermal behavior, possible USB and sleep issues, and more maintenance than an officially supported Mac. macOS updates can break experimental drivers. Xcode and mobile-development workflows require separate validation.

## Roadmap and maintenance status

- [ ] Inspect and publish sanitized EFI with exact component versions and checksums.
- [ ] Verify AMD kernel patches, ACPI contents and OpenCore version.
- [ ] Resolve Bluetooth and office Wi-Fi.
- [ ] Investigate brightness controls, keyboard backlight and power management.
- [ ] Test sleep, wake, external displays, all audio endpoints and USB ports.
- [ ] Verify Xcode, simulators, Homebrew and camera permissions.
- [ ] Measure fan speed, temperature and battery discharge under controlled workloads.

Development is paused while evaluating Linux as a daily driver. This repository is an archival technical reference, not a promise of continued support.

## Security and recovery

The public EFI will be sanitized before publication. Keep the original, unmodified machine-specific EFI in a separate private offline backup. Never commit serial numbers, MLB, SystemUUID, ROM, credentials, private keys, personal logs, or NVRAM dumps. Public Git history is persistent even after deleting a file.

## Credits and licensing

- [Acidanthera / OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/)
- [Lilu](https://github.com/acidanthera/Lilu)
- [AppleALC](https://github.com/acidanthera/AppleALC)
- [NootedRed](https://github.com/ChefKissInc/NootedRed)
- [AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla)
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)

Third-party components retain their own licenses; redistribution permissions and attribution must be checked before uploading binaries. No blanket license is asserted over third-party files. Apple macOS licensing restricts installation to Apple-branded hardware; this project is an unofficial technical record and is not endorsed by Apple or ASUS.

## Contributing

Issues and corrections are welcome. Include laptop model, CPU, macOS build, OpenCore version, relevant kext versions, reproduction steps and sanitized logs. Clearly distinguish tested results from hypotheses. Never attach an unsanitized config.plist.

