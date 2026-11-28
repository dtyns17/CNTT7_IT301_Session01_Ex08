# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---:|---:|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Với size = 3, 7 // 3 = 2. Công thức làm tròn lên: (n_orders + size - 1) // size (size > 0).

## 2. start của trang 1 và công thức đúng

Mã cũ tính start = 1 * 3 = 3. Đơn mới nhất nằm ở chỉ số 0 trong newest_first. Nếu dùng danh sách mới nhất trước, công thức đúng là start = (page - 1) * size.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

Trang 0 có start = 0 nên lấy ba đơn mới nhất. Cần trả về [] nếu page < 1 hoặc page > total_pages(len(orders), size).

## 4. Bộ nhớ phụ của orders[::-1]

Với 50.000 đơn, lát cắt tạo danh sách mới chứa 50.000 phần tử. Bộ nhớ phụ là O(n).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

Chỉ số bắt đầu trong orders là n - 1 - (page - 1) * size. Với n = 7, page = 2, size = 3, chỉ số bắt đầu là 3. Duyệt giảm dần tối đa size lượt, không vượt xuống dưới 0.

| Lượt | i | Đơn thêm vào kết quả |
|---|---:|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |

Mã cũ đảo toàn bộ n đơn rồi lấy trang. Mã mới chỉ đọc và lưu k đơn thuộc trang, với k <= min(n, size), nên thực tế tốn O(k) thời gian và bộ nhớ cho trang hợp lệ (O(1) nếu trang không tồn tại). Không tính danh sách đầu vào.
