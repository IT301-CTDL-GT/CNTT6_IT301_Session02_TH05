# Phân tích nhật ký quẹt thẻ Viettel Tower

## Chương trình nhận gì và trả về gì?

Nhật ký được tạo từ `make_logs()`, gồm 8 lượt mẫu theo thứ tự thời gian. Hàm này trả về bản sao, nên những lượt thêm trong lúc chạy không làm thay đổi dữ liệu mẫu ban đầu.

| Chức năng | Input và kết quả |
|---|---|
| Xem lượt gần nhất | Nhập `k` là số nguyên dương. Chương trình in tối đa `k` lượt theo dạng `<i>. <HH:MM> | <mã thẻ>`, lượt mới nhất nằm trên cùng. Nếu `k` lớn hơn số lượt đang có thì in hết. |
| Ghi lượt mới | Nhập mã thẻ và giờ `HH:MM`. Khi hợp lệ, lượt được thêm vào cuối nhật ký và chương trình báo giờ cùng tổng số lượt. Mã được chuẩn hóa thành chữ hoa. |
| Đếm lượt theo thẻ | Nhập mã thẻ; kết quả không phân biệt chữ hoa/thường. Nếu chưa có lượt nào của thẻ đó, kết quả là 0. |
| Tìm giờ đông nhất | Không cần nhập thêm. Trả giờ có nhiều lượt nhất và số lượt; nếu hòa thì chọn giờ sớm hơn. Nhật ký rỗng trả `(None, 0)`. |
| Đo hiệu năng | Chạy hai phép tra cứu trên dữ liệu giả lập với `n = 20.000`, `40.000`, `80.000`; in thời gian trung bình và tỉ lệ so với cỡ trước. |
| Thoát | Chọn `5`; chương trình in `Đã lưu nhật ký. Tạm biệt!` rồi dừng. |

Một vài dữ liệu sai cần để ý:

- Giờ chỉ nhận đúng hai chữ số, dấu `:` rồi hai chữ số phút. Chẳng hạn `08:05` hợp lệ, còn `7:05`, `24:00`, `08:60`, `08-30` thì không. Khi sai, chương trình báo: `Lỗi: Giờ quẹt phải có dạng HH:MM từ 00:00 đến 23:59`.
- Mã thẻ phải gồm `VT` và bốn chữ số. Mã sai báo: `Lỗi: Mã thẻ phải gồm VT và 4 chữ số`.
- Giờ mới không được sớm hơn lượt cuối. Nếu vi phạm, thông báo kèm giờ của lượt trước; nếu nhập đúng giờ đó thì vẫn ghi được. Các lỗi khi thêm lượt không làm nhật ký bị thay đổi.
- `k` không phải số nguyên dương thì báo `Lỗi: Số lượt phải là số nguyên dương`. Chọn sai ở menu phụ báo `Lựa chọn không hợp lệ.`; ở menu chính báo `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`. Sau thông báo, chương trình vẫn tiếp tục chạy.

## Luồng xử lý

Đầu tiên, chương trình lấy bản sao nhật ký mẫu rồi lặp menu cho đến khi người dùng chọn thoát. Với thao tác ghi, mã thẻ và giờ được kiểm tra trước; giờ cũng được so với lượt cuối. Chỉ khi mọi điều kiện đều đúng thì lượt mới được thêm. Tra cứu giờ đông nhất dùng 24 bộ đếm cố định, còn chức năng đo tạo dữ liệu giả lập trước rồi mới tính thời gian tra cứu.

## Độ phức tạp

Gọi `n` là số lượt trong nhật ký, `k` là số lượt cần xem:

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---:|---:|
| Xem `k` lượt gần nhất | `O(min(n, k))` | `O(min(n, k))` |
| Ghi một lượt | `O(1)` trung bình; thêm vào cuối list là amortized `O(1)` | `O(1)` |
| Đếm lượt của một thẻ | `O(n)` | `O(1)` |
| Tìm giờ đông nhất | `O(n)` | `O(1)` — chỉ dùng 24 bộ đếm |

## Đo thử

Đo bằng `timeit` trên Python **3.13.13**, lấy trung bình 10 lần gọi cho mỗi kích thước. Đây là số đo trên máy hiện tại, nên máy khác có thể cho kết quả hơi khác.

| n | Đếm lượt một thẻ (ms) | Tìm giờ đông nhất (ms) |
|---:|---:|---:|
| 20.000 | 0.78 | 0.90 |
| 40.000 | 1.46 (x1.9) | 1.72 (x1.9) |
| 80.000 | 2.75 (x1.9) | 3.36 (x1.9) |

Khi số lượt tăng gấp đôi, thời gian cũng tăng gần gấp đôi. Kết quả này khá sát với độ phức tạp `O(n)` của cả hai phép tra cứu. Dù vậy, một lần đo riêng lẻ chưa nói lên nhiều điều: tải máy và các yếu tố khác có thể làm thời gian dao động. Vì vậy mình đo lặp, rồi so sánh ở ba kích thước; nếu cần quyết định nâng cấp máy chủ thì vẫn nên chạy benchmark trên máy chủ với dữ liệu và tải gần thực tế.
