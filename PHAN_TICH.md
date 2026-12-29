# Phân tích và thiết kế: tra bưu gửi VNPost

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem bưu gửi trong kho** | Không nhập thêm | Từng dòng `<vị trí>. <số hiệu>` bắt đầu từ `0` | Kho rỗng: không in dòng nào. |
| **2. Nhận bưu gửi** | `text: str` (số hiệu bất kỳ hoa/thường) | `Đã nhận <số hiệu> ở vị trí <i>` | • **Bẫy 2**: nhỏ hơn mọi mã chèn ở `0`, lớn hơn mọi mã chèn ở cuối.<br>• Sai định dạng: `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`.<br>• Trùng mã: `Lỗi: Số hiệu đã có: <số hiệu>`. |
| **3. Phát xong bưu gửi** | `text: str` | `Đã phát <số hiệu>` (xóa khỏi cả `codes` và `code_set`) | • **Bẫy 1, 2**: mã không có (kể cả nhỏ/lớn hơn mọi mã) không gây `IndexError`, báo `Lỗi: Không có số hiệu: <số hiệu>`.<br>• Sai định dạng: `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`. |
| **4. Kiểm tra hàng loạt** | `text: str` (nhiều mã cách nhau khoảng trắng / dấu phẩy) | `Có <k>/<n> số hiệu trong kho` và `Không có: <danh sách>` (nếu thiếu) | • **Bẫy 4**: rỗng hoặc chỉ có dấu phẩy/khoảng trắng báo `Lỗi: Chưa nhập số hiệu nào`.<br>• Chỉ 1 mã sai làm cả lượt báo `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`. |
| **5. Đo so sánh** | Không nhập thêm | Bảng `n \| list nhị phân (ms) \| set (ms) \| list (KB) \| set (KB)` cho `n = 100000, 200000, 400000` | Chạy với `queries = 20000`, hạt giống `20`. |
| **6. Thoát** | `choice = "6"` | `Kho còn <n> bưu gửi. Tạm biệt!` | Kết thúc vòng lặp. |
| **Chọn sai menu** | Ngoài `"1"`–`"6"` | *(Không hợp lệ)* | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

*(Ràng buộc xuyên suốt — **Bẫy 3**: sau mọi thao tác nhận, phát xong hoặc lỗi, `codes == sorted(code_set)` luôn được giữ nguyên.)*

## 2. Luồng chương trình

1. Khởi tạo `tracker = Tracker(make_codes())` chứa đồng thời `codes` (list tăng dần) và `code_set` (set).
2. Vòng lặp `while True`:
   - In menu chính, đọc `choice = input("Chọn chức năng (1-6): ").strip()`.
   - Bọc xử lý trong `try ... except ValueError as err:` (in `Lỗi: {err}`, không thoát chương trình):
     - `1`: duyệt `enumerate(tracker.codes)` in `<vị trí>. <số hiệu>`.
     - `2`: gọi `tracker.add(input(...))`, in `Đã nhận <số hiệu> ở vị trí <i>`.
     - `3`: gọi `tracker.deliver(input(...))`, in `Đã phát <số hiệu>`.
     - `4`: gọi `tracker.batch(input(...))`, in tổng `<k>/<n>` và danh sách thiếu (nếu có).
     - `5`: gọi `benchmark()` và in bảng số đo.
     - `6`: in `Kho còn <n> bưu gửi. Tạm biệt!` rồi `break`.
     - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`

## 3. `has_list` và `deliver`: giải thuật, chạy tay

### Giải thuật từng bước
- **`has_list(self, code)`**:
  1. Gọi `pos = bisect_left(self.codes, code)`.
  2. Trả `pos < len(self.codes) and self.codes[pos] == code`.
- **`deliver(self, text)`**:
  1. Chuẩn hóa và kiểm tra định dạng qua `code = check_code(text)`.
  2. Tìm `pos = bisect_left(self.codes, code)`.
  3. Nếu `pos >= len(self.codes)` hoặc `self.codes[pos] != code` → báo `ValueError(f"Không có số hiệu: {code}")`.
  4. Xóa đồng thời `self.codes.pop(pos)` và `self.code_set.remove(code)` rồi trả `code`.

### Chạy tay trên dữ liệu mẫu (8 phần tử, chỉ số 0–7)
`codes = ["EE100200301VN", "EE100200315VN", "EE100200342VN", "EE100200388VN", "EE100200410VN", "EE100200457VN", "EE100200493VN", "EE100200520VN"]`

- **Trường hợp 1 — Có trong kho (`EE100200301VN`)**:
  - `has_list`: `pos = bisect_left(codes, "EE100200301VN") = 0`. Vì `0 < 8` và `codes[0] == "EE100200301VN"` → trả `True`.
  - `deliver`: `check_code` hợp lệ → `pos = 0` khớp → `codes.pop(0)` và `code_set.remove("EE100200301VN")` → còn 7 phần tử, trả `"EE100200301VN"`.
- **Trường hợp 2 — Lớn hơn mọi số hiệu (`EE999999999VN`)**:
  - `has_list`: `pos = bisect_left(codes, "EE999999999VN") = 8`. Vì `8 < 8` là `False` (ngắt mạch trước khi truy cập `codes[8]`) → trả `False`, không lỗi chỉ số.
  - `deliver`: `pos = 8 >= len(codes)` → báo `ValueError("Không có số hiệu: EE999999999VN")`; cả `codes` và `code_set` giữ nguyên.

## 4. Số đo và Big-O

*(Bạn chạy chức năng `5` trên máy cá nhân, ghi phiên bản `python --version` và thay bảng số đo thực tế của máy bạn vào đây; bảng tham chiếu theo đề — Python 3.13.18):*

| n | list nhị phân (ms) | set (ms) | list (KB) | set (KB) |
|---:|---:|---:|---:|---:|
| 100000 | 13.3 | 3.3 | 782 | 4096 |
| 200000 | 18.8 | 3.9 | 1585 | 8192 |
| 400000 | 28.8 | 5.5 | 3215 | 16384 |

*(Lưu ý: `sys.getsizeof` đo kích thước khung chứa của list/set, chưa cộng dung lượng từng chuỗi con bên trong.)*

### Big-O so sánh

| Thao tác | `list` xếp sẵn + `bisect_left` | `set` |
|---|---|---|
| **Tra cứu** | $O(\log n)$ | $O(1)$ trung bình |
| **Nhận (`add`)** | $O(n)$ (tìm $O(\log n)$ + dịch phần tử khi `insert`) | $O(1)$ trung bình |
| **Phát xong (`deliver`)** | $O(n)$ (tìm $O(\log n)$ + dịch phần tử khi `pop`) | $O(1)$ trung bình |
| **Bộ nhớ khung chứa** | Thấp (~8 byte/con trỏ, sát `n`) | Cao (thường gấp ~4–5 lần list do bảng băm) |

## 5. Chọn list hay set

- **Khi nào nên chọn `list` xếp sẵn dù chậm hơn `set`:**
  - Cần **in danh sách theo thứ tự tăng dần** liên tục (chỉ cần duyệt thẳng $O(n)$, không phải gọi `sorted()`).
  - Cần **truy vấn theo khoảng / tìm số hiệu kế tiếp** (dùng `bisect_left` và cắt lát).
  - Bị **giới hạn bộ nhớ RAM** với lượng dữ liệu lớn.
- **Đề xuất cho bưu cục VNPost:** nếu nghiệp vụ chủ yếu là quét nhận, phát xong và tra cứu có/không tần suất cao cuối ca thì dùng **`set`** sẽ tối ưu tốc độ ($O(1)$); nếu hệ thống cần in bảng kê đã sắp xếp theo số hiệu hoặc lọc theo dải mã thì giữ **`list` xếp sẵn** (hoặc kết hợp cả hai khi RAM dư dả).