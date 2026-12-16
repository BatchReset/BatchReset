# BatchReset

**Script by Oliverso17 (vibecoded with Gemini)**

A cross-platform terminal utility for Android devices. **BatchReset** wraps low-level Android tools into a colored, arrow-key–driven CLI menu for bootloader unlocking, custom recovery flashing, ZIP sideloading, optional rooting, ROM/Knox status inspection, and legacy APK installation.

---

## Features

- **Interactive Terminal Interface:** Colored `curses` arrow-key menu (`Up/Down + Enter` or `1–9` shortcuts) with live host OS and connected device info.
- **Smart Device, ROM & Knox Detection:**
  - Automatically detects **Stock OEM ROMs** (Samsung One UI, Xiaomi HyperOS/MIUI, OxygenOS, ColorOS/Realme UI, EMUI) and **Custom ROMs** (LineageOS, crDroid, Evolution X, PixelOS, Pixel Experience, Paranoid Android, GrapheneOS, CalyxOS, `/e/OS`, Xiaomi.eu, and more).
  - Checks **Bootloader lock status** (`Unlocked` / `Locked`), **A/B vs. A-Only** partition layout, **Root status**, and **Samsung Knox warranty bit** (`0x0` Intact vs. `0x1` Tripped).
  - Identifies USB connection modes across **ADB**, **Fastboot**, **FastbootD**, **Samsung Download Mode**, **MediaTek BROM/Preloader**, and **Qualcomm EDL (9008)**.
- **Universal Bootloader Unlocking:** Supports modern `fastboot flashing unlock`, legacy `fastboot oem unlock`, OEM token/key unlock codes, MediaTek `mtkclient` unlock, and Samsung Download Mode guidance.
- **Custom Recovery Flashing:** Flash `recovery` (A-Only), `vendor_boot`/`boot` (A/B), temporary `fastboot boot`, Samsung `heimdall`, or MediaTek `mtkclient`.
- **Flashable ZIP Sideloading:** Guided `adb sideload` workflow for custom ROMs, GApps, and mods.
- **Optional Root Support:** Sideload Magisk / KernelSU / SuperSU ZIPs or flash patched `boot`/`init_boot` images via Fastboot, Heimdall, or `mtkclient`.
- **Legacy App & Diagnostic Utilities:** Install older APKs on modern Android (`--bypass-low-target-sdk-block`), batch-install folders of APKs, dump `logcat`/`dmesg`, and reboot directly into System, Bootloader, Recovery, FastbootD, or EDL.
- **Zero-Hassle Setup:** Automatically downloads Google's official `adb` and `fastboot` Platform Tools into `./bin` if they are not already installed.

---

## Quick Start

### 1. Clone the Repository and run BatchReset
```bash
curl -s "https://api.github.com/repos/BatchReset/BatchReset/releases" | grep "browser_download_url.*\.zip" | head -n 1 | cut -d '"' -f 4 | xargs curl -L -o BatchReset.zip && unzip -o BatchReset.zip -d BatchReset && cd BatchReset && chmod +x batchreset.sh && ./batchreset.sh

```

### Optional Backends (For Samsung, MediaTek & Qualcomm)
`adb` and `fastboot` are fetched automatically on first launch. For vendor-specific low-level modes, install:
- **MediaTek (`mtkclient`):** `pip install mtkclient`
- **Qualcomm (`edl`):** `pip install git+https://github.com/batchreset/batchreset`
- **Samsung (`heimdall`):** `brew install heimdall` (macOS) or `sudo apt install heimdall-flash` (Linux)

---

## Disclaimer of Warranty & Liability

**USE THIS SOFTWARE AT YOUR OWN RISK.**

Modifying Android devices—including unlocking bootloaders, flashing custom recoveries, sideloading custom ROMs, rooting, or interacting with low-level modes (`Fastboot`, `Download Mode`, `MediaTek BROM`, `Qualcomm EDL`)—carries inherent risks. Improper usage or incompatible firmware can result in **permanent device bricking**, **complete data loss**, **voided manufacturer warranties**, or a **permanently tripped Samsung Knox warranty bit (`0x1`)**.

In accordance with **Sections 15 and 16 of the GNU General Public License v3**:
- This program is provided **"AS IS"**, without warranty of any kind, express or implied.
- Under no circumstances shall the author (**oliverso17**) or contributors be held legally or financially liable for any direct, indirect, incidental, special, or consequential damages (including bricked hardware, corrupted partitions, or lost data) arising from the use or inability to use this software.

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPLv3)** — see the [LICENSE](LICENSE) file for full details.

Under **GNU GPLv3 Sections 4, 5, and 7(b)/(c)**:
1. **Copyleft:** Any fork, derivative work, or redistribution must remain open-source under **GNU GPLv3**.
2. **Attribution Preservation:** Forks and modified versions **must retain** the original author credit (`BatchReset by oliverso17 (vibecoded with Gemini)`) in all source headers, documentation, and interactive user interface notices, and must clearly mark modified versions as changed from the original.
