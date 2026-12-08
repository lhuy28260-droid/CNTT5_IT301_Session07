# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem lộ trình) | Không cần nhập thêm | In nối chuỗi `<stt>. <tên> -> ...` (ví dụ `1. Kho Quận 1 -> 2. Chợ Bến Thành -> ...`). | Lộ trình rỗng: `Lộ trình trống.` |
| 2 (Chèn điểm dừng) | `pos` (`str` chuyển thành `int`), `name` (`str`) | Chèn `name.strip()` vào vị trí `pos` (`1..n+1`), in `Đã chèn vào vị trí <i> (dịch <k> điểm).` (chèn cuối dịch `0`, chèn đầu dịch `n`). | `pos` không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`. Ngoài `1..n+1`: `Lỗi: Vị trí phải từ 1 đến <n+1>`. Tên rỗng hoặc > 40 ký tự: `Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự`. Dữ liệu giữ nguyên khi lỗi. |
| 3 (Xóa điểm dừng) | `pos` (`str` chuyển thành `int`) | Xóa điểm ở `pos` (`1..n`), in `Đã xóa <tên> (dịch <k> điểm).` (xóa điểm cuối dịch `0`). | `pos` không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`. Lộ trình rỗng hoặc ngoài `1..n`: `Lỗi: Vị trí phải từ 1 đến <n>`. |
| 4 (Sắp lại lộ trình) | `sub_choice` (`str`: `"1"`, `"2"`); nếu `"2"` nhập thêm `k` (`str` -> `int`) | `1`: đảo ngược tại chỗ và in `Đã đảo ngược (<k> lần đổi chỗ).` `2`: xoay bắt đầu từ điểm `k` và in `Đã xoay (<số> lần đổi chỗ).` (`k = 1` giữ nguyên, `k = n` đưa điểm cuối lên đầu; xoay 200.000 điểm < 2s). | `k` không nguyên: `Lỗi: Vị trí phải là số nguyên`. `k` ngoài `1..n`: `Lỗi: Vị trí phải từ 1 đến <n>`. Menu phụ sai: `Lựa chọn không hợp lệ.` |
| Menu chính, Thoát | `choice` (`str`) | `1`–`4` chạy chức năng tương ứng; `5` in `Chúc tài xế giao hàng thuận lợi!` và thoát. | Ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` Không bị dừng do lỗi dữ liệu. |

## 2. Luồng chương trình

1. Khởi tạo `route = make_route()` (bản sao 5 điểm mẫu).
2. Vòng lặp chính trong `main()`:
   - Gọi `show_menu()` và đọc `choice`.
   - `1` -> `show_route(route)` in lộ trình nối bằng `" -> "` (hoặc `Lộ trình trống.`).
   - `2` -> đọc `pos` qua `read_pos`, đọc `name`, gọi `insert_stop(route, pos, name)` trong `try/except ValueError` (thêm 1 ô cuối `append(None)`, dịch từ cuối về `pos - 1`, gán `name`).
   - `3` -> đọc `pos` qua `read_pos`, gọi `remove_stop(route, pos)` trong `try/except ValueError` (dịch từ `pos` sang trái rồi bỏ ô cuối bằng `pop()`).
   - `4` -> `reorder_menu(route)`: `"1"` gọi `reverse_route(route)`; `"2"` đọc `k` và gọi `rotate_route(route, k)` (đảo 3 lần bằng `reverse_range`).
   - `5` -> in lời chào và `break`.
   - Khác `1..5` -> báo nhập số từ `1` đến `5`.

## 3. Số điểm phải dịch

Với lộ trình có `n` điểm dừng:

| Thao tác | Vị trí 1 | Giữa (vị trí `pos`) | Cuối | Big-O |
|---|---|---|---|---|
| Chèn (`insert_stop`) | `n` | `n - pos + 1` | `0` (tại `pos = n + 1`) | Xấu nhất `O(n)`, tốt nhất `O(1)` |
| Xóa (`remove_stop`) | `n - 1` | `n - pos` | `0` (tại `pos = n`) | Xấu nhất `O(n)`, tốt nhất `O(1)` |

## 4. Xoay bằng ba lần đảo

Chạy tay `rotate_route(route, 3)` trên 5 điểm mẫu `['Kho Quận 1', 'Chợ Bến Thành', 'Nhà thờ Đức Bà', 'Landmark 81', 'Thảo Điền']` (`split = k - 1 = 2`):

| Bước | Lộ trình sau bước | Số lần đổi chỗ |
|---|---|---|
| Ban đầu | `['Kho Quận 1', 'Chợ Bến Thành', 'Nhà thờ Đức Bà', 'Landmark 81', 'Thảo Điền']` | — |
| Đảo đoạn đầu (`0..1`) | `['Chợ Bến Thành', 'Kho Quận 1', 'Nhà thờ Đức Bà', 'Landmark 81', 'Thảo Điền']` | 1 |
| Đảo đoạn sau (`2..4`) | `['Chợ Bến Thành', 'Kho Quận 1', 'Thảo Điền', 'Landmark 81', 'Nhà thờ Đức Bà']` | 1 |
| Đảo cả list (`0..4`) | `['Nhà thờ Đức Bà', 'Landmark 81', 'Thảo Điền', 'Kho Quận 1', 'Chợ Bến Thành']` | 2 |

- **Vì sao ba lần đảo cho đúng kết quả?** Đặt đoạn trước điểm `k` là `A` và đoạn từ điểm `k` đến cuối là `B`, danh sách ban đầu có dạng `A · B`. Đảo riêng hai đoạn thu được `Aᴿ · Bᴿ`; sau đó đảo cả danh sách một lần nữa thu được `(Aᴿ · Bᴿ)ᴿ = (Bᴿ)ᴿ · (Aᴿ)ᴿ = B · A`. Hai đoạn đổi vị trí cho nhau nhưng thứ tự bên trong mỗi đoạn vẫn được giữ nguyên.
- **Số lần đổi chỗ theo `n`:** Tổng số lần đổi chỗ bằng `⌊(k - 1)/2⌋ + ⌊(n - k + 1)/2⌋ + ⌊n/2⌋` (xấp xỉ `n` lần đổi chỗ, ví dụ `n = 200.000, k = 100.001` là `200.000` lần; riêng `k = 1` trả về `0`). Thời gian chạy `O(n)`.
- **Bộ nhớ phụ so với cách cắt lát:** Cách ba lần đảo chỉ dùng các chỉ số `i, j` tại chỗ nên bộ nhớ phụ là **`O(1)`**; trong khi cách cắt lát (`route[k-1:] + route[:k-1]`) phải tạo các list mới chứa toàn bộ `n` tham chiếu, tốn **`O(n)`** bộ nhớ phụ.
