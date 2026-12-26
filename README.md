<div align="center">
  <img src="docs/assets/pisu-logo.png" alt="pisu logo" width="96" />
  <h1>pisu</h1>
  <p>
    <strong>Ứng dụng nghe nhạc YouTube Music miễn phí, nhẹ &amp; không quảng cáo cho Windows (Rust + Tauri v2)</strong><br />
    <em>Free, lightweight, ad-free Windows desktop music player — YouTube Music streaming, 60 FPS synced lyrics &amp; translation, Orbital fullscreen visualizers, and Spotify / Apple Music / YTM sync.</em>
  </p>

  <p>
    <a href="https://github.com/tonytran1100/pisu-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/tonytran1100/pisu-releases?style=flat-square&label=Latest&color=111827" alt="Latest release" />
    </a>
    <a href="https://github.com/tonytran1100/pisu-releases/releases">
      <img src="https://img.shields.io/github/downloads/tonytran1100/pisu-releases/total?style=flat-square&color=111827" alt="Total downloads" />
    </a>
    <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 10/11" />
    <img src="https://img.shields.io/badge/Rust%20%2B%20Tauri%20v2-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust + Tauri v2" />
    <a href="LICENSE">
      <img src="https://img.shields.io/github/license/tonytran1100/pisu-releases?style=flat-square&color=16a34a" alt="License GPL-3.0" />
    </a>
  </p>

  <p>
    <a href="https://github.com/tonytran1100/pisu-releases/releases/latest"><strong>⬇ Tải bản mới nhất (Windows .exe)</strong></a>
    &nbsp;·&nbsp;
    <a href="CHANGELOG.md">Lịch sử phiên bản (Changelog)</a>
    &nbsp;·&nbsp;
    <a href="CREDITS.md">Ghi công (Credits)</a>
  </p>
</div>

---

## Giao diện · Screenshots

<p align="center">
  <img src="docs/assets/home-editorial.png" alt="Trang chủ Editorial Magazine Poster" width="100%" /><br />
  <sub><strong>Trang chủ Editorial Magazine Poster</strong> — Poster sắc nét căn phải hòa mịn xuống nền màu ảnh bìa, thanh 5 bài đề xuất xếp dọc sát lề phải và thanh phát Player Pill kính mờ.</sub>
</p>

<p align="center">
  <img src="docs/assets/fullscreen-orbital.png" alt="Trình phát toàn màn hình Orbital 60 FPS" width="49%" />
  <img src="docs/assets/settings-floating.png" alt="Cửa sổ Cài đặt nổi macOS Floating Rail" width="49%" /><br />
  <sub><strong>Trái:</strong> Toàn màn hình <strong>Orbital</strong> với 7 hiệu ứng sóng kép 60 FPS &amp; lời bài hát đồng bộ tự căn giữa. &nbsp;|&nbsp; <strong>Phải:</strong> Cửa sổ <strong>Cài đặt nổi</strong> phân cấp bo góc đồng tâm &amp; lưới chọn hiệu ứng 4 cột.</sub>
</p>

---

## Tính năng nổi bật

- **Trang chủ Editorial Magazine Poster:** Poster sắc nét hòa mịn theo bảng màu ảnh bìa, thanh 5 bài đề xuất (`01–05`) xếp dọc sát lề phải; tự khoá hiển thị đang nghe với biệt danh riêng của bạn (hỏi 1 lần khi mở app, sửa được trong Cài đặt).
- **Toàn màn hình Orbital & Classic + 7 hiệu ứng sóng kép 60 FPS:** Chuyển đổi linh hoạt giữa bố cục **Orbital** và **Cổ điển**; 7 hiệu ứng (*Aura Wave, Quang phổ, Sóng Lụa, Cực Quang, Thủy Triều, Khói Sương, Cánh Hoa*) tách tín hiệu **Beat** (vòng trong) và **Vocal** (vòng ngoài), tối ưu GPU giữ mượt **60 FPS**, hỗ trợ ảnh bìa động **Apple Music Canvas**.
- **Lời bài hát 2 pha (13 nguồn) · Phiên âm & Dịch 7 ngôn ngữ:** Phản hồi nhanh và tự nâng cấp nền lên `WordSync` / `LineSync` qua SSE, kiểm chéo chống nhầm bài, tự căn giữa dòng đang phát, đổi ngôn ngữ dịch ngay trong màn hình phát và có tùy chọn *"Không có lời khả dụng"*.
- **Tách biệt Audio & MV + Tìm kiếm thông minh:** Trang Album tự nạp bản phòng thu chuẩn (`VLOLAK`) tránh lẫn MV intro dài; tìm kiếm **Top Result** chọn theo độ liên quan (hỗ trợ cả Audio lẫn Official MV chính thức), lưu 10 tìm kiếm gần nhất (15 ngày), chuyển đổi nhanh hoặc hàng loạt `Audio ↔ MV` trong Cài đặt.
- **Đồng bộ tài khoản & Thư viện:** Đăng nhập & đồng bộ playlist từ **Spotify**, **Apple Music**, **YouTube Music**; nhập từ link/CSV/M3U; kéo-thả bài hát vào Playlist hoặc **Bài hát yêu thích**; **True Shuffle** chống lặp bài; danh sách chặn nghệ sĩ/bài hát; 8 mẫu bìa Playlist **Ambient** pastel.
- **Nhẹ, An toàn & Tự cập nhật 1-click:** Đóng gói **1 file `.exe` duy nhất (~9.5 MB)**, font **Cal Sans** offline, **0 request CDN ngoài**, giảm RAM WebView2 khi thu nhỏ, kiểm tra **SHA-256** bắt buộc khi tự cập nhật qua GitHub Releases.

<details>
<summary><strong>English Quick Summary</strong></summary>

- **Native Windows & lightweight:** Single portable `.exe` (~9.5 MB) built with **Rust + Tauri v2 + Axum**, embedded UI via `rust-embed`, offline `Cal Sans` font, and WebView2 memory reduction when minimized.
- **Ad-free YouTube Music streaming:** Dual audio deck engine with smooth transitions, Audio vs MV separation (studio `VLOLAK` album tracks), relevance-ranked Top Result search, and batch `Audio ↔ MV` converter.
- **60 FPS Fullscreen & Synced Lyrics:** Orbital & Classic layouts, 7 dual-ring Beat/Vocal visualizers, Apple Music Motion Artwork (Canvas), 2-phase 13-provider lyrics with cross-verification, auto-centering, transliteration, and 7-language inline translation.
- **Sync & Library:** Spotify, Apple Music, and YouTube Music playlist sync, link/CSV/M3U import, pointer drag-and-drop to playlists/likes, True Shuffle, artist/track blocklist, and SHA-256 verified GitHub Releases auto-updater.
- **License:** Free and open source under **GPL-3.0**.

</details>

---

## Cài đặt & Chế độ Portable

1. Tải file `pisu-vX.Y.Z.exe` mới nhất tại [**Releases → Latest**](https://github.com/tonytran1100/pisu-releases/releases/latest).
2. Nháy đúp để chạy ngay — **không cần cài đặt**, không giải nén rác vào `%TEMP%`.
3. Dữ liệu cá nhân (Bài hát yêu thích, Playlist, Biệt danh, Cài đặt) được lưu tại:
   ```text
   %LOCALAPPDATA%\Pisu\data\mochy_data.json
   ```
4. **Chế độ Portable (chép USB):** Tạo một file rỗng tên `portable.txt` nằm cạnh file `.exe`, pisu sẽ tự động lưu dữ liệu vào thư mục `data` kế bên.

---

## Phím tắt

| Phím tắt | Chức năng |
| :--- | :--- |
| `Space` | Phát / Tạm dừng |
| `F` / `Esc` | Mở / Đóng trình phát toàn màn hình (hoặc đóng hộp thoại) |
| `Ctrl + K` hoặc `/` | Nhảy nhanh tới ô Tìm kiếm |
| `Ctrl + B` | Thu gọn / Mở rộng thanh bên (Sidebar) |
| `Ctrl + ,` | Mở nhanh cửa sổ Cài đặt |
| `Alt + ←` / `→` | Quay lại / Tiến tới trang trước |
| **Lăn chuột** *(Player Pill / Toàn màn hình)* | Tăng / Giảm âm lượng |

---

## Yêu cầu hệ thống

- **Hệ điều hành:** Windows 10 hoặc Windows 11 (64-bit)
- **Runtime:** Microsoft Edge WebView2 Runtime *(có sẵn trên Windows 11 và đa số Windows 10 cập nhật)*
- **Kết nối mạng:** Cần Internet để phát nhạc, lấy lời bài hát và đồng bộ playlist

---

## Bản quyền & Ghi công

- **Tác giả:** **Tony Trần**
- **Giấy phép:** [**GPL-3.0**](LICENSE) — Miễn phí hoàn toàn, không quảng cáo, không paywall.
- **Ghi công mã nguồn mở:** Xem chi tiết tại [**CREDITS.md**](CREDITS.md) *(bao gồm lõi DSP và tham khảo kỹ thuật từ [Mochy Music](https://github.com/realidkroo/mochy-music) bởi **realidkroo**)*.
