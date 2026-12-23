# PHÂN TÍCH VÀ THIẾT KẾ: SỔ TÀI XẾ

## 1. Input / Output

| Hàm / phương thức | Đầu vào | Kết quả trả về |
|---|---|---|
| `is_valid_code` | `code`: chuỗi đã chuẩn hóa | `True` nếu mã có dạng TX và 4 hoặc 5 chữ số, ngược lại `False`. |
| `register` | `code`: chuỗi, `name`: chuỗi | Thành công: thông báo đăng ký. Mã sai: thông báo mã không hợp lệ. Mã trùng: thông báo mã đã tồn tại. |
| `set_status` | `code`: chuỗi, `status`: chuỗi | Thành công: thông báo mã và trạng thái. Trạng thái sai: thông báo trạng thái không hợp lệ. Không có tài xế: thông báo không tìm thấy. |
| `lookup` | `code`: chuỗi | Thành công: mã, tên và trạng thái. Không tìm thấy: thông báo không có tài xế. |
| `count_available` | Không có | Trả về số nguyên là số tài xế đang sẵn sàng. |

Các mã đều được chuẩn hóa bằng `normalize()` trước khi kiểm tra hoặc tra cứu.

## 2. Chạy tay set_status của kịch bản

Ban đầu:
- TX1001: Nghỉ
- TX1002: Nghỉ
- Bộ đếm: 0

| Lệnh | Trạng thái TX1001 | Trạng thái TX1002 | Bộ đếm |
|---|---|---|---|
| TX1001 → Sẵn sàng | Sẵn sàng | Nghỉ | 1 |
| TX1002 → Sẵn sàng | Sẵn sàng | Sẵn sàng | 2 |
| TX1002 → Đang chở khách | Sẵn sàng | Đang chở khách | 1 |
| TX1001 → Sẵn sàng | Sẵn sàng | Đang chở khách | 1 |
| TX9999 → Nghỉ | Sẵn sàng | Đang chở khách | 1 |
| TX1001 → Bay | Sẵn sàng | Đang chở khách | 1 |

Hai lệnh cuối bị từ chối nên không làm thay đổi trạng thái và bộ đếm.

## 3. Giá trị lưu trong HashTable

Mỗi mã tài xế được lưu cùng một danh sách gồm tên và trạng thái:

`code → [name, status]`

Ví dụ sau khi đăng ký TX1001 và TX1002:

| Key | Value |
|---|---|
| TX1001 | ["Nguyễn Văn An", "Nghỉ"] |
| TX1002 | ["Trần Thị Bình", "Nghỉ"] |

Khi đổi trạng thái, chương trình cập nhật trực tiếp phần tử thứ hai của danh sách bằng `driver[1] = status`.

Nhờ đó không cần gọi `put()` lại để cập nhật dữ liệu.

## 4. Vì sao count_available là O(1)?

Chương trình sử dụng biến `_available_count` để lưu số tài xế đang sẵn sàng.

Khi một tài xế chuyển sang trạng thái Sẵn sàng thì tăng bộ đếm lên 1. Khi chuyển từ Sẵn sàng sang trạng thái khác thì giảm bộ đếm đi 1.

Nếu trạng thái không thay đổi thì không cập nhật bộ đếm.

Vì vậy `count_available()` chỉ cần trả về biến `_available_count`, không cần duyệt HashTable.

Nếu duyệt bảng có 100.000 tài xế, mỗi lần gọi cần kiểm tra tối đa 100.000 tài xế. Gọi 100.000 lần sẽ cần tối đa:

100.000 × 100.000 = 10.000.000.000 lượt kiểm tra.

## 5. Kiểm tra mã đã tồn tại

Trong `register()`, chương trình sử dụng:

`self._table.get(code)`

HashTable sử dụng hàm băm để xác định vị trí lưu mã, sau đó tìm trong bucket tương ứng.

Với hàm băm phân bố tốt và hệ số tải được kiểm soát, thao tác tìm kiếm có chi phí trung bình O(1).

Cần chuẩn hóa mã trước khi kiểm tra vì TX1001, tx1001 và " tx1001 " phải được xem là cùng một tài xế. Nếu không chuẩn hóa, một tài xế có thể bị đăng ký nhiều lần.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| register("TX1001", "An") | Đã đăng ký TX1001: An | Đã đăng ký TX1001: An |
| register(" tx1002 ", "Bình") | Đã đăng ký TX1002: Bình | Đã đăng ký TX1002: Bình |
| register("tx1001", "Cường") | Mã đã tồn tại: TX1001 | Mã đã tồn tại: TX1001 |
| register("TX12a4", "Dũng") | Mã không hợp lệ: TX12A4 | Mã không hợp lệ: TX12A4 |
| set_status("TX1001", "Sẵn sàng") hai lần | Bộ đếm vẫn bằng 1 | Bộ đếm vẫn bằng 1 |
| set_status("TX1001", "Bay") | Trạng thái không hợp lệ: Bay | Trạng thái không hợp lệ: Bay |
| set_status("TX9999", "Nghỉ") | Không có tài xế TX9999 | Không có tài xế TX9999 |
| 100.000 tài xế, gọi count_available 100.000 lần | Bộ đếm đúng, hoàn thành trong 3 giây | Chạy pytest để xác nhận |

## 7. Độ phức tạp

Gọi n là số tài xế trong HashTable.

| Hàm | Thời gian trung bình | Bộ nhớ phụ | Giải thích |
|---|---|---|---|
| `normalize` | O(k) | O(k) | Xử lý chuỗi mã có k ký tự. |
| `is_valid_code` | O(k) | O(1) | Kiểm tra độ dài, tiền tố và chữ số. |
| `register` | O(1) trung bình | O(1) | Kiểm tra mã bằng HashTable và thêm dữ liệu. |
| `set_status` | O(1) trung bình | O(1) | Tra cứu và cập nhật trực tiếp danh sách. |
| `lookup` | O(1) trung bình | O(1) | Tìm tài xế bằng HashTable. |
| `count_available` | O(1) | O(1) | Chỉ trả về biến đếm. |

Khi HashTable mở rộng, thao tác `put()` có thể mất O(n) do phải băm lại các phần tử. Tuy nhiên, chi phí đăng ký trung bình vẫn là O(1) nhờ cơ chế mở rộng bảng.

Bộ nhớ lưu trữ toàn bộ sổ tài xế là O(n). HashTable sử dụng thêm các bucket và mỗi tài xế có một danh sách thông tin riêng.