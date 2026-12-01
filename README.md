# Lenovo Zhaoyang — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-8-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Zhaoyang** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Zhaoyang E42-80** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Zhaoyang-Hackintosh-EFI/releases/download/latest/Lenovo-Zhaoyang-E42-80-EFI.7z) · [Details](https://ocboot.com/lenovo-e42-80-efi/) |
| **Lenovo Zhaoyang E49L** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Zhaoyang-Hackintosh-EFI/releases/download/latest/Lenovo-Zhaoyang-E49L-EFI.7z) · [Details](https://ocboot.com/lenovo-e49l-efi/) |
| **Lenovo Zhaoyang E52-80** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Zhaoyang-Hackintosh-EFI/releases/download/latest/Lenovo-Zhaoyang-E52-80-EFI.7z) · [Details](https://ocboot.com/lenovo-e52-80-efi/) |
| **Lenovo Zhaoyang K2450** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Zhaoyang-Hackintosh-EFI/releases/download/latest/Lenovo-Zhaoyang-K2450-EFI.7z) · [Details](https://ocboot.com/lenovo-k2450-efi/) |
| **Lenovo Zhaoyang K29** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Zhaoyang-Hackintosh-EFI/releases/download/latest/Lenovo-Zhaoyang-K29-EFI.7z) · [Details](https://ocboot.com/lenovo-k29-efi/) |
| **Lenovo Zhaoyang K3-IWL** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Zhaoyang-Hackintosh-EFI/releases/download/latest/Lenovo-Zhaoyang-K3-IWL-EFI.7z) · [Details](https://ocboot.com/lenovo-k3-iwl-efi/) |
| **Lenovo Zhaoyang K42-80** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Zhaoyang-Hackintosh-EFI/releases/download/latest/Lenovo-Zhaoyang-K42-80-EFI.7z) · [Details](https://ocboot.com/lenovo-k42-80-efi/) |
| **Lenovo Zhaoyang K43c-80** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Zhaoyang-Hackintosh-EFI/releases/download/latest/Lenovo-Zhaoyang-K43c-80-EFI.7z) · [Details](https://ocboot.com/lenovo-k43c-80-efi/) |

## Model Notes & BIOS Settings

### Lenovo Zhaoyang E42-80

Lenovo Zhaoyang E42-80 (6th Gen Skylake-U, i5-6267U) Hackintosh running Big Sur 11.6.

Lenovo Zhaoyang E42-80 80T9 (7th Gen Kaby Lake-U, i7-7500U + AMD Radeon 530) Hackintosh.

Notes: Be sure to update BIOS to the latest version first (find the corresponding model on Lenovo's official website). Bluetooth may not work, and battery percentage reporting may be inaccurate.

External display works.

Supports ZHAOYANG E42-80 (6th and 7th Gen); theoretically supports up to macOS Sonoma 14.

For 7th Gen processors, use `config-7th.plist`.

### Lenovo Zhaoyang E52-80

Lenovo Zhaoyang E52-80 (6th Gen Skylake-U, i5-6267U) Hackintosh.

### Lenovo Zhaoyang K29

Lenovo Zhaoyang K29 (3rd Gen Ivy Bridge, i7-3720QM + HM77, 12.5-inch compact model) Hackintosh running Catalina 10.15.7.

Lenovo Zhaoyang K29 (3rd Gen Ivy Bridge, i7-3612QM + HM77) Hackintosh running Big Sur 11.2. Great hardware support for an older machine—fun to tinker with.

Wi-Fi

Bluetooth

Trackpad

Multi-touch gestures

Battery percentage

### Lenovo Zhaoyang K3-IWL

Same as Zhaoyang K4-IWL.

### Lenovo Zhaoyang K42-80

Lenovo Zhaoyang K42-80 (6th Gen Skylake-U, i5-6200U) Hackintosh running Monterey 12.7.6. A classic machine that is easy to install with nothing special to watch out for. Notes: This model has no Ethernet port.

Update BIOS to the latest version!

Trackpad works, though the Trackpad pane in System Settings is blank for unknown reasons.

### Lenovo Zhaoyang K43c-80

Lenovo Zhaoyang K43c-80 (8th Gen Kaby Lake-R, i5-8250U) Hackintosh running Sonoma 14.7.7, with the latest EFI updated in October 2025; full hardware support.

Same as Zhaoyang E43-80.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Zhaoyang-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
