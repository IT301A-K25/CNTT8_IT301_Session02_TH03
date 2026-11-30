# Phân tích và thiết kế: check-in Vietjet

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (3 cách xem) | `choice` (str: `"1"`, `"2"`, `"3"`), `k` (str -> int > 0 khi chọn `"2"` hoặc `"3"`) | Cách 1: in toàn bộ danh sách và `Tổng: <n> hành khách`. Cách 2/3: in `k` người đầu / `k` người cuối (nếu `k > n` thì in tất cả) | `k` không phải số nguyên dương: `Lỗi: Số hành khách phải là số nguyên dương`. Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 2 | `code_text` (str), `name` (str), `kg_text` (str -> int trong `[0, 40]`) | Chèn vào đúng vị trí tăng dần theo mã; in `Đã check-in <MÃ> ở vị trí <i>/<n>.` | Mã sai định dạng: `Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số`. Mã trùng: `Lỗi: Mã đặt chỗ <MÃ> đã check-in`. Tên trống: `Lỗi: Họ tên không được để trống`. Hành lý sai: `Lỗi: Hành lý phải là số nguyên từ 0 đến 40 kg` |
| 3 (2 cách tìm) | `choice` (str: `"1"` tuần tự, `"2"` dừng sớm), `code_text` (str) | Có: `<Cách tìm>: <MÃ> \| <Họ tên> \| <kg> kg (so sánh <c> mã).` Không có: `<Cách tìm>: không có <MÃ> (so sánh <c> mã).` | Menu phụ sai: `Lựa chọn không hợp lệ.` Mã sai định dạng: `Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số` |
| 4 | Không có | `Tổng hành lý: <tổng> kg. Vượt 20 kg: <số người> hành khách.` | Không có (danh sách rỗng vẫn trả về `0 kg` và `0 hành khách`) |
| Menu chính, menu phụ | `choice` (str) | Thực hiện chức năng tương ứng; chọn `5` in `Đóng quầy check-in. Chúc chuyến bay tốt đẹp!` và thoát | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` Menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo `passengers = make_passengers()` (6 hành khách mẫu đã xếp tăng dần theo mã).
2. Lặp vô hạn (`while True`):
   - In menu chính (`show_menu()`).
   - Đọc lựa chọn `choice` từ người dùng.
   - Nếu `choice == "1"`: gọi `view_menu(passengers)`.
   - Nếu `choice == "2"`: gọi `checkin_menu(passengers)`.
   - Nếu `choice == "3"`: gọi `find_menu(passengers)`.
   - Nếu `choice == "4"`: gọi `baggage_stats(passengers)` và in tổng kg cùng số hành khách vượt 20 kg.
   - Nếu `choice == "5"`: in lời chào tạm biệt và `break` để kết thúc.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại đầu vòng lặp.
3. Mọi lỗi nhập liệu ở các chức năng đều được bắt bằng `try ... except ValueError`, in `Lỗi: ...` và không làm dừng chương trình hay thay đổi `passengers`.

## 3. Số lần so sánh của hai cách tìm

Với 6 hành khách mẫu: `AB123`, `BK207`, `CK310`, `DN452`, `HV518`, `QT609`.

| Mã | Tìm tuần tự | Tìm có dừng sớm |
|---|---|---|
| DN452 | 4 | 4 |
| CA000 | 6 | 3 |
| AA000 | 6 | 1 |
| ZZ999 | 6 | 6 |

Nhận xét và Big-O:
- **Khi nào dừng sớm có lợi**: Khi mã cần tìm **không có trong danh sách** và nhỏ hơn phần tử cuối cùng (như `AA000` chỉ tốn 1 lần so sánh thay vì 6, `CA000` tốn 3 thay vì 6). Trung bình giảm khoảng một nửa số phép so sánh khi không tìm thấy.
- **Khi nào không có lợi**: Khi mã **có trong danh sách** (cả hai đều dừng ngay khi gặp mã đó, ví dụ `DN452` đều tốn 4 lần) hoặc khi mã **lớn hơn mọi phần tử** (như `ZZ999` đều phải đi hết 6 phần tử).
- **Big-O xấu nhất**: Cả hai cách đều có độ phức tạp thời gian xấu nhất là **$O(n)$** (khi phần tử ở cuối danh sách hoặc lớn hơn mọi phần tử).

## 4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê

- **Chi phí check-in giữ thứ tự**:
  - Tìm vị trí chèn: duyệt từ đầu đến khi gặp mã lớn hơn hoặc bằng mã mới, tốn tối đa $n$ bước, trung bình $n/2$ bước $\rightarrow O(n)$.
  - Chèn vào `list` (`passengers.insert(idx, ...)`): Python phải dịch chuyển các phần tử từ `idx` đến cuối sang phải 1 ô, tốn $n - \text{idx}$ bước $\rightarrow O(n)$.
  - Tổng chi phí theo $n$: **$O(n)$** (kể cả khi chèn ở đầu danh sách, tuy tìm vị trí chỉ mất 1 bước nhưng dịch chuyển mất $n$ bước).
- **Bộ nhớ phụ của chức năng 4 (`baggage_stats`)**:
  - Chỉ dùng 2 biến đếm/tích lũy (`total_kg`, `over_limit`) và biến lặp `passenger`, không tạo bất kỳ `list` hay cấu trúc dữ liệu phụ nào tỷ lệ với $n$. Do đó bộ nhớ phụ là **$O(1)$**.
