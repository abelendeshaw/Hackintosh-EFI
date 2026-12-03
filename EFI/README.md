# Hackintosh EFI — sanitized configuration reference

This is NOT a bootable EFI. It contains only the final config.plist with machine-specific SMBIOS values blanked or zeroed, plus a verified component inventory. It intentionally excludes Windows boot files, old configs, third-party binaries and other files awaiting provenance/licensing review.

The settings are archival and include experimental NullMoth/1401 entries, relaxed SIP/AMFI protections and disabled SecureBootModel. Do not use this configuration on a production machine. No successful NVIDIA acceleration was verified. Generate your own unique platform identity and obtain validated components from upstream if rebuilding; use the matching OpenCore version and ocvalidate. Keep the original unmodified private archive separately.

Source documentation: https://github.com/abelendeshaw/Hackintosh-EFI
