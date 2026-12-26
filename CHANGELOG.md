# Lịch sử phiên bản pisu

Tất cả các gói `.zip` phát hành cho Windows (`[Pp]isu-App-Windows-vX.Y.Z.zip`) và `CHANGELOG.md` được `build_app.py` tự động đồng bộ lưu trữ công khai trên thư mục Google Drive **Pisu - Music Player**.  
Trên máy cá nhân chỉ giữ lại bản chạy mới nhất tại `releases/pisu-vX.Y.Z.exe` để giải phóng dung lượng ổ đĩa.

---

## v2.6.2 — 2026-12-26
**File đóng gói:** `pisu-v2.6.2.exe` · `zips/pisu-App-Windows-v2.6.2.zip`

- **Banner Trang chủ Editorial Magazine Poster & Biệt danh người dùng:**
  - Thay banner trang chủ sang bố cục poster tạp chí sắc nét căn phải hòa mịn xuống danh sách, thanh 5 bài đề xuất xếp dọc sát lề phải (`01–05`); tự khoá hiển thị `"<nickname> đang nghe"` khi đang phát, giữ 2.5 giây sau khi tạm dừng rồi mới chuyển sang đề xuất `01`, và chỉ tạm dừng đếm ngược khi rê chuột lên nút Phát.
  - Thêm bước nhập biệt danh 1 lần khi mở app lần đầu (lưu trong `mochy_data.json`, sửa được trong Cài đặt).
- **Tối ưu GPU toàn màn hình (60 FPS) & Tự động căn giữa Lời bài hát:**
  - Tĩnh hóa canvas nền `48×48`, tắt CSS orbs khi canvas đồng bộ, bỏ `will-change` hàng loạt và `drop-shadow` SVG giúp giảm tải GPU rõ rệt trong khi vẫn giữ mượt **60 FPS** cho visualizer và synced lyrics.
  - Sửa lỗi synced lyrics đôi khi không tự động cuộn dòng đang phát về giữa màn hình.
- **Tìm kiếm Top Result hỗ trợ MV chính thức:**
  - Cho phép bản MV chính thức làm kết quả hàng đầu khi là bản khớp sát nhất (ví dụ *"river south jj lin"*), phạt mạnh bản fan cover/reupload và bản live không yêu cầu, vẫn ưu tiên Audio mặc định và tách riêng mục MV bên dưới.
- **Trau chuốt giao diện & sửa lỗi hiển thị:**
  - Xóa toàn bộ `text-shadow` tối gây bóng đen sau chữ bị cắt; loại bỏ khung ảnh bìa trong playlist/album ở cửa sổ hẹp (`≤ 920px`) chỉ giữ nền mờ.
  - Sửa lệch cột thời lượng bài hát khi bài không có thời lượng; tối giản bộ chọn bìa playlist thành các ô màu bo tròn đồng tâm (chỉ giữ chữ `Auto` ở ô tự động).

---

## v2.6.1 — 2026-12-26
**File đóng gói:** `pisu-v2.6.1.exe` · `zips/pisu-App-Windows-v2.6.1.zip`

- **Lời bài hát 2 pha, Phiên âm (Latin hóa) & Dịch lời:**
  - Nạp lời bài hát 2 pha (trả lời nhanh tức thì + thu thập nền đủ 13 nguồn và tự nâng cấp mượt qua SSE `/api/lyrics/stream`), khắc phục triệt để lỗi lệch thời lượng (`durationSec` / `durationSeconds`) gây chọn nhầm `YouTube Music (Plain)`.
  - Bổ sung phụ đề **Phiên âm (Latin hóa)** và **Dịch lời** miễn phí (hỗ trợ TTML `x-roman`/`x-translation`, fallback `clients5.google.com`), kèm capsule con lăn đổi 7 ngôn ngữ dịch 1 dòng ngay khi bấm **Dịch** lần 2 và tùy chọn **"Không có lời khả dụng"** riêng cho từng bài hát.
- **Font `Cal Sans` đóng gói offline & trau chuốt giao diện đồng bộ:**
  - Chuyển toàn bộ giao diện sang font **Cal Sans** offline (~42 KB) cân chỉnh `ascent-override: 105% / descent-override: 23%` để chữ nằm chính giữa quang học bên trong nút & pill, nới giãn chữ và tăng +20% cỡ các đề mục.
  - Bổ sung hiệu ứng **Sliding Pill** mượt bằng GPU cho mọi thanh chọn `.segmented`, `.fs-lp-submode-pill` và `.pill-tabs` 1 hàng; giới hạn tốc độ lăn chuột trong Toàn màn hình Orbital (`Lyrics` & `Queue`); ẩn ô `.track-dur` rỗng trên trang Nghệ sĩ.
  - Gỡ bỏ hoàn toàn tính năng nền bầu trời theo giờ (**Sky Theme**), gom tùy chọn **Nút đóng cửa sổ** vào `Hiệu năng & Cửa sổ`.
- **Tìm kiếm kiểu Mochy & Lịch sử tìm kiếm bền vững:**
  - Banner đầu trang Tìm kiếm tự chọn **1 kết quả khớp nhất duy nhất** theo độ liên quan (`Top Result` + `Exact Match` + gấp dấu tiếng Việt: tìm *americano* hiện bài hát + nút Phát, tìm *orange* hiện trang Nghệ sĩ), khắc phục lỗi thẻ MV chèn lên nút lọc tab **Video**.
  - Chuyển lịch sử tìm kiếm từ `localStorage` sang lưu đĩa trong `mochy_data.json` (**tối đa 10 mục gần nhất**, tự gộp trùng đẩy lên đầu, **tự xóa sau 15 ngày**).
- **Bìa Playlist Ambient, Trang chủ cửa sổ nhỏ, Ảnh bìa MV nét & Kéo thả tim:**
  - Nâng cấp tạo/chỉnh sửa playlist sang modal kèm live preview và **8 mẫu bìa Ambient pastel** dịu mắt + tùy chọn `Tự động` (xóa ô nhập inline trong Thư viện, thêm nút **Đổi bìa** trong trang playlist).
  - Thêm cặp nút tròn kính mờ `‹ / ›` cho các hàng cuộn ngang trên Trang chủ và co cột responsive để không mất bài bên phải ở cửa sổ `760×540`.
  - Nâng độ nét ảnh bìa MV (`maxresdefault` tự hạ cấp khi 404 + nâng cấp ảnh phòng thu `1400×1400` trên thanh phát & Toàn màn hình) và hỗ trợ **kéo thả bài hát vào `"Bài hát yêu thích"`** để thả tim nhanh.

---

## v2.6.0 — 2026-12-23
**File đóng gói:** `pisu-v2.6.0.exe` · `zips/pisu-App-Windows-v2.6.0.zip`

- **Cửa sổ Cài đặt nổi macOS Floating Rail & Bo góc đồng tâm:**
  - Thiết kế lại toàn bộ Cài đặt thành cửa sổ kính mờ nổi (`22px → 14px → 9px`) với sidebar phân cấp dạng cây thu gọn/mở rộng (4 nhóm / 9 mục + chân trang **Cập nhật & Thông tin** ghim cố định), tìm kiếm nhanh không dấu, phím tắt `Ctrl+,` / `Esc`, tiêu đề nổi bật và lược bỏ mô tả thừa.
  - Nâng cấp bộ chọn **Kiểu hiệu ứng** sang lưới 4 cột đều hàng có hình minh họa riêng cho 7 hiệu ứng (tự bật mức `Vừa` khi bấm chọn).
- **Đồng bộ nút giao diện bo tròn nền kính mờ & Toàn màn hình Orbital:**
  - Đồng bộ toàn bộ nút hành động chính/phụ sang dạng pill bo tròn kính mờ sáng tương phản cao (không còn nút đỏ cũ), ảnh bìa tròn đồng tâm trên player pill, công tắc trắng sáng rõ nét.
  - Giới hạn độ dài tên bài hát toàn màn hình 1 dòng tới đúng rìa vòng Aura Wave trong, tự trượt mượt khi rê chuột vào và làm mịn shadow fade nhiều tầng.
- **Tách triệt để Audio/MV trong Album & Kiểm chéo lời bài hát:**
  - Tự động tải danh sách phát phòng thu chuẩn (`VLOLAK`) cho mọi trang Album để loại bỏ hoàn toàn tình trạng lẫn MV (`OMV`) có intro dài vào danh sách bài hát; tách riêng mục **Video (MV)** nếu album có video bổ sung.
  - Bổ sung cơ chế **kiểm chéo nội dung lời (Text-Overlap Cross-Verification)** theo mốc `videoId` của YouTube Music: tự xác thực `WordSync` đúng bài để luôn ưu tiên `WordSync > LineSync > Plain`, đồng thời loại bỏ lời karaoke bị nhầm bài.
- **True Shuffle, Danh sách chặn & Thao tác Desktop nâng cao:**
  - Bổ sung thuật toán **True Shuffle** chống lặp bài vừa nghe và giãn cách nghệ sĩ; tính năng **Chặn bài hát / nghệ sĩ** khỏi Trang chủ & hàng đợi đề xuất.
  - Hỗ trợ chọn nhiều bài (`Ctrl` / `Shift` + Click), thanh thao tác hàng loạt kính mờ, và kéo-thả bài hát bằng pointer thả trực tiếp vào Playlist ở sidebar hoặc Hàng đợi.
- **Tăng cường bảo mật & dọn dẹp mã nguồn:**
  - Đóng gói nội bộ `hls.min.js` (0 request CDN ngoài), kiểm tra SSRF (`net_guard.rs`), xác thực SHA-256 + host GitHub bắt buộc khi tự cập nhật, khóa CORS cổng local, siết header CSP/`nosniff`/`no-referrer` và dọn sạch file Python v1.x cũ.

---

## v2.5.1 — 2026-12-22
**File đóng gói:** `pisu-v2.5.1.exe` · `zips/pisu-App-Windows-v2.5.1.zip`

- **Tách biệt hoàn toàn bản Audio và bản MV:**
  - Bản Audio và bản MV của cùng một bài hát được quản lý như hai bài độc lập trong Bài hát yêu thích, Playlist, Hàng đợi và Tìm kiếm — loại bỏ lỗi lẫn trạng thái thích hoặc lệch lời bài hát do intro MV; hiển thị nhãn `MV` tĩnh để phân biệt nhanh phiên bản.
- **Tìm kiếm ưu tiên bản Audio & tách khu vực MV:**
  - Kết quả tìm kiếm luôn ưu tiên bản Audio chuẩn ở mục **Bài hát khớp nhất** và danh sách **Bài hát**, đồng thời tách riêng kết quả MV sang mục **Video âm nhạc (MV)**.
- **Đổi nhanh Audio ↔ MV từng bài & chuyển đổi hàng loạt trong Cài đặt:**
  - Bổ sung tùy chọn chuột phải **Chuyển sang bản Audio chuẩn** / **Chuyển sang bản Video (MV)** cho từng bài, cùng công cụ chuyển đổi hàng loạt (`MV ↔ Audio`) cho Bài hát yêu thích hoặc từng Playlist tại `Cài đặt → Lưu trữ` (kèm thanh tiến độ, báo cáo kết quả, tự chống trùng lặp và **Hoàn tác 1 bước**).

---

## v2.5.0 — 2026-12-18
**File đóng gói:** `pisu-v2.5.0.exe` · `zips/pisu-App-Windows-v2.5.0.zip`

- **Thiết kế lại Trình phát toàn màn hình Orbital & tùy chọn giao diện Cổ điển (v2.4):**
  - Ảnh bìa đĩa tròn với thanh thời gian cong, cụm nút điều khiển cong trượt mượt, cụm 3 nút góc phải kính mờ, hỗ trợ lăn chuột chỉnh âm lượng, ấn lại nút **Lời bài hát** để chọn nhà cung cấp riêng cho từng bài, ấn lại nút **Hàng đợi** để cuộn nhanh về đầu danh sách, cùng tùy chọn chuyển đổi giữa giao diện **Orbital (v2.5)** và **Cổ điển (v2.4)** trong `Cài đặt → Hiển thị`.
- **7 hiệu ứng sóng kép nháy theo Beat & Vocal:**
  - Bổ sung đầy đủ 7 kiểu (**Aura Wave**, **Quang phổ**, **Sóng Lụa**, **Cực Quang**, **Thủy Triều**, **Khói Sương**, **Cánh Hoa**) — tách tín hiệu Mid/Side WebAudio để vòng trong nháy theo nhịp trống/bass và vòng ngoài cong sát mép phải phản hồi dịu theo giọng hát, giữ khoảng trống sạch cho thanh thời gian và chữ.
- **Tìm kiếm, nguồn nhạc, tự động bổ sung hàng đợi & hiệu năng:**
  - Ưu tiên hiển thị **Bài hát khớp nhất** kèm nút phát ngay trên đầu kết quả tìm kiếm rồi mới tới nghệ sĩ, tự động thêm bài đề xuất khi hàng đợi sắp hết, sửa tải ảnh bìa tìm kiếm, tối ưu cuộn danh sách phát/lời bài hát, tái cấu trúc mã nguồn theo mô-đun hướng đối tượng và ưu tiên GPU rời trên Windows khi khả dụng.

---

## v2.4.4 — 2026-12-03
**File đóng gói:** `pisu-v2.4.4.exe` · `zips/pisu-App-Windows-v2.4.4.zip`

- **Tiết kiệm RAM khi thu nhỏ Taskbar / ẩn khay hệ thống:**
  - Chuyển sang API chính thức của WebView2 (`ICoreWebView2Controller::SetIsVisible` và `ICoreWebView2_19::SetMemoryUsageTargetLevel`) kết hợp dọn DOM/cache nhẹ khi thu nhỏ hoặc đóng xuống khay, đồng thời khôi phục đầy đủ giao diện và màn hình phát toàn màn hình khi mở lại.
  - Bổ sung công tắc bật/tắt **Tiết kiệm RAM khi thu nhỏ** trong `Cài đặt → Hiển thị` (mặc định Bật).
- **Thiết kế lại trang Cài đặt tối giản:**
  - Chuyển lại thành trang đầy đủ dạng danh sách nhóm dòng phẳng, loại bỏ hiệu ứng glow, rút gọn mô tả và đổi các thẻ lựa chọn (`Ảnh bìa động`, `Nền toàn màn hình`, `Nút đóng cửa sổ`, `Nền bầu trời`) thành segmented control nhỏ gọn.
- **Loại bỏ Spotify Canvas:**
  - Gỡ bỏ `spotify-silent` WebView2 ẩn và logic tải Canvas từ Spotify, chỉ giữ **Apple Music Canvas** và **Ảnh bìa tĩnh** (giữ nguyên đăng nhập OAuth Spotify để đồng bộ playlist).
- **Hoàn thiện giao diện & điều hướng:**
  - Làm mượt phần blend giữa ảnh bìa và nền ở danh sách nhạc màn hình hẹp (`<= 920px`), sửa avatar tròn Spotify không bị ép dẹp khi thu phóng cửa sổ, và thêm thao tác click biểu tượng `pisu` trên sidebar để làm mới đề xuất Trang chủ.

---

## v2.4.3 — 2026-12-02
**File đóng gói:** `pisu-v2.4.3.exe` · `zips/pisu-App-Windows-v2.4.3.zip`

- **Nền bầu trời theo khung giờ (Dark Sky Atmosphere):**
  - Bổ sung 10 bảng màu bầu trời theo thời gian thực (`04:58` Rạng đông → `12:04` Giữa trưa → `18:22` Hoàng hôn → `23:30` Nửa đêm) pha sắc mượt lên nền ứng dụng, hỗ trợ chọn nhanh khung giờ, chế độ **Đen xám cổ điển** và 3 mức độ đậm màu (**Dịu · Vừa · Rực**) trong `Cài đặt → Hiển thị`.
  - Blend mượt **Hero Banner** trang chủ (và Split-View màn hình hẹp) bằng `mask-image` trong suốt thẳng vào nền bầu trời phía sau, loại bỏ hoàn toàn đường cắt ngang và tối ưu độ tương phản chữ phụ, tab lọc Thư viện/Tìm kiếm cùng ô tạo playlist trên nền sáng ban ngày.
- **Thanh tìm kiếm Liquid Glass & Đồng bộ biểu tượng trái tim đặc:**
  - Chuyển thanh tìm kiếm và danh sách gợi ý sang hiệu ứng kính mờ (`backdrop-filter`) đồng nhất với thanh Player và Sidebar (kèm fallback tắt blur ở Eco Mode).
  - Đồng bộ biểu tượng trái tim **Bài hát yêu thích** trên Sidebar, thẻ đĩa vinyl và danh sách sang tim đặc (không rỗng ở giữa); sửa lỗi `hydrateIcons()` khi vào Cài đặt làm nút tim đã thích trên thanh Player bị trở về tim rỗng.

---

## v2.4.2 — 2026-12-01
**File đóng gói:** `pisu-v2.4.2.exe` · `zips/pisu-App-Windows-v2.4.2.zip`

- **Thu gọn thanh âm lượng trong Fullscreen Player:**
  - Xóa hàng thanh kéo riêng chiếm diện tích dọc, trả lại kích thước ảnh bìa lớn `44dvh`.
  - Gộp thành nút loa tròn `38×38px` (`.fs-vol-pill`) đặt chung hàng với nút **Lời bài hát** và **Hàng đợi**; rê chuột để mở rộng ngang thanh kéo vệt trắng (`92px`) đồng bộ 2 chiều với thanh phát trên cùng, bấm để tắt/bật tiếng nhanh.

---

## v2.4.1 — 2026-12-01
**File đóng gói:** `pisu-v2.4.1.exe` · `zips/pisu-App-Windows-v2.4.1.zip`

- **Loại bỏ rãnh đen thanh cuộn lề phải:** Ẩn thanh cuộn mặc định toàn app giúp banner và Split-View tràn viền sát mép, thay bằng thanh cuộn nổi `3px` tự ẩn khi đứng yên.
- **Tìm kiếm 2 cột kiểu Mochy & sửa lỗi bấm Enter 2 lần:** Bổ sung lịch sử tìm kiếm cùng 10 thẻ **Tâm trạng & Thể loại** khi ô tìm kiếm trống, tự đẩy lịch sử sang cột phải khi có kết quả và sửa lỗi `runSearch()` không chuyển truy vấn ngay lần Enter đầu.
- **Trang Thư viện mới thay thế Albums Cover Flow:** Giữ 4 mục sidebar chính (`Trang chủ · Tìm kiếm · Bài hát yêu thích · Thư viện`) với 5 tab lọc, thẻ thống kê hoạt động nghe nhạc, 4 thẻ danh mục, tạo playlist nhanh nội tuyến và lưới Album tổng hợp từ thư viện đã lưu.
- **Split-View ảnh bìa `1400×1400`, Live Artwork & Bảng 3 cột sắp xếp trực tiếp:**
  - Bổ sung `/api/hires-cover` lấy bìa phòng thu `1400×1400` từ Apple Music / iTunes (fallback YTM `w1200`), phủ toàn nửa màn hình trái kết hợp **Live Artwork** chu kỳ `6s` tự tải và decode trước `2s`.
  - Giao diện thu nhỏ (`≤ 920px`) đổi thành Hero Banner tràn viền giống Trang chủ.
  - Bảng 3 cột (**Tên bài · Nghệ sĩ · Thời lượng**) bỏ dropdown rườm rà, dời cụm nút **Phát · Xáo trộn** sang góc phải và hỗ trợ click trực tiếp vào **Tên bài / Nghệ sĩ** để sắp xếp (**A–Z ↑ → Z–A ↓ → Mặc định**).
- **Context Menu nổi & Âm lượng Fullscreen:** Viết lại Context Menu `290px` kèm **Playlist Picker nội tuyến**; bổ sung thanh chỉnh âm lượng kiểu Apple Music đồng bộ 2 chiều trong Fullscreen Player, sửa lỗi mất vệt trắng âm lượng khi hover và mượt hóa chuyển tab qua `requestAnimationFrame`.

---

## v2.4.0 — 2026-11-28
**File đóng gói:** `pisu-v2.4.0.exe` · `zips/pisu-App-Windows-v2.4.0.zip`

- **Thiết kế lại giao diện Matte Soft-Tint:**
  - Đồng bộ bo góc mềm `9px` cho nút bấm, thẻ trạng thái và tab Cài đặt (bỏ dáng viên nang/khung bao tiêu đề), kết hợp bố cục Bento 2 cột cho `Cài đặt → Hiển thị`.
  - Danh sách bài hát bỏ số thứ tự, bổ sung cột sóng equalizer 3 thanh trên ảnh bìa bài đang phát và đồng bộ trạng thái đang phát tức thì khi chuyển bài.
- **Thích Album & Mục Album (Cover Flow 3D / Danh sách lưới):**
  - Thay nút Lưu thành Playlist ở trang Album thành **Thích album**, đồng thời tự tổng hợp album từ các bài hát yêu thích.
  - Bổ sung mục **Album** với giao diện **Cover Flow 3D** toàn màn hình kiểu iPod (lật 3D sang popup kính mờ Liquid Glass, đồng bộ tim đỏ theo cả `videoId` lẫn tên bài + nghệ sĩ chuẩn hóa, không thanh cuộn dọc) cùng tùy chọn chuyển đổi **Cover Flow 3D / Danh sách lưới** trong `Cài đặt → Hiển thị`.
- **Animation tim thích & Tự ẩn thanh cuộn toàn app:**
  - Thêm hiệu ứng Spring Pop + vòng halo đỏ mảnh khi thích bài hát (tự tắt trong Eco Mode / `prefers-reduced-motion`).
  - Tự động ẩn thanh cuộn trên toàn bộ app khi đứng yên, chỉ hiển thị mượt khi đang cuộn hoặc rê chuột.
- **Tìm lời bài hát ưu tiên chính xác:**
  - Nâng cấp thứ tự ưu tiên **WordSync → LineSync → Plain** dựa chặt chẽ vào tên bài hát, ca sĩ, album và thời lượng; loại bỏ các nguồn fallback tìm vét cạn gây ghép sai lời.

---

## v2.3.1 — 2026-11-28
**File đóng gói:** `pisu-v2.3.1.exe` · `zips/pisu-App-Windows-v2.3.1.zip`

- **Lưu & khôi phục phiên làm việc trước khi thoát app:**
  - Tự động ghi nhận hàng đợi phát (`queue`, `originalQueue`, `queueIndex`, `shuffle`, `repeat`), bài hát đang nghe và chính xác phút/giây đang phát vào cả cấu hình lưu trữ & `localStorage`.
  - Khi mở lại ứng dụng, phiên nghe trước đó được khôi phục sẵn sàng ở trạng thái tạm dừng ngay đúng vị trí giây cũ.
- **Khắc phục lỗi tìm nhầm lời bài hát & lyrics chạy sớm hơn nhạc:**
  - Siết chặt bộ lọc đối chiếu tiêu đề (loại bỏ hậu tố `mv`, `m/v`, `vietsub`, `karaoke`, `sped up`, `slowed`, `cover`...), nghệ sĩ và thời lượng tại PaxSenix, LrcLib, `best_match` và thêm `duration_fit_score` trong `pick_best`.
  - Bỏ khoảng cộng sớm `+0.08s` và bù độ trễ đường tiếng WebAudio/WASAPI thực tế để lời bài hát khớp nhịp nhạc hơn.
- **Chuyển bài tức thì không trễ fade:**
  - Gỡ bỏ độ trễ `quick_fade` (0.45s) khi người dùng bấm chuyển bài / Next / Prev thủ công, giữ Crossmix/AutoMix chỉ dành cho chuyển bài tự động khi hết bài.
- **Chọn nền Ambient toàn màn hình (Blur động / Blur tĩnh):**
  - Bổ sung tùy chọn trong `Cài đặt → Hiển thị` cho phép chuyển đổi giữa **Blur động (Dynamic)** và **Blur tĩnh (Static · Nhẹ iGPU)** nhằm tắt canvas sync và animation nền để giảm tải GPU tích hợp.

---

## v2.3.0 — 2026-11-25
**File đóng gói:** `pisu-v2.3.0.exe` · `zips/pisu-App-Windows-v2.3.0.zip`

- **Đồng bộ playlist thủ công từ tài khoản Spotify & YouTube Music:**
  - Cho phép đăng nhập **Spotify** và **YouTube Music**, tự chọn những playlist muốn đồng bộ và nhấn nút đồng bộ khi cần (tuyệt đối không tự động đồng bộ mỗi khi mở ứng dụng).
- **Bộ lọc khớp nhạc chặt chẽ & báo cáo bài bỏ qua:**
  - Chấm điểm đồng thời tên bài hát (bỏ dấu & hậu tố), nghệ sĩ, sai lệch thời lượng và loại bỏ sai lệch phiên bản (`remix`, `live`, `karaoke`, `cover`, `slowed`, `sped up`…). Bài không khớp sẽ được bỏ qua và liệt kê rõ thay vì ghép nhầm.
- **Thiết kế lại toàn bộ giao diện Cài đặt (`#view-settings`):**
  - Bố cục kính mờ tối giản, hiện đại, đồng bộ với Trang chủ & Dynamic Player Pill, rút gọn toàn bộ mô tả dài dòng cho trải nghiệm chuyên nghiệp hơn.
- **Tinh gọn Trình phát toàn màn hình:**
  - Chuyển nút **Lời bài hát** và **Danh sách chờ** thành 2 nút tròn chỉ hiển thị biểu tượng (icon-only).
- **Sửa lỗi Pause / Phát liên tục tốc độ cao:**
  - Khắc phục xung đột WebAudio automation & sequence guard khi bấm Pause/Phát nhanh liên tiếp (fade mượt 0.18s, không bị mất tiếng).

---

## v2.2.2 — 2026-11-24
**File đóng gói:** `pisu-v2.2.2.exe` · `zips/pisu-App-Windows-v2.2.2.zip`

- **Khôi phục tính năng Toàn màn hình bằng phím `F11`:**
  - Bổ sung `/api/desktop/window/toggle_fullscreen` nối trực tiếp vào `set_fullscreen` của Tauri v2, giúp nhấn `F11` bật/tắt chế độ toàn màn hình hệ thống mượt mà trên cửa sổ tràn viền.
- **Thanh kéo nhích xuống ngay trong Trình phát toàn màn hình:**
  - Thêm vùng kéo `#fs-top-drag` phía trên mũi tên thu nhỏ `#btn-close-fs`: rê chuột vào mép trên giữa màn hình sẽ hiện vạch nắm mảnh và đẩy êm mũi tên thu nhỏ xuống `10px` để dễ nắm kéo hoặc nhấp đúp phóng to cửa sổ như ở Trang chủ.

---

## v2.2.1 — 2026-11-24
**File đóng gói:** `pisu-v2.2.1.exe` · `zips/pisu-App-Windows-v2.2.1.zip`

- **Cải tiến cụm điều khiển cửa sổ tràn viền (tránh bấm nhầm thoát app):**
  - Hiển thị cố định gọn nhẹ cả 3 nút `—` `▢` `×` (`26×26 px`, tổng `90×34 px`) ở góc trên bên phải màn hình chính và luôn giữ hàng ngang kể cả khi thu hẹp cửa sổ.
  - Tự động **ẩn hoàn toàn** cụm nút cửa sổ khi mở Trình phát toàn màn hình để người dùng không vô thức bấm nhầm nút `×` thay cho mũi tên thu nhỏ.
- **Đơn giản hóa nút điều hướng trên thanh nổi:**
  - Loại bỏ nút **Tiến tới** (`#btn-nav-forward`), chỉ giữ 1 nút tròn **Quay lại** (`36×36 px`) gọn gàng.
  - Tự động xóa phần lịch sử phía sau khi quay lại và reset sạch lịch sử điều hướng khi bấm vào **Trang chủ**, khắc phục triệt để tình trạng thanh điều hướng bị kẹt hiển thị mãi.

---

## v2.2.0 — 2026-11-24
**File đóng gói:** `pisu-v2.2.0.exe` · `zips/pisu-App-Windows-v2.2.0.zip`

- **Giao diện cửa sổ tràn viền (Borderless / Frameless) phong cách Spotify / Apple Music:**
  - Loại bỏ thanh tiêu đề mặc định của Windows (`.decorations(false)` kèm đổ bóng cửa sổ `.shadow(true)`), giữ nguyên kéo giãn 4 cạnh và nhấp đúp phóng to/khôi phục cửa sổ.
  - Cụm nút điều khiển cửa sổ kính mờ góc trên phải mặc định thu gọn thành 1 nút **`×`** duy nhất để tiết kiệm diện tích; rê chuột sẽ mở rộng mượt sang ngang (hoặc tự động mở dọc xuống dưới khi cửa sổ thu hẹp `≤ 960px`). Tự làm mờ dịu khi mở Trình phát toàn màn hình.
  - Bổ sung vùng kéo riêng ngay phía trên con nhộng (`#pill-top-drag`): rê chuột vào mép trên giữa màn hình sẽ hiện vạch nắm mảnh và nhích nhẹ thanh player xuống `10px` (thuần CSS GPU compositor, 0% tài nguyên lúc đứng yên) giúp nắm kéo hoặc nhấp đúp phóng to thuận tiện hơn.
- **Đồng bộ toàn bộ nút & menu bo tròn kính mờ:**
  - Chuyển các nút hành động (`Phát ngay`, `Phát`, `Xáo trộn`, ...) sang dáng viên nang kính mờ (`border-radius: 999px`) và các nút icon trên banner (`♡`, `...`) sang hình tròn kính mờ `36×36 px`.
  - Thay hộp `<select>` sắp xếp mặc định của Windows bằng dropdown kính mờ bo góc `.glass-select` mượt mà trên toàn app (tương thích sẵn với Chế độ Tiết kiệm tài nguyên).
- **Tinh chỉnh Ambient trên Con nhộng & Tối ưu GPU Toàn màn hình:**
  - Khôi phục vầng sáng ambient từ màu bìa album ở phía trái con nhộng (`240px × 110px`), kết hợp `no-repeat` và `background-clip: padding-box` để loại bỏ hoàn toàn vệt màu thừa ở viền kính bên phải.
  - Giảm tải iGPU đáng kể ở chế độ Toàn màn hình: làm mờ sẵn nền ambient trên canvas nhỏ `48×48` thay vì `filter: blur(110px)` phủ toàn màn hình, bỏ `filter: blur(78px)` trên 2 khối `.fs-ambient-orb`, bỏ `blur` lời bài hát & `backdrop-filter` trên các nút phụ toàn màn hình, đồng thời ưu tiên cover động H.264 `720p`.

---

## v2.1.0 — 2026-11-24
**File đóng gói:** `pisu-v2.1.0.exe` · `zips/pisu-App-Windows-v2.1.0.zip`

- **Thanh phát nhạc Dynamic Pill nổi giữa màn hình kiểu Mochy:**
  - Thiết kế con nhộng kính mờ dịu mắt (`backdrop-filter` + viền mềm đồng bộ thanh bên), loại bỏ vệt màu thừa, căn giữa cân đối nút Play/Pause và chỉ giữ gọn biểu tượng Dolby Atmos.
  - Thanh âm lượng trắng/xám không cục kéo giúp bấm hoặc rê chỉnh chính xác từng mức âm lượng.
  - Hỗ trợ kéo tua nhạc trực tiếp trên thanh tiến trình dưới đáy con nhộng.
- **Tìm kiếm gợi ý liên tục khi gõ:**
  - Bổ sung API `GET /api/search/suggest` hiển thị ngay danh sách gợi ý tìm kiếm và kết quả nhanh (Nghệ sĩ, Bài hát, Album) ngay khi gõ, đồng thời tự động cập nhật kết quả mà không cần nhấn Enter.
- **Chế độ Tiết kiệm tài nguyên (Eco Mode) trong *Cài đặt → Cover động & Giao diện*:**
  - Mặc định dùng ảnh bìa tĩnh và nền ambient toàn màn hình tĩnh (tắt render canvas & chuyển động orb/blur), đồng thời tắt hiệu ứng blur GPU trên thanh điều hướng, blur lời bài hát, dừng tự trượt banner trang chủ, tắt hover-prefetch và giảm tải phân tích AutoMix.
- **Dọn gọn Trang chủ & sửa lỗi trang Nghệ sĩ:**
  - Lược bỏ tiêu đề `Trang chủ` và nút làm mới thủ công (tự động làm mới đề xuất khi mở ứng dụng và sau mỗi 10 bài đã nghe), thay thanh breadcrumb bằng cụm nút Back/Forward nổi gọn gàng vẫn giữ nguyên lịch sử điều hướng chính xác.
  - Sửa lỗi mất tên nghệ sĩ và danh sách bài hát nổi bật trên trang Nghệ sĩ (`/api/artist`).

---

## v2.0.1 — 2026-11-24
**File đóng gói:** `pisu-v2.0.1.exe` (~7.51 MB) · `zips/pisu-App-Windows-v2.0.1.zip`

- **Tích hợp hệ thống Tự động Cập nhật 1-Click qua GitHub Releases (`tonytran1100/pisu-releases`):**
  - Tự động kiểm tra ngầm `latest.json` sau khi mở app (~3 giây, không ảnh hưởng thời gian khởi động) và bổ sung nút **Kiểm tra cập nhật** trong *Cài đặt → Giới thiệu*.
  - Hiển thị thông báo nổi gọn gàng kèm ghi chú thay đổi khi có bản mới; bấm **Cập nhật ngay** để tải trực tiếp file `.exe` mới, **xác thực toàn vẹn `SHA-256`**, tự đóng ứng dụng, thay thế file chạy và khởi động lại ngay (giữ nguyên 100% thư viện & cài đặt).
  - Thêm script đóng gói `pisu-v2/package_release.py` tự động xuất `pisu-vX.Y.Z.exe`, gói `.zip`, file `latest.json` (kèm `sha256` chuẩn) và đồng bộ Google Drive.

---

## v2.0.0 — 2026-11-24
**File đóng gói:** `pisu-v2.0.0.exe` (~7.49 MB) · `zips/pisu-App-Windows-v2.0.0.zip`

- **Viết lại toàn bộ lõi ứng dụng sang Rust + Tauri v2 + Axum (kiến trúc native siêu nhẹ như Mochy Desktop):**
  - Loại bỏ hoàn toàn lớp nền nặng Python + FastAPI + Uvicorn + `.NET CLR` / `pywebview` và quá trình giải nén `%TEMP%\_MEI*` mỗi lần mở.
  - Dung lượng file chạy đơn giảm từ **51.2 MB** (`v1.5.0`) xuống chỉ còn **7.49 MB** (**nhỏ hơn ~6.8×**), nhúng trực tiếp toàn bộ giao diện vào RAM qua `rust-embed`.
  - Lõi tiến trình nền `pisu.exe` chỉ tiêu thụ **~7.3–7.6 MB Private RAM** (giảm **~18×** so với ~131 MB trước đây); tổng RAM riêng toàn app (kể cả WebView2) giảm **~111–135 MB** so với `v1.5.0`.
  - Thời gian khởi động lõi + API sẵn sàng chỉ **~77–134 ms** (thay vì ~2–3 giây giải nén).
- **Tối ưu tối đa tốc độ phát bài, tìm kiếm & chuyển bài tức thì:**
  - Tra cứu luồng nhạc trực tiếp qua InnerTube Rust thuần (ưu tiên `VISIONOS` + dự phòng `ANDROID_VR` / `ANDROID` / `IOS`, ép IPv4 + HTTP keep-alive + tự động retry & làm mới `visitorData` khi YouTube trả 403/tarpit).
  - Tốc độ phát bài mới đo thực tế: resolve **~124–161 ms** + TTFB **~20–87 ms** (~200 ms chạm-là-phát), tua Range chỉ **~11–37 ms**.
  - **Pre-buffer 256 KB đầu (~16 giây nhạc) vào RAM** cho bài kế tiếp qua `/api/prefetch` (giới hạn tối đa ≤ 2 MB RAM) giúp chuyển bài đã prefetch chỉ **~14–24 ms TTFB**.
  - Tìm kiếm cold **~395–686 ms** và lặp lại từ cache chỉ **~1–16 ms**; Trang chủ cache chỉ **1 ms**.
- **Thanh bên (Sidebar) kính mờ dạng Rail nổi thu gọn kiểu Mochy Desktop:**
  - Tái hiện thanh bên `52px` bo tròn kính mờ (`backdrop-filter: blur(28px)`), lược bỏ dòng chữ tên ứng dụng `pisu`, thay bằng cụm điều khiển góc trên trái cố định (icon logo + nút thu gọn/mở rộng thanh bên giữ nguyên vị trí khi đóng mở, hỗ trợ phím tắt `Ctrl+B` và lưu trạng thái tự động).
  - Danh sách Playlist hiển thị gọn gàng bằng ảnh bìa dạng avatar tròn kèm nút `+` tạo nhanh và chấm chỉ báo trạng thái DSP trên nút Cài đặt.
- **Loại bỏ Stage 3D Room & 8D Orbit — Nâng cấp bộ xử lý Dolby Atmos Spatial Audio kiểu Apple Music:**
  - Gỡ bỏ hoàn toàn Stage 3D Room, 8D Orbit, AudioWorklet và `stage_hrtf.bin` để loại bỏ hoàn toàn tải khởi tạo âm thanh và giảm tải CPU/RAM.
  - Bổ sung bộ xử lý **Dolby Atmos · Âm thanh không gian** thuần WebAudio (Ma trận Mid/Side mở rộng sân khấu, khóa giọng hát trung tâm `2.8 kHz`, Sub-Atmos trầm khóa mono `78 Hz`, tầng không gian `8.2 kHz` + phòng thu phản xạ sớm và True-Peak Limiter).
  - Giao diện tinh chỉnh kiểu Apple Music với 3 chế độ **Tự động / Luôn bật / Tắt**, 4 cấu hình nhanh (*Apple Spatial Chuẩn Studio*, *Sân khấu hòa nhạc*, *Rạp hát đắm chìm*, *Giọng hát nổi bật*), 4 thanh trượt chi tiết và huy hiệu `Dolby Atmos` tinh tế trên thanh phát nhạc lẫn trình phát toàn màn hình.
- **Giữ nguyên 100% Trình phát toàn màn hình đặc trưng của pisu & toàn bộ thư viện cũ:**
  - Duy trì nguyên vẹn `#fs-overlay` (Cover / Apple Music Motion HLS → Spotify Canvas → Ảnh tĩnh, nền Ambient đồng bộ video làm mờ sâu `blur(110px)`, nhấn giữ cover ~0.5s để chuyển nhanh *Tự động ↔ Chỉ Apple Music*, lời bài hát 60fps đồng bộ từng chữ, Danh sách chờ, chế độ tối giản chỉ hiện ảnh bìa).
  - Giữ nguyên Banner thẻ xếp lớp v1.4 + kệ Trang chủ kiểu Mochy, AutoMix DJ, chuẩn hóa âm lượng LUFS, đăng nhập Spotify **chỉ tải Spotify Canvas** (không tự động đồng bộ) và tương thích 100% tệp dữ liệu `%LOCALAPPDATA%\Pisu\data\mochy_data.json`.

---

## v1.5.0 — 2026-11-24
**File đóng gói:** `pisu-v1.5.0.exe` · `zips/pisu-App-Windows-v1.5.0.zip`

- **Giữ nguyên Banner thẻ xếp lớp đặc trưng từ v1.4 (`#home-trending-banner` / `.trending-deck`):**
  - Duy trì tiêu đề *Trang chủ* gọn gàng cùng nút **Làm mới đề xuất** và banner thẻ xếp lớp trượt mượt (`data-pos`, kéo/vuốt ngang, tự động chuyển thẻ sau 6.5s khi đang ở Trang chủ).
- **Bổ sung hệ thống kệ Trang chủ kiểu Mochy PC bên dưới banner:**
  - **Nghe gần đây (`#home-recent-section`):** Dải cuộn ngang mở đầu bằng ô *Bài hát yêu thích* nổi bật kèm nút *Phát tất cả*.
  - **Chọn nhanh (`Quick Picks`):** Bố cục lưới ngang 3 hàng cuộn theo trang (`.shelf-grid`) với nút *Phát tất cả*, sóng nhạc nhảy inline khi đang phát và thao tác Thích / Menu nhanh trên từng hàng.
  - **Nghe nhiều nhất (`Most Played Ranked`):** Ghi nhận số lượt nghe thực tế (`play_stats` trong lưu trữ nội bộ) để xếp hạng top bài hát bạn nghe nhiều nhất.
  - **Kệ nội dung phân loại kiểu Mochy:** Tự động hiển thị thẻ poster đứng `202×254` (`.collection-card`) cho Album/Playlist tuyển tập, thẻ `16:9` (`.video-card`) cho MV & Sân khấu nổi bật, thẻ tròn cho Nghệ sĩ gợi ý và hiệu ứng hiện dần theo thao tác cuộn.
- **Giữ nguyên toàn bộ tính năng cốt lõi:** AutoMix DJ, Phòng 3D HRTF, 8D Orbit, Chuỗi ưu tiên Cover động `Apple Music → Spotify Canvas → Ảnh tĩnh`, nhấn giữ cover toàn màn hình để chuyển chế độ nhanh, nền Ambient mờ mịn, và đăng nhập Spotify **chỉ tải Spotify Canvas** (tắt tự động đồng bộ).

---

## v1.4.3 — 2026-11-23
**File đóng gói:** `pisu-v1.4.3.exe` · `zips/pisu-App-Windows-v1.4.3.zip`

- **Chuyển đăng nhập Spotify sang chế độ "Chỉ tải Spotify Canvas" — Tắt hoàn toàn tự động đồng bộ:**
  - Sửa triệt để tình trạng app tự động đồng bộ toàn bộ bài hát và playlist/album từ tài khoản Spotify mỗi khi mở pisu hoặc vừa đăng nhập xong.
  - Tài khoản Spotify nay chỉ dùng duy nhất cho mục đích xác thực để tải ảnh bìa động **Spotify Canvas** (kèm tự làm mới phiên ngầm khi token gần hết hạn), giữ nguyên 100% thư viện *Bài hát yêu thích* và *Playlist* cá nhân trên pisu theo ý bạn (vẫn giữ mục *Nhập nhanh bằng Link / CSV* thủ công nếu bạn muốn tự thêm một playlist cụ thể).
- **Hợp nhất một phiên bản chuẩn duy nhất:** Loại bỏ bản thử nghiệm Lite.

---

## v1.4.2 — 2026-11-23
**File đóng gói:** `pisu-v1.4.2.exe` · `zips/pisu-App-Windows-v1.4.2.zip`

- **Chuẩn hóa chuỗi ưu tiên Ảnh bìa động đúng `Apple Music → Spotify Canvas → Ảnh tĩnh`:**
  - Luôn ưu tiên đi tìm ảnh bìa động: kiểm tra **Apple Music Motion Artwork (HLS HD)** trước; nếu Apple Music không có sẽ tự chuyển thẳng sang **Spotify Canvas (`.cnvs.mp4`)**; nếu cả hai đều không có mới hiển thị **Ảnh tĩnh** (gỡ bỏ hoàn toàn nguồn Tidal thừa ở `v1.4.1`).
- **Sửa lỗi triệt để khiến Spotify Canvas không kích hoạt ở `v1.4.1`:**
  - Chuyển tìm kiếm track sang **Spotify Pathfinder `searchTracks`** chạy trực tiếp bằng `Bearer token` (không bị kẹt `HTTP 429` từ REST `/v1/search` và không cần `Client-Token`), duyệt qua tối đa 3 phiên bản khớp (Single / Album edition) qua cả Pathfinder GraphQL `canvas` lẫn batch Protobuf `canvaz-cache/v0/canvases`, chuẩn hóa dấu nháy cong (`’`/`‘`) để khớp chính xác cả nhạc Việt lẫn quốc tế.
- **Tự động làm mới phiên Spotify ngầm (Silent Auto-Refresh):**
  - Tự động gia hạn `accessToken` ngầm qua cookie WebView2 đã lưu khi token gần hết hạn (`> 50 phút`) hoặc hết hạn (`HTTP 401`), đảm bảo Spotify Canvas hoạt động liên tục nhiều giờ / qua ngày mà không cần đăng nhập lại; đồng thời cập nhật ngay bìa bài đang phát khi vừa kết nối tài khoản Spotify.
- **Đồng bộ nền Ambient trực tiếp theo Canvas động đang phát & làm mờ mịn tối đa:**
  - Nền toàn màn hình (`#fs-ambient-canvas`) và ánh sáng phát trên thanh phát nhạc tự động hòa màu theo từng khung hình thực tế của video **Apple Music Motion** / **Spotify Canvas** (làm mờ sâu `blur(110px)` kết hợp quầng sáng `blur(78px)` để chỉ giữ lại các mảng màu chuyển động êm dịu, không bị rối mắt).
- **Tùy chọn "Chỉ Apple Music Canvas" & Nhấn giữ ảnh bìa toàn màn hình:**
  - Bổ sung chế độ **Chỉ Apple Music Canvas** trong *Cài đặt → Cover động & Giao diện* (chỉ dùng Apple Music Motion → Ảnh tĩnh, bỏ qua Spotify Canvas nếu bạn thích nền tối giản hơn).
  - Ở chế độ phát toàn màn hình, chỉ cần **nhấn giữ ảnh bìa ở giữa (~0.5 giây)** để chuyển nhanh qua lại giữa **Tự động (Apple Music → Spotify)** và **Chỉ Apple Music Canvas**.

---

## v1.4.1 — 2026-11-22
**File đóng gói:** `pisu-v1.4.1.exe` · `zips/pisu-App-Windows-v1.4.1.zip`

- **Mở rộng chuỗi nguồn Cover động đa nền tảng (`Apple Music → Spotify → Tidal → Ảnh tĩnh`):**
  1. **Apple Music Motion Artwork (HLS HD):** Cải thiện tra cứu qua cả storefront `US` và `VN`, tự giữ mã `ISRC` cho các nguồn dự phòng kế tiếp và bổ sung nguồn phụ `artwork.boidu.dev` (khớp nghiêm ngặt tên bài + nghệ sĩ).
  2. **Spotify Canvas (`.cnvs.mp4`):** Tự động sử dụng phiên đăng nhập Spotify có sẵn trong *Cài đặt → Đồng bộ & Tài khoản* qua Pathfinder GraphQL `canvas` + fallback Protobuf `canvaz-cache/v0/canvases` (nếu chưa đăng nhập Spotify sẽ bỏ qua ngay trong `0 ms` sang Tidal).
  3. **Tidal Motion Cover (`1280×1280 MP4`):** Không cần đăng nhập! Tự động khớp chính xác 100% theo mã **ISRC** (lấy từ Apple Music hoặc Deezer Public API) gọi thẳng Tidal Catalog API để phát bìa động vuông `1280×1280` từ CDN `resources.tidal.com`.
  4. **Ảnh tĩnh (Static Fallback) & Chuyển nguồn dự phòng ngay khi phát:** Nâng cấp bộ phát cover động hỗ trợ cả **HLS (`.m3u8`)** và **MP4 trực tiếp** (giải mã phần cứng H.264 nhẹ GPU), giữ nguyên khóa chuẩn HD `≥ 720p` + watchdog `6.5s`; nếu luồng từ một nguồn bị mờ hoặc lỗi phát, trình phát tự động thử sang nguồn kế tiếp trong chuỗi trước khi hạ về ảnh bìa tĩnh sắc nét.
- **Hiển thị trực quan chuỗi ưu tiên nguồn Cover** ngay trong *Cài đặt → Cover động & Giao diện* (cho biết trạng thái từng nguồn và nút chuyển nhanh tới mục đăng nhập Spotify nếu chưa kết nối).

---

## v1.4.0 — 2026-11-22
**File đóng gói:** `pisu-v1.4.0.exe` · `zips/pisu-App-Windows-v1.4.0.zip`

- **AutoMix (Phong cách Apple Music — Smart Beat-Match & Harmonic Phrase Mixing):**
  - Bổ sung chế độ nổi bật **`AutoMix (Apple Music)`** ngay đầu mục *Cài đặt → Âm thanh & DSP → AutoMix & Crossmix DJ* (giữ nguyên toàn bộ 9 chế độ Crossmix cổ điển).
  - **Bộ phân tích nhạc tính thời gian thực bằng WebAudio DSP** (`frontend/js/automix-analyzer.js`, không tăng dung lượng `.exe`):
    - Tách 3 dải tần (Kick `20–160 Hz`, Mid/Vocal `160–3000 Hz`, High) để đo **BPM chính xác (~±0.2 BPM)** kèm độ tin cậy nhịp (`beatConfidence`).
    - Khóa riêng pha nhịp (Beatgrid) & phách 1 ô nhịp (**Downbeat**) cho đoạn **Outro** bài đang phát và đoạn **Intro** bài kế tiếp.
    - **Điểm vào/ra thông minh (Smart Cue-Out & Cue-In):** Tự cắt bỏ khoảng lặng cuối bài A, chọn phách 1 ở vùng outro/hết lời để bắt đầu chuyển; tự bỏ qua khoảng lặng hoặc intro quá dài của bài B và pre-seek sẵn trên deck chờ cho độ trễ `0 ms`.
    - **Phân tích hòa âm 12 bán âm (Chroma + Vòng Camelot Wheel):** Đánh giá độ hợp tông giữa outro bài A và intro bài B để chọn độ dài & kiểu trộn tối ưu.
  - **3 chiến lược chuyển bài tự động chuẩn DJ:**
    1. **Beat-Match + Tráo Bass đúng phách 1** (khi 2 bài rõ nhịp & lệch BPM `≤ 8.5%`, hỗ trợ cả **Half-Time / Double-Time** như `72 ↔ 144 BPM`): Khóa chặt 2 deck theo tỉ lệ tốc độ cố định (**Shared-Midpoint Tempo Ramp**, giữ nguyên cao độ giọng hát `preservesPitch = true`), sau khi chuyển xong tự trả tốc độ bài mới về `1.0×` êm ái trong `3.6s` không giật nhịp.
    2. **Tempo Echo Drop** (khi lệch BPM vừa `8.5–22%`): Đồng bộ thời gian trễ Echo đúng nốt móc đơn chấm dôi (`3/4 phách`) của bài A rồi rơi gọn vào điểm vào bài B.
    3. **Phrase Blend / Ambient Wash** (cho Ballad, Acoustic, hoặc lệch BPM lớn `> 22%`): Không ép nhịp gượng gạo, chuyển mượt theo câu nhạc sau khi cắt khoảng lặng.
  - **Hiển thị trực quan thời gian thực:** Bảng thông số *AutoMix Live Telemetry* (BPM, Key/Camelot, Cue-Out, Cue-In, chiến lược mix & độ hợp tông), nhãn chuyển bài gradient trên thanh phát nhạc và chỉ báo trên Danh sách chờ; nút **Thử Mix ngay** tự chờ đúng phách gần nhất để trình diễn AutoMix ngay lập tức.

---

## v1.3.0 — 2026-11-22
**File đóng gói:** `pisu-v1.3.0.exe` · `zips/pisu-App-Windows-v1.3.0.zip`

- **Kiểm tra dung lượng & Xóa Cache an toàn (Cài đặt → Dung lượng & Sao lưu):**
  - Hiển thị trực quan tổng dung lượng pisu đang chiếm trên ổ đĩa cùng thanh phân bổ 4 nhóm màu: **Dữ liệu cá nhân (Được bảo vệ)**, **Cache trình duyệt & Media (WebView2)**, **File tạm `%TEMP%` (`_MEI*`)**, và **Bộ nhớ đệm RAM** (kèm mức RAM tiến trình thực tế).
  - Nút **Xóa Cache & Giải phóng** dọn sạch cache HTTP/HLS cover động/GPU của Edge WebView2 (qua API chuẩn `CoreWebView2.Profile.ClearBrowsingDataAsync`), xóa các thư mục tạm `%TEMP%\_MEI*` bị sót từ các phiên tắt đột ngột cũ, và xả toàn bộ cache RAM ở cả Backend lẫn Frontend — **giữ nguyên 100% Bài hát yêu thích, Playlist, Lịch sử và Cài đặt cá nhân**.
  - **Tự động dọn file tạm `%TEMP%\_MEI*` rác mỗi lần khởi động**, ngăn tình trạng tích tụ hàng GB file giải nén tạm qua nhiều lần sử dụng.
- **Xuất / Nhập file sao lưu để chuyển máy (Backup & Transfer):**
  - Xuất toàn bộ **Bài hát yêu thích** và **Playlist** (tùy chọn kèm cài đặt âm thanh/DSP & giao diện) ra 1 file văn bản UTF-8 chuẩn **`.json`** hoặc **`.log`** dễ đọc và di chuyển (mở hộp thoại Save chuẩn của Windows).
  - Nhập lại file sao lưu (`.json` / `.log` / `.txt`) vào pisu trên máy mới với 2 chế độ: **Gộp dữ liệu (An toàn — mặc định)** tự động loại bỏ bài hát/playlist trùng lặp, hoặc **Thay thế toàn bộ** (có hộp thoại xác nhận) để đồng bộ nhanh trong vài giây.
- **Đổi tên thương hiệu từ `"Pisu"` thành `"pisu"`:** Cập nhật đồng bộ toàn bộ giao diện, thanh tiêu đề cửa sổ, khay hệ thống Windows, tên file đóng gói `pisu-v1.3.0.exe` và giữ nguyên đường dẫn dữ liệu `%LOCALAPPDATA%\Pisu\data` để kế thừa 100% thư viện cũ không gián đoạn.

---

## v1.2.3 — 2026-11-22
**File đóng gói:** `Pisu-v1.2.3.exe` · `zips/Pisu-App-Windows-v1.2.3.zip`

- **Tinh gọn cây điều hướng (Breadcrumb) chuẩn ứng dụng desktop:**
  - Thay chữ *"Trang chủ"* lặp lại ở gốc bằng **icon Home (`🏠`)** gọn gàng (bấm vào hoặc quay lại bước cuối cùng sẽ về Trang chủ).
  - **Tự động reset cây điều hướng** khi bấm vào các mục chính ở thanh bên (*Trang chủ, Tìm kiếm, Bài hát yêu thích, Playlist cá nhân, Cài đặt*): ví dụ đang ở *Bài hát yêu thích › Album* rồi bấm lại *Bài hát yêu thích* sẽ thu gọn sạch về `🏠 › Bài hát yêu thích` (khôi phục đúng vị trí cuộn, không bị lặp 2 mục *Bài hát yêu thích*).
  - Tự chống vòng lặp khi nhảy qua lại cùng Nghệ sĩ / Album và rút gọn nhánh quá sâu bằng dấu `…` để thanh điều hướng luôn ngắn gọn, sạch mắt.
- **Đổi font chữ thương hiệu "Pisu" sang Climate Crisis (`YEAR@1979`):** Áp dụng đúng font **Climate Crisis (YEAR@1979)** (tải kèm cả Google Fonts và bản `climate-crisis-1979.woff2` nhúng nội bộ cho tốc độ `0 ms` khi offline), căn giữa ngang hàng cùng logo `50×50 px` và lấp gọn thanh bên.

---

## v1.2.2 — 2026-11-22
**File đóng gói:** `Pisu-v1.2.2.exe` · `zips/Pisu-App-Windows-v1.2.2.zip`

- **Lịch sử điều hướng nhiều bước & Khôi phục chính xác vị trí cuộn trang:**
  - Bổ sung thanh điều hướng cố định (sticky) phía trên nội dung chính gồm nút **Quay lại (`<`)**, **Tiến tới (`>`)** và chuỗi **Breadcrumb** có thể bấm trực tiếp quay về từng bước trước.
  - Ghi nhớ chính xác vị trí cuộn (`scrollTop`) và kiểu sắp xếp của mọi trang (*Trang chủ, Tìm kiếm, Bài hát yêu thích, Playlist cá nhân, Nghệ sĩ, Album, Cài đặt*): ví dụ đang lướt giữa danh sách *Bài hát yêu thích* → vào *Nghệ sĩ* → vào *Album* → bấm **Quay lại** sẽ trả về đúng từng trang và đúng vị trí bài đang lướt trước đó.
  - Hỗ trợ phím tắt **`Alt + ←` / `Alt + →`** và **nút hông Back / Forward của chuột** (Mouse 4 / Mouse 5).
  - Hiệu ứng trượt chuyển trang theo hướng (`Forward` / `Back`) mượt mà, kể cả khi chuyển liên tiếp giữa Nghệ sĩ và Album.
- **Sửa lỗi nhỏ hiển thị nút Playlist đã lưu:** Ẩn nút "Đồng bộ lại" không cần thiết trên các Album được lưu thành Playlist nội bộ và hiển thị nhãn *"Album đã lưu"* + highlight playlist đang mở trên thanh bên.

---

## v1.2.1 — 2026-11-21
**File đóng gói:** `Pisu-v1.2.1.exe` · `zips/Pisu-App-Windows-v1.2.1.zip`

- **Tùy chọn hành vi nút đóng `X` trong Cài đặt:** Trong *Cài đặt → Cover động & Giao diện*, người dùng có thể chọn giữa **Thu gọn chạy ngầm (Khay hệ thống)** hoặc **Thoát hoàn toàn ngay lập tức** khi bấm nút `X`.
- **Sửa lỗi Album hiển thị MV thay vì nhạc chuẩn phòng thu:** `get_collection` cho Album (`MPRE...`) nay sử dụng `audioPlaylistId` (`OLAK5uy_...`) giống cơ chế YouTube Music Audio Mode / Mochy Music để lấy 100% track chuẩn `MUSIC_VIDEO_TYPE_ATV` — phát đúng bản phòng thu, không dính đoạn intro MV và đồng bộ khớp 100% Words Sync Lyrics.
- **Ưu tiên Cover động chất lượng cao (≥ 720p H.264):** Khóa đích danh luồng Apple Music Motion sắc nét `720p–1080p` chuẩn H.264 (tránh tụt về `360p` mờ và tránh 4K HEVC gây nặng CPU); nếu không đạt chất lượng HD hoặc tải chậm quá 6.5 giây sẽ tự động giữ ảnh bìa tĩnh sắc nét.
- **Tối ưu chống giật Cover động khi chạy cùng Lyrics trên máy cấu hình thấp:** Giới hạn `will-change: transform` chỉ cho dòng lời đang hát (giảm từ ~500 GPU layers xuống ~8 layers), cô lập lớp vẽ video/lyrics bằng CSS `contain` + `translateZ(0)` và cache trạng thái từng từ để giảm ~90% thao tác DOM ở 60fps.

---

## v1.2.0 — 2026-11-21
**File đóng gói:** `Pisu-v1.2.0.exe` · `zips/Pisu-App-Windows-v1.2.0.zip`

- **Khay hệ thống Windows (System Tray):** Khi đóng cửa sổ (`X`), Pisu thu gọn xuống khay hệ thống (Icon Tray) thay vì chạy ngầm không kiểm soát; **click chuột trái** vào icon để mở lại ngay, **chuột phải** để chọn **Mở Pisu** hoặc **Thoát hoàn toàn Pisu** (tắt sạch 100%, không còn sót tiến trình trong Task Manager). Mở lại file `.exe` khi đang ẩn dưới tray cũng tự động đưa cửa sổ trở lại.
- **Phát triển chuyên sâu Nghệ sĩ & Album:**
  - Thêm nút **Lưu thành Playlist** ngay trong trang Album để lưu trọn album thành playlist cá nhân phát nhanh (chống tạo trùng, bấm lại mở thẳng playlist đã lưu).
  - Menu chuột phải (`•••`) bài hát hỗ trợ **Xem album** (và **Xem nghệ sĩ**), tự động tra cứu metadata nếu là bài cũ chưa lưu sẵn `albumId`.
  - Trong **Fullscreen Player**, tên **Nghệ sĩ** và tên **Album / Single** bên dưới tiêu đề đều có thể click trực tiếp để chuyển tới trang nghệ sĩ hoặc album tương ứng.
  - Bỏ chú thích tooltip thừa khi di chuột lên ảnh bìa toàn màn hình.
- **Tối ưu tốc độ Tìm kiếm, Trang Nghệ sĩ & Album:**
  - Chuyển `YTMusic` sang phiên kết nối IPv4 riêng từng luồng (`thread-local`), làm ấm socket sẵn lúc khởi động, giảm `search_all` từ 4 request xuống 2 request, giới hạn thời gian mở rộng playlist nghệ sĩ (`0.95s`), bổ sung bộ nhớ đệm RAM (TTL 5–10 phút) và tự tải trước khi di chuột lên thẻ Nghệ sĩ/Album.
  - Thực đo: Tìm kiếm giảm từ ~11.7s xuống ~1.8–2.2s (tìm lại `0 ms`), Mở album giảm từ lỗi timeout 5s xuống ~310 ms (mở lại `0 ms`).
- **Tối ưu nền Ambient Fullscreen:** Giữ 1 lớp ảnh bìa mờ tĩnh (0% chi phí blur mỗi khung hình) kết hợp 2 quầng sáng màu trôi mượt rõ nét hơn trên GPU, giảm tải GPU/RAM so với bản `v1.1.1`.

---

## v1.1.1 — 2026-11-21
**File đóng gói:** `Pisu-v1.1.1.exe` · `zips/Pisu-App-Windows-v1.1.1.zip`

- **Tinh gọn thanh chế độ Fullscreen (chuẩn Apple Music):** Bỏ nút thừa *Chỉ bìa*, chỉ giữ 2 nút gọn gàng **Lời bài hát** và **Danh sách chờ**.
- **Nhấn trực tiếp vào ảnh bìa để ẩn khung phụ:** Khi đang mở *Lời bài hát* hoặc *Danh sách chờ* ở toàn màn hình, chỉ cần click trực tiếp vào ảnh bìa album (hoặc nhấn lại nút đang bật) để chuyển mượt ra giao diện chỉ bìa ở chính giữa màn hình.

---

## v1.1.0 — 2026-11-21
**File đóng gói:** `Pisu-v1.1.0.exe` · `zips/Pisu-App-Windows-v1.1.0.zip`

- **1 Icon duy nhất trên Taskbar khi ghim:** Loại bỏ ghi đè `AppUserModelID` ở bản đóng gói `.exe` để Windows Taskbar tự gom cửa sổ đang chạy trực tiếp vào đúng icon `Pisu-v1.1.0.exe` đã ghim, không còn sinh thêm icon thứ 2.
- **Chống mở trùng 2 cửa sổ (Single-Instance Lock):** Khóa bằng Win32 Named Mutex (`Local\Pisu_Music_SingleInstance_Mutex_v1`); nếu Pisu đang chạy mà người dùng mở thêm lần nữa, ứng dụng tự khôi phục & đưa cửa sổ đang chạy lên phía trước rồi thoát tiến trình thừa ngay lập tức.
- **Nền Ambient động sống động trong Fullscreen Player:** Nâng cấp thuật toán trích xuất màu 4 góc ảnh bìa rõ nét hơn, kết hợp 2 lớp ảnh bìa làm mờ xoay chuyển ngược chiều + 4 quầng sáng màu động mượt mà kiểu Apple Music (tự tạm dừng GPU khi thoát toàn màn hình).
- **Chế độ Toàn màn hình Chỉ bìa (Cover-Only / Minimal):** Thêm nút **Chỉ bìa** (hoặc nhấn lại nút **Lời bài hát** / **Hàng đợi** đang chọn để tắt) giúp ẩn khung phải và đưa ảnh bìa + thanh điều khiển trượt mượt (GPU FLIP) ra chính giữa màn hình với ảnh bìa lớn hơn.

---

## v1.0.0 — 2026-11-21
**File đóng gói:** `Pisu-v1.0.0.exe` · `zips/Pisu-App-Windows-v1.0.0.zip` · `zips/Pisu-Web-v1.0.0.zip`

- **Chuẩn hóa âm lượng (Loudness Normalization):** Cân bằng độ lớn chuẩn ITU-R BS.1770 / EBU R128 (LUFS) cho từng deck độc lập + True-Peak Anti-Clip Limiter + dự phòng đo RMS vòng kín; 3 chế độ trong *Cài đặt → Âm thanh & DSP* (`-16 LUFS`, `-14 LUFS`, `-11 LUFS`) và nhãn thông số trực tiếp.
- **Hệ thống phiên bản & lưu trữ Release:** Hiển thị phiên bản trực tiếp trong *Cài đặt → Giới thiệu* và `/api/health`; tự động gắn số phiên bản vào tên file `.exe` / `.zip` và lưu giữ mọi bản `.exe` trong `releases/`.
- **Hàng đợi phát nhạc kiểu Apple Music:** Hỗ trợ *Phát tiếp theo (Play Next)*, *Thêm vào hàng đợi (Add to Queue)*, kéo thả sắp xếp, Shuffle thật trên hàng đợi & khôi phục thứ tự gốc, cùng **Tự động thêm nhạc đề xuất** khi chọn bài lẻ ngoài playlist.
- **Trải nghiệm âm thanh & DSP:** Dual-Deck Crossmix DJ, hiệu ứng Fade 1 giây mượt khi Pause/Resume và Quick Fade 0.45s khi chuyển bài thủ công, Stage 3D Room (MIT KEMAR HRTF), 8D Audio + Freeverb.
- **Giao diện & Ứng dụng Windows độc lập:** Đóng gói 1 file duy nhất (`--onefile`), hỗ trợ `F11` toàn màn hình, đóng cửa sổ tức thì, khóa kích thước tối thiểu `960×640` theo chuẩn Player + Lyrics full màn hình, Apple Music Motion Artwork, Words Sync Lyrics, đồng bộ Spotify chính thức.
- **Tác giả:** Tony Trần (mã nguồn mở GPL-3.0, ghi công đầy đủ dự án gốc Mochy Music).
