# Hackintosh EFI — ASUS ROG Zephyrus G14 (2021)

> **Testing scope: one physical laptop only.** Everything described here was tested exclusively on my personal ASUS ROG Zephyrus G14 (2021, GA401QM). No other laptop, even another GA401QM, has been tested. This is a personal proof of concept, not a universal EFI or compatibility guarantee.
>
> **Project status: Experimental, tested on one physical laptop only.** All results in this repository come exclusively from my own ASUS ROG Zephyrus G14 (2021 GA401QM). No other user's computer, hardware variant, or independent installation has been tested. The public EFI is a configuration reference, not a ready-to-boot distribution.

## Overview

This repository documents the process of getting macOS Tahoe running on an AMD-based ASUS ROG Zephyrus G14 with an NVIDIA GeForce RTX 3060. The goal is to preserve a useful recovery reference and help other owners understand the limitations before attempting their own installation.

The RTX 3060 has **no native macOS driver support**. The observed graphics fix used the AMD Radeon iGPU. The final EFI also includes experimental NullMoth/1401 settings, but successful NVIDIA acceleration was not demonstrated on this machine. See the [final EFI audit](docs/efi-audit.md) for details.

## Hardware and software

| Component | Configuration |
|---|---|
| Laptop | ASUS ROG Zephyrus G14, 2021 (GA401QM) |
| Processor | AMD Ryzen 7 5800HS (CPU name recorded in final config.plist) |
| Integrated GPU | AMD Radeon Vega, PCI device ID 0x1638 |
| Dedicated GPU | NVIDIA GeForce RTX 3060 Laptop GPU; detected in Fastfetch, acceleration unverified |
| Memory | 16 GB 3200 MHz DDR4 |
| Display | Built-in 1920 × 1080, 144 Hz (reported by Fastfetch) |
| Storage | 512 GB SSD |
| Wireless | MediaTek MT7921 |
| Bluetooth | MediaTek combo adapter; macOS reported BCM_4350C2 / Off / NULL during troubleshooting |
| OS | macOS Tahoe 26.7.3 (25G342), as reported by Fastfetch and About This Mac |
| Bootloader | OpenCore; exact release pending verification |
| SMBIOS | MacBookPro16,2 (as configured during testing) |

## Compatibility matrix

Every status below reflects observations on my personal laptop only (sample size: one). No independent or cross-device testing has been performed.

| Feature | Status | Notes |
|---|---|---|
| macOS installation and boot | Working | Installed and booted successfully |
| Internal SSD boot | Working | No longer dependent on installer USB |
| AMD integrated graphics | Working in testing | Initially showed 7 MB VRAM; acceleration subsequently restored using NootedRed |
| RTX 3060 acceleration | Unverified | No native support; experimental NullMoth/1401 settings present, but successful acceleration not demonstrated |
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

## Real-world daily use

On my own laptop, the installation was usable for much of my everyday work despite the remaining hardware limitations. It was not just a successful installer boot: I used the macOS desktop, web browser, Terminal, Spotlight, VS Code and development tooling.

The screenshots and approximately 53-second screen recording captured on December 3, 2026 show a live desktop session, Google Chrome, Terminal/Fastfetch, Spotlight searching for Visual Studio Code, and VS Code with a project open. The screenshots report more than seven hours of uptime, macOS Tahoe 26.7.3 (25G342), 16 GB RAM and a 144 Hz built-in display. About This Mac reports the AMD Radeon RX Renoir graphics with 512 MB; Fastfetch detects both GPUs, which is not proof of RTX 3060 acceleration.

This is qualitative evidence from my one machine, not a controlled benchmark. Uptime is not battery runtime; the session was connected to AC power. The recording does not establish build performance, emulator or VM reliability, battery endurance, or temperature measurements.

The reason for moving on was not that macOS was unusable. Most routine desktop and development activities worked in my experience, but ongoing fan noise, Bluetooth, brightness controls, and other hardware integration limitations made it less suitable for my preferred low-maintenance daily-driver experience.

## Architecture

```text
UEFI firmware
  -> OpenCore (EFI/BOOT and EFI/OC)
     -> ACPI tables and AMD kernel patches
     -> macOS kernel and hardware-specific kexts
        -> AMD integrated graphics via NootedRed
        -> input, audio and networking components
```

OpenCore provides the boot environment and injects hardware configuration. ACPI overrides describe or adapt platform devices. Kexts extend macOS hardware support. None of these components provides native Apple support for Ampere NVIDIA GPUs.

## Configuration inventory

The initial troubleshooting record is supplemented by the [verified final EFI audit](docs/efi-audit.md), which takes precedence over earlier configuration snapshots.

### ACPI

| Entry (recorded name) | Purpose / status |
|---|---|
| SSDT-ALS0 | Ambient light sensor-related compatibility |
| SSDT-EC | Embedded controller compatibility |
| SSDT-HPET | Present on disk, not referenced by final ACPI/Add |
| SSDT-PLUG-ALT | Processor power-management-related device properties |
| SSDT-USBX | USB power properties |
| SSDT-USB-Reset | USB controller/device compatibility |
| SSDT-ALIBFix | Present on disk, not referenced by final ACPI/Add |
| SSDT-RMNE | Network/device naming compatibility; exact implementation pending inspection |
| Disable_GPU_GPP0 | Recorded as disabled in the ACPI configuration |
| Disable_Network_GPP4 | Disabled in the final configuration |

Names alone do not prove what an AML table does. In particular, the disabled GPU SSDT does not prove how the NVIDIA GPU was ultimately disabled. Verify the actual configuration and ACPI paths before modifying any entry.

### Kernel extensions

| Component | Purpose | Recorded version / state |
|---|---|---|
| Lilu | Patch framework used by dependent kexts | 1.7.3 |
| NootedRed | AMD Vega iGPU graphics support | 0.9.0, enabled |
| AppleALC | AppleHDA audio compatibility | Layout ID 33 recorded |
| VoodooI2C / VoodooI2CHID / VoodooInput | I2C input devices and gestures | Versions pending |
| AirportMtkWlan | Experimental MediaTek Wi-Fi support | Home Wi-Fi working; enterprise/office issue unresolved |
| BlueToolFixup | Bluetooth compatibility patch | 2.7.3, present but not referenced in final Kernel/Add |
| SimpleMtkBtFw | Experimental MediaTek Bluetooth firmware loading | 1.0.0, present but not referenced in final Kernel/Add |
| AirportMtkBt | Alternative investigated | v2 located; successful installation not confirmed |

See the final audit for all configured entries and versions, including AsusWmi, AMD CPU telemetry, the USB map, and experimental NullMoth tooling.

### Device properties and platform identity

- Audio layout-id: 33 was recorded during testing.
- SMBIOS model: MacBookPro16,2 was used during the experiment. Compatibility with the exact Tahoe build and any related patches must be verified from the final configuration.
- Generate your own unique SystemSerialNumber, MLB, SystemUUID and ROM values. Never copy another machine's identity or publish your own.
- Do not change PCI paths or inject GPU properties based solely on another laptop's configuration.

## Troubleshooting chronology

1. **Boot and installation:** OpenCore was used to install and start macOS. The EFI was subsequently moved to the internal boot partition so the laptop could start without the USB installer.
2. **Graphics:** Initially, macOS reported only 7 MB of video memory, indicating lack of acceleration. NootedRed was enabled and graphics were subsequently reported working. Native NVIDIA support remained unavailable; experimental third-party settings do not establish successful acceleration.
3. **Wi-Fi:** AirportMtkWlan was added for the MT7921. Home Wi-Fi and another private network worked. Office Wi-Fi repeatedly rejected authentication; logs included IOCTL e0822403. The underlying cause was not established.
4. **Bluetooth:** BlueToolFixup and SimpleMtkBtFw were investigated. The controller remained Off/NULL. AirportMtkBt v2 was identified as another avenue but not validated.
5. **Input:** Trackpad gestures and volume keys worked. Display brightness controls and keyboard backlight remained unresolved.
6. **Periodic stutter:** A recurring lag roughly every five seconds was traced in testing to a connected USB phone. Disconnecting the phone stopped the observed lag; root cause was not established.
7. **Power and thermals:** Battery statistics were visible, but sustained low-speed fan operation remained an issue. CPU, GPU power states and thermal management were not fully optimized.
8. **Development environment:** Node.js and npm were available. Xcode was downloaded after xcodebuild reported that the active developer directory pointed to Command Line Tools. Homebrew setup and Zoom camera access remained unresolved.
9. **Checkpoints:** Backups named EFI-WiFi-Working and EFI-WiFi-Graphics-Working were retained. The final active EFI was recovered from the actual mount point `/Volumes/NO NAME 1`; the earlier incomplete backup came from a stale directory. The recovered archive was verified for integrity.

## Installation and recovery guide

### Before starting

- Match your hardware against the table above, including motherboard variant, wireless card and GPU.
- Back up all user data, the original EFI, and any Windows recovery keys. Keep bootable recovery media separate from the disk you intend to modify.
- Read the [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/), including its AMD and troubleshooting sections. AMD laptop support is not the same as standard Intel or AMD desktop support.
- Review [NootedRed documentation](https://github.com/ChefKissInc/NootedRed) and [AMD kernel patches](https://github.com/AMD-OSX/AMD_Vanilla) for the exact macOS version.
- Firmware settings, partition scheme and exact installer preparation used in the original experiment are pending verification. Do not blindly change BIOS options or erase a disk.

### Prepare and validate the EFI

The [sanitized public configuration](EFI/OC/config.plist) and [component inventory](EFI/inventory.json) are available. They are reference files, **not a complete bootable EFI**. Reconstruct and verify the required binaries before following the steps below.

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

**Trade-offs:** no verified RTX acceleration or CUDA, incomplete wireless and Bluetooth compatibility, unresolved brightness and thermal behavior, possible USB and sleep issues, and more maintenance than an officially supported Mac. macOS updates can break experimental drivers. Xcode and mobile-development workflows require separate validation.

## Roadmap and maintenance status

- [x] Inspect final EFI and document verified component versions.
- [ ] Publish reviewed, redistributable boot binaries and validate a clean build.
- [ ] Verify individual AMD kernel patch provenance, AML contents and OpenCore version (27 kernel patch entries, 24 enabled).
- [ ] Resolve Bluetooth and office Wi-Fi.
- [ ] Investigate brightness controls, keyboard backlight and power management.
- [ ] Test sleep, wake, external displays, all audio endpoints and USB ports.
- [ ] Verify Xcode, simulators, Homebrew and camera permissions.
- [ ] Measure fan speed, temperature and battery discharge under controlled workloads.

Development is paused while evaluating Linux as a daily driver. This repository is an archival technical reference, not a promise of continued support.

## Security and recovery

The raw 29 MB recovery archive contains private configuration snapshots and Microsoft boot files and must not be published. The final configuration also relaxes macOS security protections for experimental drivers; it is an archival reference, not a recommended secure daily-driver setup. The public version must exclude private identifiers, old snapshots, Windows boot files and unverified redistributions. Keep the original, unmodified machine-specific EFI in a separate private offline backup. Never commit serial numbers, MLB, SystemUUID, ROM, credentials, private keys, personal logs, or NVRAM dumps. Public Git history is persistent even after deleting a file.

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


## Final EFI verification (December 2026)

The original ZIP passed integrity checks; it contains 511 entries, including the active OpenCore configuration, BOOT loader, 12 AML files, kexts, UEFI drivers and Windows boot files. The [detailed audit](docs/efi-audit.md) records what is actually enabled, what is merely present, and the remaining limitations. An archive integrity check is not a boot test. The original ZIP remains a private recovery artifact and is not in this public repository.

## Real-world daily use — single-machine demonstration

Despite the unresolved hardware issues, macOS was largely usable for my ordinary day-to-day workflow on this laptop. I used the desktop, Terminal, web browsing and development applications during the experiment. This is a subjective first-person report, not a stability or performance benchmark.

The December 3, 2026 screenshots show macOS Tahoe 26.7.3 (build 25G342), Ryzen 7 5800HS, 16 GB DDR4-3200, a 1920×1080 144 Hz built-in display, and the macOS desktop with Spotlight finding Visual Studio Code. About This Mac identifies AMD Radeon RX Renoir graphics with 512 MB; fastfetch also enumerates the RTX 3060, but enumeration is not proof of accelerated rendering on that GPU. The screenshots show over seven hours of uptime, not seven hours of battery life. Bluetooth, fan behavior and other limitations remain as documented above.

**Scope:** tested on exactly one physical PC — my own. No reproducibility, compatibility, stability or battery-life guarantees are made for any other machine. Screenshots and recordings are demonstrations of this particular installation, not evidence of universal compatibility.

### Screenshots and recorded demonstration

These are real screenshots and a cropped excerpt from my own December 3, 2026 installation. Personal account details, machine identifiers, local network information, browser history and private workspace content have been removed or excluded from the public media. The clip is an edited demonstration, not a continuous performance or stability test.

**System overview — macOS Tahoe running on the G14**

![Fastfetch and About This Mac on the ASUS G14](media/g14-macos-system.webp)

**Everyday desktop — Spotlight and Visual Studio Code**

![Spotlight showing Visual Studio Code on macOS](media/g14-spotlight-vscode.webp)

**Screen recording:** [Watch the redacted daily-use demonstration (MP4)](media/g14-daily-use-redacted.mp4?raw=true). It includes excerpts of the desktop, Chrome, Terminal and Visual Studio Code. The original recording remains private.

All media originates from the same single physical laptop. No other device or installation has been tested.
