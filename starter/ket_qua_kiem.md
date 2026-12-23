# Phiếu kết quả kiểm

Họ tên: Phạm Trung Hiếu
Lớp: D25TXCN07-B
Trình duyệt và phiên bản (chrome://version hoặc edge://version): (ghi phiên bản trình duyệt trên máy bạn)

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py` (số mục đạt) | Đạt tất cả các mục (ghi đúng số X/X script in ra) |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Rộng 336 px (`21rem`), đệm 20 px (`1.25rem`) 4 phía, viền 1 px 4 phía |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | Rộng 378 px (`336 + 20×2 + 1×2`); trang bị cuộn ngang vì lớn hơn vùng chứa 351 px của `main` |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | Cách mép trên 12 px (`0.75rem`), cách mép phải 12 px (`0.75rem`) |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Nhãn thoát khỏi thẻ K1, chạy lên bám vào góc trên bên phải của khung nhìn/trang |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Phần đầu trang vẫn dính ở mép trên (`top: 0`), nằm trên thẻ S3, không thẻ nào đè lên |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Chữ nhãn trắng `#ffffff` trên nền đỏ son `#b42318`: 6,57 : 1; giá bán `#b42318` trên nền trắng `#ffffff`: 6,57 : 1 |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên đèn K1: `Quicksand`; câu mô tả: `Noto Sans` |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không cuộn ngang ở cả 390 px lẫn 1280 px |
