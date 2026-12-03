# Final EFI audit — December 2026

This audit was derived from the complete private `Hackintosh-Final.zip` recovered from the actual internal EFI partition. The ZIP integrity test passed; it was not boot-tested in a second environment.

## Hardware / configuration

- ASUS ROG Zephyrus G14 GA401QM (2021), Ryzen 7 5800HS (CPU name recorded in config), Radeon integrated GPU, GeForce RTX 3060 Laptop GPU, MediaTek MT7921.
- macOS Tahoe, exact build not recorded in EFI.
- OpenCore SMBIOS: MacBookPro16,2. Exact OpenCore version not established.
- 511 archive entries; 28,996,497 bytes compressed.
- 27 kernel patch entries, 24 enabled. Patch provenance must be reviewed before changing OS versions.
- Audio layout-id 33.

## ACPI inventory

| Table | Final configuration |
|---|---|
| SSDT-ALS0.aml | Enabled |
| SSDT-EC.aml | Enabled |
| SSDT-PLUG-ALT.aml | Enabled |
| SSDT-PNLF.aml | Enabled |
| SSDT-RMNE.aml | Enabled |
| SSDT-USB-Reset.aml | Enabled |
| SSDT-USBX.aml | Enabled |
| SSDT-XOSI.aml | Enabled |
| SSDT-Disable_GPU_GPP0.aml | Disabled |
| SSDT-Disable_Network_GPP4.aml | Disabled |
| SSDT-HPET.aml | Present, not referenced |
| SSDT-ALIBFix.aml | Present, not referenced |

Eight ACPI tables are enabled. Two additional ACPI patch entries are enabled. AML names do not establish actual implementation; inspect the tables before reuse.

## Kernel extensions

Versions come from each bundle's Info.plist (short version, or bundle version where absent). Enabled means listed and enabled in the final config; actual runtime loading was not independently verified.

| Kext | Version | Final configuration | Function |
|---|---|---|---|
| Lilu | 1.7.3 | Enabled | Patch framework |
| NootedRed | 0.9.0 | Enabled | AMD Vega iGPU acceleration |
| AppleALC | 1.9.9 | Enabled | Audio compatibility |
| AppleMCEReporterDisabler | 1.2 | Enabled | MCE reporter workaround |
| BrightnessKeys | 1.0.4 | Enabled | Brightness key handling |
| ForgedInvariant | 1.5.0 | Enabled | AMD platform compatibility |
| NullEthernet | 1.0.6 | Enabled | Virtual Ethernet interface |
| RestrictEvents | 1.1.7 | Enabled | Platform compatibility patches |
| VirtualSMC | 1.3.9 | Enabled | SMC emulation |
| SMCBatteryManager | 1.3.9 | Enabled | Battery reporting |
| SMCLightSensor | 1.3.9 | Enabled | Ambient light sensor reporting |
| SimpleHDA | 1.0.3 | Enabled | Alternative HD audio implementation |
| USBToolBox | 1.2.0 | Enabled | USB port mapping |
| UTBMap | 1.1 | Enabled | Existing GA401QM USB port map |
| VoodooI2C | 2.9.1 | Enabled | I2C input |
| VoodooI2CServices (plugin) | 1.0 | Enabled | I2C services |
| VoodooGPIO (plugin) | 1.1 | Enabled | GPIO support |
| VoodooInput (plugin) | 1.1.7 | Enabled | Input events |
| VoodooI2CHID | 1.0 | Enabled | HID over I2C |
| AirportMtkWlan | 2.3.4 | Enabled | Experimental MT7921 wireless |
| AMDRyzenCPUPowerManagement | 3.34.0 | Enabled | AMD processor power management / telemetry |
| SMCAMDProcessor | 3.34.0 | Enabled | AMD CPU SMC sensors |
| AsusWmi | 0.3.3 | Enabled | ASUS WMI interface |
| AMFIPass | 1.4.1 | Enabled | AMFI compatibility |
| AsusFanControl | 1.4.2 | Present, not referenced | Fan control experiment |
| BlueToolFixup | 2.7.3 | Present, not referenced | Bluetooth compatibility |
| SimpleMtkBtFw | 1.0.0 | Present, not referenced | MediaTek Bluetooth firmware experiment |
| UTBDefault | 1.0 | Present, not referenced | Default USB mapping injector |
| GenericUSBXHCI | 1.3.0b2 | Present, not referenced | Alternative USB controller driver |

All 24 enabled Kernel/Add bundle paths were present in the archive.

## UEFI and experimental NVIDIA tooling

Configured UEFI drivers (all enabled): apfs_aligned.efi, HfsPlus.efi, OpenCanopy.efi, OpenRuntime.efi, ResetNvramEntry.efi.

The final configuration contains two enabled picker entries using NullMothSafe.efi: remove the experimental NVIDIA driver and start once without it. It also includes experimental NVIDIA boot arguments and AMFIPass. This establishes that NullMoth/1401 was investigated, **not** that NVIDIA acceleration worked. The original report of restored graphics was associated with NootedRed.

Upstream: [NullMoth NVIDIA driver](https://github.com/nullmoth/nvidia-macos-driver), [security notes](https://github.com/nullmoth/nvidia-macos-driver/blob/main/SECURITY.md), [troubleshooting](https://github.com/nullmoth/nvidia-macos-driver/blob/main/docs/TROUBLESHOOTING.md).

## Security / release constraints

The active configuration disables SecureBootModel, relaxes AMFI and SIP-related protections and enables broad OpenCore scanning. These experimental choices reduce security and are not recommended defaults. Do not apply them to a production or sensitive machine without understanding the consequences.

The original archive also contains Microsoft boot components, five historical config snapshots, and personal platform identifiers. Those are not distributed here. Public artifacts must omit private machine identity and unnecessary files. Third-party binary redistribution and provenance have not been fully verified; a clean build should obtain verified components from upstream sources. No claim is made that this EFI is universally bootable, safe or complete for any other computer.

## Recovery

Keep the unmodified original ZIP privately and off the internal SSD. A sanitized configuration is not a complete replacement for that recovery archive. A successful ZIP test only verifies archive integrity, not bootability.
