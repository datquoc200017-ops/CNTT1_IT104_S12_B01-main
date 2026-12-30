# Phiếu kết quả đo trang cũ

Họ tên: Phạm Quốc Đạt
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): [Điền trình duyệt và phiên bản từ chrome://version hoặc edge://version]

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | `innerWidth` = `980` (`scrollWidth` = `980 px`). Em thấy do thiếu thẻ viewport nên trình duyệt dựng trang ở bề rộng mặc định 980 px rồi thu nhỏ lại còn khoảng 0,4 lần để vừa khung 390 px; không có thanh cuộn ngang nhưng chữ bị thu rất nhỏ (chữ menu 14 px chỉ còn khoảng 5,6 px), khó đọc. |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | `document.documentElement.scrollWidth` = `512` (`512 px`, lớn hơn 390 px nên xuất hiện thanh cuộn ngang). Em kiểm tra trong thẻ Elements thấy các khối thò ra mép phải 390 px gồm `.site-header`, `.page-layout`, khung lọc `.filter-panel` (cố định `flex: 0 0 240px`) kết hợp với vùng `.products` / `.product-grid` và các thẻ `.product-card` (`flex: 0 0 200px` không co lại). |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Em rê chuột trong thẻ Elements thấy nút "Thêm vào giỏ" (`.add-link`) chỉ cao `25 px` (nhỏ hơn mức vùng chạm tối thiểu 44 px), còn liên kết menu (`.main-nav a`) là phần tử nội tuyến cỡ chữ 14 px nên rất thấp và bị bẻ thành hai dòng, dễ bấm trượt trên điện thoại. |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | Ở khung 390 px, em đo lại được `innerWidth` = `390` và `document.documentElement.scrollWidth` = `390` (`390 px`). Mọi nội dung và hình ảnh đều xếp dọc gọn trong một cột, không có phần tử nào tràn mép phải và không còn thanh cuộn ngang. |
