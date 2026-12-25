# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản: Chromium (máy kiểm thử)

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Chưa chạy trình kiểm trực tuyến |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Chưa chạy trình kiểm trực tuyến |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ/dòng; 2 cột/dòng; không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu trắng. `.footer-col h2` có 1 lớp và 1 thẻ (độ ưu tiên 0-1-1), cao hơn `h1, h2, h3` có 1 thẻ (0-0-1), nên vẫn thắng dù đặt ở đầu tệp. |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu xanh mưa. `h2` và `h1, h2, h3` đều có 1 thẻ (0-0-1); khi bằng độ ưu tiên, quy tắc xuất hiện sau trong tệp CSS thắng. |

Kiểm tra giao diện bằng Chromium ở các chiều rộng:

| Chiều rộng | Thẻ sản phẩm | Cột chân trang | Cuộn ngang |
|---|---|---|---|
| 390px | 1 thẻ/dòng, rộng 342px | 2 cột/dòng, rộng 159px | Không |
| 768px | 2 thẻ/dòng, rộng 348px | 4 cột/1 hàng, rộng 162px | Không |
| 1280px | 4 thẻ/dòng, rộng 290px | 4 cột/1 hàng, rộng 290px | Không |
