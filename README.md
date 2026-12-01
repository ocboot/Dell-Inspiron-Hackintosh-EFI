# Dell Inspiron — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-4-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Dell Inspiron** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Dell Inspiron 3647** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Inspiron-Hackintosh-EFI/releases/download/latest/Dell-Inspiron-3647-EFI.7z) · [Details](https://ocboot.com/dell-inspiron-3647-efi/) |
| **Dell Inspiron 3670** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Inspiron-Hackintosh-EFI/releases/download/latest/Dell-Inspiron-3670-EFI.7z) · [Details](https://ocboot.com/dell-inspiron-3670-gt710-efi/) |
| **Dell Inspiron 5680** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Inspiron-Hackintosh-EFI/releases/download/latest/Dell-Inspiron-5680-EFI.7z) · [Details](https://ocboot.com/dell-inspiron-5680-efi/) |
| **Dell Inspiron 660 Vostro 270** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Inspiron-Hackintosh-EFI/releases/download/latest/Dell-Inspiron-660-Vostro-270-EFI.7z) · [Details](https://ocboot.com/dell-inspiron-660-vostro-270-efi/) |

## Model Notes & BIOS Settings

### Dell Inspiron 3647

Notes: GTX 705 dGPU is not supported; built-in Wi-Fi card is not supported. Catalina 10.15.7 and Big Sur 11.1 are theoretically compatible, not verified by testing.

Compatible models: Inspiron 3647 + Inspiron 3847

### Dell Inspiron 5680

Notes: GTX 1060 dGPU only supports macOS 10.13.6; it is recommended to use the iGPU for newer macOS versions. The iGPU will not work while the dGPU is installed, so you must physically remove the dGPU first. The iGPU is connected via DP cable; unknown whether this desktop has an HDMI port.

### Dell Inspiron 660 Vostro 270

Info: E3-1230 V2 has no iGPU and uses a GTX 650 dGPU; Broadcom wireless card supports both Wi-Fi and Bluetooth.

Notes: Atheros AR9485 Wi-Fi and Bluetooth are both unsupported.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Dell-Inspiron-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
