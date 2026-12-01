# Phân tích nhanh: nhật ký quẹt thẻ

## Input / Output và các ca dễ sai

| Chức năng | Input → output | Xử lý ca lỗi |
|---|---|---|
| Xem lượt mới nhất | `k` → tối đa `k` dòng `<i>. <HH:MM> | <mã thẻ>`, mới nhất trước. `k` lớn hơn nhật ký thì in hết. | `k` không phải số nguyên dương: `Lỗi: Số lượt phải là số nguyên dương`. |
| Ghi lượt | Mã thẻ, giờ `HH:MM` → thêm lượt ở cuối, in giờ và tổng số lượt. | Mã sai: `Lỗi: Mã thẻ phải gồm VT và 4 chữ số`. Giờ sai: `Lỗi: Giờ quẹt phải có dạng HH:MM từ 00:00 đến 23:59`. Giờ lùi: `Lỗi: Giờ quẹt không được sớm hơn lượt trước (<HH:MM>)`. Lỗi thì nhật ký giữ nguyên; giờ bằng lượt trước vẫn được. |
| Tra cứu thẻ | Mã thẻ → số lượt, không phân biệt chữ hoa/thường; không có thì kết quả 0. | Menu phụ sai: `Lựa chọn không hợp lệ.` |
| Giờ đông nhất | Không cần input → giờ có nhiều lượt nhất và số lượt; hòa thì lấy giờ sớm hơn. Nhật ký rỗng trả `(None, 0)`. | Dùng đúng 24 bộ đếm, không phình theo số lượt. |
| Benchmark | `n = 20.000, 40.000, 80.000` → thời gian trung bình (ms) và tỉ lệ so với cỡ trước. | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |
| Thoát | Chọn `5` → `Đã lưu nhật ký. Tạm biệt!` | — |

Giờ phải đúng dạng hai chữ số `HH:MM`: ` 08:05` hợp lệ; `7:05`, `24:00`, `08:60`, `08-30` thì không. `make_logs()` trả bản sao nên nhật ký của phiên không làm đổi dữ liệu mẫu.

## Luồng chương trình

Tạo nhật ký mẫu → lặp menu → xem, thêm, tra cứu hoặc đo theo lựa chọn. Khi thêm, kiểm tra mã và giờ, rồi mới kiểm tra giờ có bị lùi; chỉ ghi sau khi mọi thứ hợp lệ. Chọn `5` thì in lời chào và dừng, còn lựa chọn sai thì báo rồi quay lại menu.

## Big-O

Với `n` là số lượt trong nhật ký, `k` là số lượt cần xem:

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---:|---:|
| Xem `k` lượt | `O(min(n, k))` | `O(min(n, k))` |
| Ghi một lượt | `O(1)` trung bình (append amortized) | `O(1)` |
| Đếm lượt một thẻ | `O(n)` | `O(1)` |
| Tìm giờ đông nhất | `O(n)` | `O(1)` — cố định 24 bộ đếm |

## Đo thử trên máy

Python **3.13.13**, `timeit`, trung bình 10 lần gọi. Kết quả có thể lệch đôi chút tùy máy.

| n | Đếm thẻ (ms) | Giờ đông nhất (ms) |
|---:|---:|---:|
| 20.000 | 0.78 | 0.90 |
| 40.000 | 1.46 (x1.9) | 1.72 (x1.9) |
| 80.000 | 2.75 (x1.9) | 3.36 (x1.9) |

N tăng gấp đôi thì thời gian gần gấp đôi, khá khớp với `O(n)`. Không nên kết luận chỉ từ một lượt đo: tải máy và sai số có thể làm lệch kết quả. Đo lặp ở vài kích thước cho thấy xu hướng rõ hơn, dù benchmark trên máy thật vẫn là quan trọng nhất.
