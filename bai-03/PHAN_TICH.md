# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem đơn) | Không cần nhập thêm | Từng dòng `<i>. <mã> \| <trạng thái> \| <tiền>`, cuối cùng `Tổng: <n> đơn` (giữ đúng thứ tự hiện tại trong list). | Danh sách rỗng: `Chưa có đơn nào.` |
| 2 (Nhận đơn) | `code` (`str`), `amount_text` (`str`) | Thêm `[MÃ, "MOI", số_tiền]` vào cuối list và in `Đã nhận <MÃ> (<tiền>).` (chuẩn hóa chữ hoa/khoảng trắng). | Mã sai dạng (`PC12`, thiếu/thừa số): `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`. Số tiền `<= 0`, chữ hoặc rỗng: `Lỗi: Số tiền phải là số nguyên dương`. Danh sách giữ nguyên khi lỗi. |
| 3 (Hủy đơn) | `code` (`str`) | Chuyển mọi đơn có mã đó đang `"MOI"` sang `"HUY"` và in `Đã hủy <k> đơn.` | Mã không có trong sổ hoặc các đơn của mã đó đều đã `"HUY"`: `Lỗi: Không có đơn <MÃ> đang chờ`. |
| 4 (Dọn danh sách) | `sub_choice` (`str`: `"1"`, `"2"`, `"3"`) | `1`: `Đã bỏ <k> đơn hủy. Còn <n> đơn.` `2`: `Đã gộp <k> đơn trùng. Còn <n> đơn.` `3`: `Đã đảo thứ tự danh sách.` | Chỉ gộp đơn trùng **liền nhau** (`A, B, A` giữ nguyên `0` gộp). Danh sách rỗng hoặc `1` đơn không lỗi (đảo `1` đơn giữ nguyên). `200.000` đơn bỏ `100.000` đơn hủy trong `O(n)` (< 2 giây). Sai menu phụ: `Lựa chọn không hợp lệ.` |
| Menu chính, Thoát | `choice` (`str`) | `1`–`4` thực hiện chức năng tương ứng; `5` in `Đã chốt danh sách đơn. Tạm biệt!` và thoát. | Ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` Không dừng chương trình vì dữ liệu sai. |

## 2. Luồng chương trình

1. Khởi tạo `orders = make_orders()` (bản sao 9 đơn mẫu có 2 đơn `"HUY"` và các đơn `PC1003`, `PC1005` trùng liền nhau).
2. Vòng lặp chính trong `main()`:
   - Gọi `show_menu()` và đọc `choice`.
   - `1` -> `show_orders(orders)`: rỗng báo `Chưa có đơn nào.`, ngược lại in từng đơn + dòng tổng.
   - `2` -> đọc mã, số tiền, gọi `add_order(orders, code, amount_text)` trong `try/except ValueError`.
   - `3` -> đọc mã, gọi `cancel_order(orders, code)` trong `try/except ValueError`.
   - `4` -> `clean_menu(orders)`: in menu phụ, gọi `drop_cancelled`, `merge_duplicates`, hoặc `reverse_in_place` (đều sửa tại chỗ trong 1 lượt).
   - `5` -> in lời chào và `break`.
   - Khác `1..5` -> báo nhập lại từ `1` đến `5`.

Mã giả hai thao tác hai con trỏ lõi:

```text
hàm drop_cancelled(orders):
    write = 0
    for read từ 0 đến len(orders) - 1:
        if orders[read][1] != "HUY":
            if write != read: orders[write] = orders[read]
            write += 1
    cắt đuôi del orders[write:] một lần
    return len_ban_đầu - write

hàm merge_duplicates(orders):
    if len(orders) <= 1: return 0
    write = 1
    for read từ 1 đến len(orders) - 1:
        if orders[read][0] != orders[write - 1][0]:
            if write != read: orders[write] = orders[read]
            write += 1
    cắt đuôi del orders[write:] một lần
    return len_ban_đầu - write
```

## 3. Chạy tay compact

Chạy tay `compact` trên 9 đơn mẫu `[PC1001(MOI), PC1002(HUY), PC1003(MOI), PC1003(MOI), PC1004(HUY), PC1005(MOI), PC1005(MOI), PC1005(MOI), PC1006(MOI)]` (đổi chỗ tại chỗ khi `orders[read]` là `"MOI"` và `write != read`, mỗi lần đổi chỗ tính 2 lần gán):

| Chỉ số đọc (`read`) | Chỉ số ghi (`write` sau bước) | Danh sách mã sau bước | Số lần gán cộng dồn |
|---:|---:|---|---:|
| 0 | 1 | `['PC1001', 'PC1002', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | 0 |
| 1 | 1 | `['PC1001', 'PC1002', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | 0 |
| 2 | 2 | `['PC1001', 'PC1003', 'PC1002', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | 2 |
| 3 | 3 | `['PC1001', 'PC1003', 'PC1003', 'PC1002', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | 4 |
| 4 | 3 | `['PC1001', 'PC1003', 'PC1003', 'PC1002', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | 4 |
| 5 | 4 | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1004', 'PC1002', 'PC1005', 'PC1005', 'PC1006']` | 6 |
| 6 | 5 | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1002', 'PC1004', 'PC1005', 'PC1006']` | 8 |
| 7 | 6 | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1004', 'PC1002', 'PC1006']` | 10 |
| 8 | 7 | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1006', 'PC1002', 'PC1004']` | 12 |

Kết quả trả về `(7, 12)`: 7 đơn `"MOI"` đứng đầu đúng nguyên thứ tự nhận, 2 đơn `"HUY"` (`PC1004`, `PC1002`) nằm gọn ở cuối.

## 4. remove trong vòng lặp và dồn tại chỗ

Giả sử có `n = 200.000` đơn với `k = 100.000` đơn `"HUY"` xen kẽ (`1` đơn giữ, `1` đơn hủy):

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| `remove` trong vòng lặp | Mỗi lần xóa ở giữa/đầu phải dồn toàn bộ phần sau sang trái; tổng cộng cỡ `k * (n - k) / 2` (~5 tỷ lượt dịch với `n = 200.000`, `k = 100.000`), ngoài ra còn mất thêm bước tìm kiếm và dễ nhảy cóc bỏ sót phần tử. | `O(n²)` |
| Dồn tại chỗ (hai con trỏ) | Mỗi phần tử hợp lệ được ghi thẳng tới vị trí cuối cùng tối đa **1 lần** (`<= n - k`, tức `<= 100.000` lần ghi). | `O(n)` |

**Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được?**
Vì các đơn cần giữ đều đã được dồn hết sang đoạn đầu `[0 .. k - 1]`. Phần cần cắt `[k .. n - 1]` nằm ngay ở **đuôi danh sách**, không có phần tử nào đứng sau nó phải dịch trái bù chỗ trống. Lệnh `del orders[k:]` chỉ giải phóng một lượt đoạn tham chiếu ở cuối trong tối đa `O(n - k)` bước (`<= O(n)`), giúp toàn bộ hàm `drop_cancelled` (và `merge_duplicates`) giữ trọn độ phức tạp tuyến tính `O(n)` và `O(1)` bộ nhớ phụ.
