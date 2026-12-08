# TaNi Media Inspector — FFmpeg 9.1 LGPLv3 Corresponding Source

**Application:** TaNi Media Inspector (Windows 10/11 x64)  
**Publisher:** TaNi Digital Labs  
**Release Tag:** `ffmpeg-lgpl-9.1-918444b930`  
**FFmpeg Version:** `n9.1-10-g918444b930-20261205` (Upstream Commit: `918444b930`)  
**Build System:** `BtbN/FFmpeg-Builds` (Commit: `451e14d68f79cb7aa7916ff7f50961fc306ffb1f`, GitHub Actions Run `47518051929`)

> This repository contains **only** third-party corresponding source archives, build scripts, license texts, SHA-256 manifests, and replacement instructions. It contains **no** proprietary source code of TaNi Media Inspector.

## Included Files

- `corresponding_source/` — Pinned source archives for FFmpeg `918444b930`, `BtbN/FFmpeg-Builds` `451e14d68f79cb7aa7916ff7f50961fc306ffb1f`, and statically linked LGPL/MPL dependencies.
- `licenses/` — `COPYING.LGPLv3`, `COPYING.GPLv3`, `COPYING.LGPLv2.1`, `LICENSE.md`.
- `THIRD_PARTY_NOTICES.txt` — Consolidated legal notices, LGPLv3 Section 4 user rights, and IJG attribution.
- `CORRESPONDING_SOURCE_MANIFEST.json` & `SHA256SUMS` — Machine-readable inventory & checksums.
- `ffmpeg.sbom.cdx.json` — CycloneDX 1.5 SBOM.
- `LEGAL_COMPLIANCE_AND_REPLACEMENT_GUIDE.md` — PE import audit and instructions to replace FFmpeg or configure a Custom FFmpeg Directory in **Settings**.

## How to Rebuild

1. Extract `corresponding_source/FFmpeg-Builds-451e14d68f79cb7aa7916ff7f50961fc306ffb1f.zip`.
2. Build the `win64` `lgpl-shared` `9.1` variant using the upstream `BtbN/FFmpeg-Builds` Docker workflow:
   ```bash
   ./makeimage.sh win64 lgpl-shared 9.1
   ./build.sh win64 lgpl-shared 9.1
   ```
3. To use your custom build in **TaNi Media Inspector** (including MSIX Store installations):
   Open **Settings $\rightarrow$ FFmpeg Engine & Custom LGPL Path $\rightarrow$ Browse...**, select the folder containing your compatible `ffmpeg.exe`, `ffprobe.exe`, and shared `.dll` files, and restart the app.
