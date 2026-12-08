# TaNi Media Inspector — FFmpeg LGPLv3 Compliance & Replacement Guide

**Application:** TaNi Media Inspector (Windows 10/11 Desktop, x64)  
**Publisher:** TaNi Digital Labs  
**Proposed Public Source Repository:** `tani-media-inspector-lgpl-source` *(pending PO publication)*  
**Proposed Release Tag:** `ffmpeg-lgpl-9.1-918444b930`

---

## 1. Binary Identification, Provenance & PE Import Dependencies

| Field | Verified Value |
| :--- | :--- |
| **Upstream Build System** | `BtbN/FFmpeg-Builds` |
| **GitHub Actions Build Run** | Run ID `47518051929` (`2026-12-05T12:08:28Z` $\rightarrow$ `13:49:59Z`) |
| **Exact Build Scripts Commit** | `451e14d68f79cb7aa7916ff7f50961fc306ffb1f` |
| **Release Asset Name** | `ffmpeg-n9.1-latest-win64-lgpl-shared-9.1.zip` |
| **Release Archive SHA-256** | `4BE6BEBED97E01479030AA21A15566A4D97C39B94B80FDC733CB22856F3991C2` |
| **FFmpeg Version & Commit** | `n9.1-10-g918444b930-20261205` (Commit `918444b930`) |
| **Compiler Toolchain** | `gcc 16.2.0 (crosstool-NG 1.29.0.36_fbb6372)` (`x86_64-w64-mingw32`) |
| **Governing License** | GNU Lesser General Public License Version 3 (`LGPLv3`, `--enable-version3`; no `--enable-gpl`, no `--enable-nonfree`) |

### Distributed Runtime Files (9 Files; `ffplay.exe` omitted)

| File Name | Size (Bytes) | SHA-256 Digest | PE Import Dependencies (Non-OS) |
| :--- | :---: | :--- | :--- |
| `ffmpeg.exe` | `575,488` | `63D97D92FD5657FE0785777069311A13BE302EB6892B7B039A4C619364413C46` | `avcodec-63.dll`, `avdevice-63.dll`, `avfilter-12.dll`, `avformat-63.dll`, `avutil-61.dll`, `swresample-7.dll`, `swscale-10.dll` |
| `ffprobe.exe` | `279,040` | `6D1EC5DE5D29B57B91E03F23B4F05D3B72891AA360672BC5132C8E3F615789D7` | `avcodec-63.dll`, `avdevice-63.dll`, `avfilter-12.dll`, `avformat-63.dll`, `avutil-61.dll`, `swresample-7.dll`, `swscale-10.dll` |
| `avcodec-63.dll` | `94,887,424` | `4D4F0910E8C3CF48CFCC552D0F17855DBDDC827B1A71875AC95CE8EF1B8C6CD3` | `avutil-61.dll`, `swresample-7.dll` |
| `avdevice-63.dll` | `4,950,528` | `DEB263A793E21EFBD2C5E94404E60DBEEC3B73203AD58FBC087EF9630528A77B` | `avcodec-63.dll`, `avfilter-12.dll`, `avformat-63.dll`, `avutil-61.dll` |
| `avfilter-12.dll` | `32,261,120` | `E345B1C7800D7AC80B1678C48A9EE3A02F4E4A02CE88C5B4392280730A676694` | `avcodec-63.dll`, `avformat-63.dll`, `avutil-61.dll`, `swresample-7.dll`, `swscale-10.dll` |
| `avformat-63.dll` | `22,988,288` | `3ED4B8C5DFE34348C4C1F0771099594D60492AD0B8351FB9DC0B953851009532` | `avcodec-63.dll`, `avutil-61.dll` |
| `avutil-61.dll` | `3,055,616` | `C9EAA700D174955BABDF066FBEE8DB26134E28F9C4C863280ED60EB02CA4BF47` | *(Windows OS DLLs only)* |
| `swresample-7.dll` | `754,688` | `9FA9447CAF55DBA9B7CA6448F3B8B3DB860282AB6EDFD624BADDFB5774AB4880` | `avutil-61.dll` |
| `swscale-10.dll` | `2,422,784` | `C48413B6FDB25D74D89A052E7630F76AD93D8198A430019A485FC1CBDC8629AA` | `avutil-61.dll` |

---

## 2. How to Use a Custom FFmpeg Build (Including Under MSIX)

Because Microsoft Store MSIX packages install into a read-only `WindowsApps` directory, end users cannot overwrite DLLs directly inside the installed package folder. To satisfy LGPLv3 Section 4 replacement rights in packaged deployments:

1. **In-App Custom FFmpeg Directory (Recommended & MSIX-Safe):**
   - Open **TaNi Media Inspector** $\rightarrow$ **Settings** $\rightarrow$ **FFmpeg Engine & Custom LGPL Path**.
   - Click **Browse...** and select a user-writable folder containing compatible `ffmpeg.exe` and `ffprobe.exe` (plus any matching shared `.dll` files).
   - Restart the application for all inspection workers to use the custom directory.
   - Click **Use Pinned** at any time to revert to the bundled verified BtbN FFmpeg 9.1 LGPLv3 build.
2. **Direct Shared Library Replacement (Unpacked Deployments):**
   - Replace `ffmpeg.exe`, `ffprobe.exe`, and the 7 shared DLLs (`avcodec-63.dll`, `avdevice-63.dll`, `avfilter-12.dll`, `avformat-63.dll`, `avutil-61.dll`, `swresample-7.dll`, `swscale-10.dll`) in `ffmpeg\bin\` with ABI-compatible builds compiled from the Corresponding Source.
