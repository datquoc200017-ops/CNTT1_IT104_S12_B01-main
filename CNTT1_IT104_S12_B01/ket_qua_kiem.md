# Phiếu kết quả đo trang cũ

Họ tên: Phạm Quốc Đạt
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): chrome://version

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) |Sau khi tạm ẩn dòng <meta name="viewport"> ở <head>, gõ innerWidth trong Console ở khung 390 px thường cho kết quả khoảng 980 px.|
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | Khối thò ra mép phải: .products, .product-grid, .product-card (nằm trong .page-layout) |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Nút "Thêm vào giỏ": khoảng 24–25 px (cỡ chữ 14 px + padding: 4px 8px |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | 390 và 390 innerWidth: 390px VM299:2 clientWidth: 390px VM299:3 scrollWidth: 390px  |
