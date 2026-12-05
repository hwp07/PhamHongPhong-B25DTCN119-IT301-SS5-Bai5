# Phân tích và thiết kế: lịch sử ví ZaloPay

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem số dư và khoản chi lớn nhất | Không có | `Số dư: <tiền> (tính bằng <đệ quy hoặc vòng lặp>, <n> giao dịch)` và `Khoản chi lớn nhất: <mã> <tiền>` (nếu `n <= 500` và có khoản `CHI`) | - Lịch sử > 500 giao dịch: dùng `vòng lặp`, không in dòng `Khoản chi lớn nhất`<br>- Không có khoản `CHI` hoặc lịch sử rỗng: không in dòng `Khoản chi lớn nhất` |
| 2. Nạp hoặc chi | `kind_text` (`str`), `amount_text` (`str`) | `Đã ghi <mã>. Số dư: <tiền>` | - Loại sai (khác `NAP`/`CHI`): `Lỗi: Loại phải là NAP hoặc CHI`<br>- Số tiền sai (`0`, âm, thập phân, rỗng, chữ): `Lỗi: Số tiền phải là số nguyên dương`<br>- Chi vượt số dư: `Lỗi: Số dư không đủ: còn <tiền>` (chi đúng bằng số dư thì hợp lệ) |
| 3. Nạp lịch sử dài (giả lập) | Không có | `Đã nạp lịch sử <tổng_số> giao dịch.` | - Nạp thêm 20.000 giao dịch vào cuối danh sách hiện tại |
| 4. Đo đệ quy và vòng lặp | Không có | Bảng `n \| đệ quy (ms) \| vòng lặp (ms)` với `n = 200, 400, 800` và dòng `Đệ quy với 5000 giao dịch: gặp RecursionError` | - Không có |
| 5. Thoát / Menu chính | `choice` (`str`) | `Đã đăng xuất ví. Tạm biệt!` và kết thúc chương trình | - Nhập sai ngoài `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `txs = make_txs()`.
2. Vào vòng lặp menu chính: gọi `show_menu()`, đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
3. Nếu `choice == "1"`: gọi `summary(txs)` để tính số dư qua `balance(txs)` (`net_rec` nếu `len(txs) <= 500`, ngược lại `net_loop`) và in `largest_spend(txs)` nếu `len(txs) <= 500` và có khoản chi.
4. Nếu `choice == "2"`: đọc loại giao dịch và số tiền; trong khối `try...except ValueError`, gọi `add_tx(txs, kind_text, amount_text)` rồi in mã giao dịch và số dư mới; nếu có `ValueError` thì in `Lỗi: <thông báo>` và giữ nguyên `txs`.
5. Nếu `choice == "3"`: gọi `txs.extend(make_big_txs(20000))` và in tổng số giao dịch hiện có.
6. Nếu `choice == "4"`: gọi `benchmark_menu()` in bảng thời gian đo với `SIZES = (200, 400, 800)` và kết quả `recursion_fails(5000)`.
7. Nếu `choice == "5"`: in `Đã đăng xuất ví. Tạm biệt!` và `break` khỏi vòng lặp.
8. Trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Call stack của net_rec

Hình call stack với 3 giao dịch:

```text
Đỉnh stack
+-----------------------------------+
| net_rec(txs, i=3) -> 0            |  (trường hợp cơ sở: i >= len(txs))
+-----------------------------------+
| net_rec(txs, i=2) -> delta_2 + 0  |
+-----------------------------------+
| net_rec(txs, i=1) -> delta_1 + .. |
+-----------------------------------+
| net_rec(txs, i=0) -> delta_0 + .. |
+-----------------------------------+
Đáy stack
```

Số khung cùng lúc với n giao dịch, bộ nhớ phụ: `n + 1` khung ngăn xếp (từ `i = 0` đến `i = n`), bộ nhớ phụ là `O(n)`.

sys.getrecursionlimit() trên máy của bạn: `1000` (với 5.000 giao dịch cần 5.001 khung, vượt quá giới hạn 1000 nên phát sinh `RecursionError`).

## 4. Đệ quy và vòng lặp

Phiên bản Python, máy đo: Python 3.10+ (thay lại thông số máy và 3 dòng số đo thực tế khi chạy chức năng 4 trên máy bạn)

| n | Đệ quy (ms) | Vòng lặp (ms) |
|---|---|---|
| 200 | 0.026 | 0.008 |
| 400 | 0.053 | 0.016 |
| 800 | 0.109 | 0.032 |

| Tiêu chí | Đệ quy | Vòng lặp |
|---|---|---|
| Thời gian | `O(n)`, chậm hơn do tốn chi phí gọi hàm và cấp phát khung stack | `O(n)`, nhanh hơn nhiều do thực thi trong một khung duy nhất |
| Bộ nhớ phụ | `O(n)` (lưu `n + 1` khung trên call stack) | `O(1)` (chỉ dùng biến cộng dồn) |
| An toàn với lịch sử dài | Không an toàn, gặp `RecursionError` khi `n >= sys.getrecursionlimit()` | An toàn, xử lý được hàng trăm nghìn giao dịch mà không tràn stack |

Vì sao không tăng giới hạn đệ quy: Tăng `sys.setrecursionlimit()` chỉ đẩy ngưỡng lỗi lên cao hơn chứ không giảm mức tiêu tốn bộ nhớ stack `O(n)`; khi lịch sử quá dài vẫn có thể gây tràn ngăn xếp mức hệ điều hành (crash tiến trình) thay vì xử lý an toàn bằng vòng lặp.