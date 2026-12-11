# Khuakhua Financial Insights — Bản Tin Biến Động Tài Chính & Hoạch Định Dòng Tiền

Hệ thống Web App tích hợp cổng đăng bản tin phân tích tài chính Việt Nam & Thế giới, tự động vẽ biểu đồ trực quan, tạo liên kết chia sẻ công khai không cần đăng nhập và bảng điều khiển kiểm toán dòng tiền cá nhân.

- **Người viết phần mềm:** Khuakhua
- **Chuyên gia phụ trách & Liên hệ:** Trúc — Hotline / Zalo: `0911092727`

## Tính năng nổi bật (v3.1.0)
1. **Không cần Backend (Zero-Backend Architecture):** Chạy trực tiếp trên GitHub Pages, hỗ trợ hoạt động Offline qua Service Worker (`sw.js`) và cài đặt App lên màn hình chính điện thoại (`manifest.json`).
2. **Chia sẻ công khai 1 chạm (LZ-String URL State & Web Share API):** Toàn bộ nội dung bài viết, biểu đồ, 3 thẻ Highlight đầu trang và cảnh báo rủi ro được nén gọn vào đường dẫn chia sẻ. Bạn bè mở link trên Zalo/Telegram/Facebook là đọc được ngay mà không cần tạo tài khoản.
3. **Xuất Ảnh Chia Sẻ Nhanh (PNG):** Bấm 1 nút tải ngay thẻ ảnh bản tin kèm biểu đồ để gửi trực tiếp qua Zalo/mạng xã hội.
4. **Tự động vẽ biểu đồ đa dạng (Chart.js):** Hỗ trợ 3 dạng biểu đồ (`Cột`, `Đường xu hướng`, `Tỷ trọng tròn`).
5. **Tư duy phản biện đa chiều (Oxford Red-Team):** Tích hợp khung cảnh báo rủi ro và điểm mù thị trường đi kèm mỗi bản tin.
6. **Bảng Kiểm Toán Dòng Tiền & Thẻ Nợ Riêng Tư:** Dữ liệu cá nhân lưu cục bộ (`localStorage`), có nút Nhập thêm (+) / Bớt đi (-), tự động trích xuất số tiền từ tin nhắn SMS ngân hàng, nhật ký biến động và hoàn tác (Undo).

## Cấu trúc Thư mục
```text
khuakhua-financial-insights/
├── index.html                  # Mã nguồn ứng dụng hoàn chỉnh (v3.1.0)
├── manifest.json               # Cấu hình PWA cài đặt trên điện thoại
├── sw.js                       # Service Worker hỗ trợ chạy Offline
├── LICENSE                     # Giấy phép mã nguồn mở MIT
├── .gitignore                  # Bảo vệ file sao lưu JSON cá nhân
├── README.md                   # Tài liệu giới thiệu & hướng dẫn triển khai
└── docs/
    ├── kien-truc.md            # Tài liệu kiến trúc hệ thống & lịch sử cập nhật
    └── diagrams/
        └── luong-dang-bai.puml # Sơ đồ tuần tự PlantUML
```

## Hướng dẫn Triển khai trên GitHub Pages
1. Tải toàn bộ các file và thư mục bên trong `khuakhua-financial-insights/` lên nhánh `main` của Repository GitHub của bạn.
2. Vào **Settings -> Pages -> Build and deployment -> Source: Deploy from a branch -> Branch: `main` (`/root`) -> Save**.
3. Mở đường dẫn GitHub Pages được cấp, bấm **Cổng Chuyên gia** (mật khẩu mặc định khởi tạo: `121284`, có thể đổi mật khẩu mới ngay bên trong hệ thống).
