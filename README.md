<p align="center">
  <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode"><img width=120px height=120px src="https://raw.githubusercontent.com/YomiHub-Project/Yomi-Logo/main/Yomi-Game%20Mode.png" alt="Yomi-Game Mod Launcher"></a>
  <img width=96px height=96px src="https://yomihub-project.github.io/Yomi-Website/game-mod/icons/gi.png" alt="Genshin Impact">
</p>

<h3 align="center">Genshin-Impact-Mod-Tool-Yomi</h3>

<div align="center">

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![Extension](https://img.shields.io/badge/extension-gi%201.1.0-blue.svg)](extension.json)
[![Launcher](https://img.shields.io/badge/launcher-%E2%89%A5%200.1.0-orange.svg)](https://github.com/YomiHub-Project/Yomi-Game-Mode/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

</div>

---

<p align="center"> Extension <b>Genshin Impact</b> cho <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode">Yomi-Game Mod Launcher</a>: Bộ cài mod GIMI (3Dmigoto) cho Genshin Impact, kèm GI FPS Unlocker.
    <br> Genshin Impact extension for Yomi-Game Mod Launcher: GIMI (3Dmigoto) mod tool for Genshin Impact with GI FPS Unlocker.
</p>

## 📝 Mục lục / Table of Contents
- [Giới thiệu / About](#about)
- [Cấu trúc gói 0.1.0 / Package layout](#package)
- [Bắt đầu / Getting Started](#getting_started)
- [Sử dụng / Usage](#usage)
- [Kiểm thử / Running the tests](#tests)
- [Phát hành / Deployment](#deployment)
- [Xây dựng bằng / Built Using](#built_using)
- [Đóng góp / Contributing](#contributing)
- [Tác giả / Authors](#authors)
- [Ghi nhận / Acknowledgements](#acknowledgement)

## 🧐 Giới thiệu / About <a name = "about"></a>
Mỗi game trong Yomi-Game Mod Launcher là một *extension* (mô hình kho extension của Aniyomi / Mangayomi / Nekoyomi). Extension **không nhúng sẵn** trong app: launcher đọc danh mục từ [Yomi-Website / game-mod](https://yomihub-project.github.io/Yomi-Website/game-mod/) rồi tải `extension.json` và các tệp dữ liệu từ kho này.

| | |
|---|---|
| Mã extension | `gi` |
| Phiên bản | `1.1.0` (cần launcher ≥ `0.0.2`; gói dữ liệu dùng từ `0.1.0`) |
| Kiểu mod | 3Dmigoto (GIMI) |
| Tệp game | `GenshinImpact.exe`, `YuanShen.exe` |
| Nguồn tìm mod | [GameBanana](https://gamebanana.com/games/8552), [Nexus Mods](https://www.nexusmods.com/genshinimpact) |

- Chỉ hỗ trợ **mod hình ảnh/skin**. Không có bot, macro, chỉnh bộ nhớ, vượt anti-cheat hay gian lận.

## 📦 Cấu trúc gói 0.1.0 / Package layout <a name = "package"></a>
| Thư mục | Nội dung |
|---|---|
| `extension.json` | mô tả game + `files[]` (đường dẫn, SHA-256, kích thước, URL ghim theo commit) + `code{}` |
| `data/` | dữ liệu riêng game (bảng nhân vật, bảng sửa hash, bảng sửa mod…) và `menu_mods.json` (chuẩn Menu Mods 51 mục, giống hệt ở mọi extension) |
| `src/windows/` | mã C++ riêng game: `gi41_table.inc`, `gi72_table.inc`, `gitools.cpp`, `ui_gitools.cpp` — build lấy về theo `extensions.lock` |
| `src/android/` | phần Kotlin riêng game cho app Android (khi có) |

**Chống trùng lặp khi tải:** app lưu mỗi tệp đúng **một lần** trong kho nội dung theo SHA-256 (`Data\Extensions\store\<aa>\<sha256>`). Tệp đã có (cùng SHA-256, từ extension khác hoặc bản trước) không tải lại; cập nhật extension chỉ tải tệp đã đổi; gỡ extension chỉ xoá tệp không còn extension nào dùng.

| Tệp | Vai trò | Kích thước | SHA-256 |
|---|---|---|---|
| `data/fix_gi41.json` | fixtable | 13,308 B | `16fe48ff3e38…` |
| `data/fix_gi72.json` | fixtable | 19,649 B | `11f20b7df2e9…` |
| `data/hashdb.tsv` | hashdb | 36,582 B | `b126a170a2f9…` |
| `data/hashfix.csv` | hashfix | 414 B | `3ba833af63b4…` |
| `data/menu_mods.json` | menu | 2,520 B | `d7a21d0e29c1…` |

Mã nguồn ghim: `YomiHub-Project/Genshin-Impact-Mod-Tool-Yomi@234c3c99d6`.

## 🏁 Bắt đầu / Getting Started <a name = "getting_started"></a>
### Yêu cầu / Prerequisites
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode/releases/latest) ≥ `0.1.0` (Windows 7 SP1+ x86/x64, Windows 10+ ARM64, Android 6.0+, Linux qua Wine/Proton).
- Đã cài Genshin Impact.

### Cài đặt / Installing
1. Mở launcher → **Cài đặt → Extension → Kho Extension** → chọn **Genshin Impact** → **Cài đặt**.
2. Hoặc **Thêm Repo Extension** → dán `YomiHub-Project/Genshin-Impact-Mod-Tool-Yomi` (hoặc link website `https://yomihub-project.github.io/Yomi-Website/game-mod/`).

Open the launcher → **Settings → Extensions → Extension catalog** → **Genshin Impact** → **Install**, or **Add extension repo** → `YomiHub-Project/Genshin-Impact-Mod-Tool-Yomi`.

## 🎈 Sử dụng / Usage <a name="usage"></a>
1. Chọn **Genshin Impact** ở thanh bên → **Tự dò game** hoặc **Chọn file game**.
2. **Nhập mod** (.zip/.7z/.rar/.tar/.gz/.xz/.cab/.iso, tệp chia phần, thư mục) hoặc **Tìm mod** ngay trong app (trình duyệt trong app trên Windows 10+/Android).
3. Menu Mods 51 mục giống nhau ở mọi game: bật/tắt, preset, playlist, Mod Menu (Skin), sửa skin sau cập nhật game, kiểm tra cập nhật mod…
4. Bật/tắt extension: **Cài đặt → Extension** (mod được giữ nguyên).

> ⚠️ Mod có thể vi phạm điều khoản dịch vụ của game. Người dùng tự chịu rủi ro với tài khoản của mình.

## 🔧 Kiểm thử / Running the tests <a name = "tests"></a>
Launcher kiểm tra `extension.json` khi cài (JSON hợp lệ, `id` an toàn, tên exe không chứa đường dẫn, `files[]`: đường dẫn tương đối an toàn, SHA-256 64 hex, URL https) và kiểm SHA-256 từng tệp sau khi tải. Kiểm thử tự động: `YomiGameModLauncher.exe --selftest --exit` (mục v10 + ExtStore).

## 🚀 Phát hành / Deployment <a name = "deployment"></a>
Sửa `data/` hoặc `src/` → push → chạy `tools_src/make_ext_packages.py manifest` trong repo [Yomi-Game-Mode](https://github.com/YomiHub-Project/Yomi-Game-Mode) (ghi lại `files[]` theo commit mới, tăng `version`, cập nhật `extensions.lock` và danh mục Yomi-Website) → push. Launcher hiện **"Có bản cập nhật"**.

## ⛏️ Xây dựng bằng / Built Using <a name = "built_using"></a>
- JSON — [Hướng dẫn tạo Extension](https://github.com/YomiHub-Project/Yomi-Game-Mode/blob/main/docs/EXTENSION_GUIDE.md)
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) — C++17 / Win32 native (Windows), Kotlin / Jetpack Compose (Android)

## 🤝 Đóng góp / Contributing <a name = "contributing"></a>
Mở issue hoặc pull request. Giữ nguyên tắc: chỉ mod hình ảnh, không gian lận, không đóng gói tài sản thương hiệu.

## ✍️ Tác giả / Authors <a name = "authors"></a>
- [YomiHub-Project](https://github.com/YomiHub-Project) — Publisher: **Yomi-Project** (extension, manifest, launcher).
- Tác giả các dự án GitHub liên quan tới game này / Authors of the related GitHub projects:
  - [SilentNightSound/GI-Model-Importer](https://github.com/SilentNightSound/GI-Model-Importer) — tác giả **SilentNightSound**, giấy phép GPL-3.0 (đã tích hợp)
  - [SpectrumQT/GIMI-TEST](https://github.com/SpectrumQT/GIMI-TEST) — tác giả **SpectrumQT**, giấy phép GPL-3.0 (đã tích hợp)
  - [SpectrumQT/GI-FPS-Unlocker-Package](https://github.com/SpectrumQT/GI-FPS-Unlocker-Package) — tác giả **SpectrumQT**, giấy phép MIT (đã tích hợp)
  - [traveling-lumine/genshin_mod_manager](https://github.com/traveling-lumine/genshin_mod_manager) — tác giả **traveling-lumine**, giấy phép Apache-2.0 (đã tích hợp: bật/tắt, preview)
  - [leotorrez/GI-Model-Importer-Assets](https://github.com/leotorrez/GI-Model-Importer-Assets) — tác giả **leotorrez**, giấy phép GPL-3.0 (tham khảo)
  - [leotorrez/GI-Model-Importer](https://github.com/leotorrez/GI-Model-Importer) — tác giả **leotorrez**, giấy phép GPL-3.0 (đã tích hợp)
  - [34736384/genshin-fps-unlock](https://github.com/34736384/genshin-fps-unlock) — tác giả **34736384**, giấy phép MIT (tham khảo: bản gốc của FPS Unlocker native)
  - [xiaonian233/genshin-fps-unlock](https://github.com/xiaonian233/genshin-fps-unlock) — tác giả **xiaonian233**, giấy phép MIT (đã tích hợp: FPS Unlocker native đi kèm (tools\FpsUnlock\unlockfps.exe))
  - [festivities/Blender-GenshinPBR](https://github.com/festivities/Blender-GenshinPBR) — tác giả **festivities**, giấy phép Không có LICENSE (tham khảo: shader Blender cho người làm mod (liên kết trong Tài liệu MMT))
  - [tokafew420/genshin-impact-tools](https://github.com/tokafew420/genshin-impact-tools) — tác giả **tokafew420**, giấy phép MIT (đã tích hợp: dữ liệu Công cụ Genshin (thành tựu, nguyên liệu, bí cảnh))
  - [Genshin-Stella-Mod/Genshin-Impact-ReShade](https://github.com/Genshin-Stella-Mod/Genshin-Impact-ReShade) — tác giả **Genshin-Stella-Mod**, giấy phép EULA (Sefinek) (tham khảo: tham khảo ReShade; EULA không cho phân phối lại)
  - [YJX-01/genshin-artifact-up-model](https://github.com/YJX-01/genshin-artifact-up-model) — tác giả **YJX-01**, giấy phép Không có LICENSE (đã tích hợp: ý tưởng tính xác suất nâng thánh di vật (viết lại C++))
  - [James081105/genshin-impact-mod](https://github.com/James081105/genshin-impact-mod) — tác giả **James081105**, giấy phép Không có LICENSE (tham khảo: kho tài nguyên mod mẫu (không có LICENSE, không đóng gói))
  - [MakiseKurisu/Genshin.Models](https://github.com/MakiseKurisu/Genshin.Models) — tác giả **MakiseKurisu**, giấy phép MIT (tham khảo: tham khảo cấu trúc model)
  - [CODER-T101/genshin-mod-manager](https://github.com/CODER-T101/genshin-mod-manager) — tác giả **CODER-T101**, giấy phép MIT (tham khảo: tham khảo quản lý mod)
  - [ACIIL/mihoyo-face-normal-mask](https://github.com/ACIIL/mihoyo-face-normal-mask) — tác giả **ACIIL**, giấy phép Không có LICENSE (tham khảo: công cụ Blender cho người làm mod)
  - [SilentNightSound/GIMI-Package](https://github.com/SilentNightSound/GIMI-Package) — tác giả **SilentNightSound**, giấy phép GPL-3.0 (đã tích hợp)
- Danh sách đầy đủ (gồm dự án không tích hợp và lý do): **[CREDITS.md](CREDITS.md)**.

## 🎉 Ghi nhận / Acknowledgements <a name = "acknowledgement"></a>
- Mô hình extension: aniyomiorg/aniyomi, kodjodevf/mangayomi, Seguaz/Nekoyomi. Quản lý mod: SpectrumQT/XXMI-Launcher, SilvVF/HoyoModManagerGo, jpbhatt21 & uyujkk/Integrated Mod Manager, Nexus-Mods/NexusMods.App.
- Website: [Yomi-Website](https://yomihub-project.github.io/Yomi-Website/game-mod/) · [Tải về](https://yomihub-project.github.io/Yomi-Website/game-mod/download.html) · [Hướng dẫn](https://yomihub-project.github.io/Yomi-Website/game-mod/guide.html).
- Tên, logo và nhãn hiệu game thuộc về chủ sở hữu tương ứng; dự án không liên kết với nhà phát hành.

## Giấy phép / License
GPL-3.0 — xem [LICENSE](LICENSE).
