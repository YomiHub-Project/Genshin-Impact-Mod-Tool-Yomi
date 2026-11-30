<p align="center">
  <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode"><img width=120px height=120px src="https://raw.githubusercontent.com/YomiHub-Project/Yomi-Logo/main/Yomi-Game%20Mode.png" alt="Yomi-Game Mod Launcher"></a>
  <img width=96px height=96px src="https://yomihub-project.github.io/Yomi-Website/game-mod/icons/gi.png" alt="Genshin Impact">
</p>

<h3 align="center">Genshin-Impact-Mod-Tool-Yomi</h3>

<div align="center">

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![Extension](https://img.shields.io/badge/extension-gi%201.0.2-blue.svg)](extension.json)
[![Launcher](https://img.shields.io/badge/launcher-%E2%89%A5%200.0.2-orange.svg)](https://github.com/YomiHub-Project/Yomi-Game-Mode/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

</div>

---

<p align="center"> Extension <b>Genshin Impact</b> cho <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode">Yomi-Game Mod Launcher</a>: Bộ cài mod GIMI (3Dmigoto) cho Genshin Impact, kèm GI FPS Unlocker.
    <br> Genshin Impact extension for Yomi-Game Mod Launcher: GIMI (3Dmigoto) mod tool for Genshin Impact with GI FPS Unlocker.
</p>

## 📝 Mục lục / Table of Contents
- [Giới thiệu / About](#about)
- [Bắt đầu / Getting Started](#getting_started)
- [Sử dụng / Usage](#usage)
- [Kiểm thử / Running the tests](#tests)
- [Phát hành / Deployment](#deployment)
- [Xây dựng bằng / Built Using](#built_using)
- [Đóng góp / Contributing](#contributing)
- [Tác giả / Authors](#authors)
- [Ghi nhận / Acknowledgements](#acknowledgement)

## 🧐 Giới thiệu / About <a name = "about"></a>
Mỗi game trong Yomi-Game Mod Launcher là một *extension* (mô hình kho extension của Aniyomi / Mangayomi / Nekoyomi).
Kho này chỉ chứa tệp mô tả `extension.json` (dữ liệu, **không có mã thực thi**). Từ launcher **0.0.5**, extension **không còn được nhúng sẵn**: launcher đọc danh sách từ website [Yomi-Website / game-mod](https://yomihub-project.github.io/Yomi-Website/game-mod/) rồi tải `extension.json` từ kho này.

| | |
|---|---|
| Mã extension | `gi` |
| Phiên bản | `1.0.2` (cần launcher ≥ `0.0.2`) |
| Kiểu mod | 3Dmigoto (GIMI) |
| Tệp game | `GenshinImpact.exe`, `YuanShen.exe` |
| Nguồn tìm mod | GameBanana (game id 8552); Nexus Mods (`genshinimpact`); ModDB, ModWorkshop (tìm toàn trang theo tên game) |

- GI FPS Unlocker (SpectrumQT) trong *Cài đặt → FPS Unlocker*.
- Chỉ hỗ trợ **mod hình ảnh/skin**. Không có bot, macro, chỉnh bộ nhớ, vượt anti-cheat hay gian lận.

## 🏁 Bắt đầu / Getting Started <a name = "getting_started"></a>
### Yêu cầu / Prerequisites
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode/releases/latest) ≥ `0.0.2` (Windows 7 SP1+ x86/x64, Windows 10+ ARM64, Linux qua Wine/Proton).
- Đã cài Genshin Impact bản PC.

### Cài đặt / Installing
1. Mở launcher → **Cài đặt → Extension → Kho Extension** → chọn **Genshin Impact** → **Cài đặt** (hoặc **Cài tất cả extension chính thức**).
2. Hoặc **Thêm Repo Extension** → dán `YomiHub-Project/Genshin-Impact-Mod-Tool-Yomi` (hoặc link website `https://yomihub-project.github.io/Yomi-Website/game-mod/`).

Open the launcher → **Settings → Extensions → Extension catalog** → **Genshin Impact** → **Install**, or **Add extension repo** → `YomiHub-Project/Genshin-Impact-Mod-Tool-Yomi`.

## 🎈 Sử dụng / Usage <a name="usage"></a>
1. Chọn **Genshin Impact** ở thanh bên → **Tự dò** hoặc **Chọn tệp game**.
2. **Nhập mod** (.zip/.7z/.rar/.tar/.gz/.xz/.cab/.iso, tệp chia phần, hoặc thư mục) hoặc **Tìm mod** trên các website ở trên.
3. Bật/tắt mod, preset, Mod Menu/Skin Menu (chỉ đổi skin), **Chạy game**.
4. Bật/tắt extension này: **Cài đặt → Extension** (game ẩn/hiện ở thanh bên, mod được giữ nguyên).

> ⚠️ Mod có thể vi phạm điều khoản dịch vụ của game. Người dùng tự chịu rủi ro với tài khoản của mình.

## 🔧 Kiểm thử / Running the tests <a name = "tests"></a>
Launcher kiểm tra `extension.json` khi cài (JSON hợp lệ, `id` an toàn, tên exe không chứa đường dẫn, `assetRoot`/`pakSubdir` không thoát khỏi thư mục game, `minAppVersion`). Kiểm thử tự động: `YomiGameModLauncher.exe --selftest --exit --ext-dir <thư mục chứa extension.json>`.

## 🚀 Phát hành / Deployment <a name = "deployment"></a>
Sửa `extension.json` → tăng `version` → push lên `main` → cập nhật số phiên bản trong `game-mod/extensions.json` của [Yomi-Website](https://github.com/YomiHub-Project/Yomi-Website). Launcher hiện **"Có bản cập nhật"** trong Cài đặt → Extension.

## ⛏️ Xây dựng bằng / Built Using <a name = "built_using"></a>
- JSON (schema 1) — [Hướng dẫn tạo Extension](https://github.com/YomiHub-Project/Yomi-Game-Mode/blob/main/docs/EXTENSION_GUIDE.md)
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) — C++17 / Win32 native

## 🤝 Đóng góp / Contributing <a name = "contributing"></a>
Mở issue hoặc pull request. Mọi thay đổi phải giữ nguyên tắc: chỉ mod hình ảnh, không gian lận, không đóng gói tài sản thương hiệu.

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
- Danh sách đầy đủ (gồm trình quản lý mod, công cụ chung, phần mềm đi kèm, dự án không tích hợp và lý do): **[CREDITS.md](CREDITS.md)**.

## 🎉 Ghi nhận / Acknowledgements <a name = "acknowledgement"></a>
- Mô hình extension: aniyomiorg/aniyomi, kodjodevf/mangayomi, Seguaz/Nekoyomi. Quản lý mod: SpectrumQT/XXMI-Launcher, SilvVF/HoyoModManagerGo, jpbhatt21 & uyujkk/Integrated Mod Manager, Nexus-Mods/NexusMods.App.
- Tên, logo và nhãn hiệu game thuộc về chủ sở hữu tương ứng; dự án không liên kết với nhà phát hành.

## Giấy phép / License
GPL-3.0 — xem [LICENSE](LICENSE).
