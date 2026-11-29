# Quản Lý Sửa Chữa (PWA)

App quản lý sửa chữa, công nợ, khách hàng, IMEI, bảo hành. Chạy trên trình duyệt (Safari/Chrome), cài được vào màn hình chính.

## Dùng trên iPhone
1. Mở link GitHub Pages bằng Safari.
2. Bấm Chia sẻ → Thêm vào màn hình chính.

## Tính năng
- Quản lý phiếu sửa chữa (CRUD), tìm kiếm/lọc.
- Trạng thái máy, giao máy + thanh toán → doanh thu/công nợ.
- Báo cáo, thống kê.
- Xuất/nhập Excel (.xlsx).
- Trợ lý AI (tùy chọn API key).
- Hoạt động offline (service worker).

## Cấu trúc
- `index.html` — app
- `xlsx.full.min.js` — thư viện Excel
- `manifest.json`, `sw.js`, `icon-*.png` — PWA
