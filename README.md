# Tra cứu lịch khám bác sĩ (bản demo)

Trang tĩnh **một file** (`index.html`) giúp người bệnh xem lịch khám theo tuần: chọn ngày, lọc chuyên khoa, khu khám, buổi; tìm bác sĩ, phòng không cần gõ dấu; trợ lý gợi ý chuyên khoa theo triệu chứng; ngoài giờ tự hiện nút Cấp cứu; trang trí Giáng sinh tự bật theo mùa.

> **Đây là bản demo ẩn danh.** Tên đơn vị, logo, địa chỉ, số điện thoại, tên bác sĩ (BS Xxxx 01…), slogan đều là dữ liệu giả. Cấu trúc lịch giữ nguyên để minh hoạ.

| Điện thoại | Máy tính |
|---|---|
| <img src="anh/anh-demo-dien-thoai.png" width="300"> | <img src="anh/anh-demo-may-tinh.png" width="520"> |

## Chạy thử
Lần đầu mở trang sẽ hiện **popup video giới thiệu** (`video-gioi-thieu.mp4`); bấm “Vào tra lịch ngay”, dấu ×, phím Esc hoặc xem hết là vào trang. Xem lại bằng nút ở chân trang hoặc `?gioithieu=1`.

Mở `index.html` bằng trình duyệt. Thử giờ/ngày: `index.html?gio=17` (sau giờ khám), `index.html?ngay=2026-12-13&gio=9` (Chủ nhật), `?giangsinh=0` (tắt trang trí).

## Cấu trúc
- `cong-cu/parse.py`: đọc file Excel lịch tuần (openpyxl) ra `schedule.json`
- `cong-cu/chu-nhat.json`: lịch Chủ nhật nhập tay
- `cong-cu/template.html` + `cong-cu/build.py`: dựng lại `index.html`
- `SKILL-lich-kham-demo.md`: bảng tổng quan các mô hình đã tham khảo, nền tảng, quy tắc, bài học

Không dùng thư viện JS nào; kiểm thử bằng Playwright.
