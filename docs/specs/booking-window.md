# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ phòng họp trước quá xa (cả quý) rồi không sử dụng, làm các nhóm cần họp gần ngày không còn phòng trống.

## Phạm vi
- **Làm**:
  - Chỉ cho phép đặt phòng từ ngày hôm nay đến hết 14 ngày kể từ hôm nay (**tính cả** ngày thứ 14).
  - Từ chối đặt phòng cho ngày đã qua và ngày vượt quá 14 ngày ở **cả màn hình Đặt phòng lẫn máy chủ (`POST /api/bookings`)**.
  - Hiển thị lời báo lỗi ghi rõ **ngày xa nhất còn đặt được** khi người dùng chọn ngày quá xa.
  - Giữ nguyên toàn bộ các lịch đã đặt từ trước, kể cả khi ngày họp xa hơn 14 ngày kể từ hôm nay.
- **Không làm**:
  - Không làm màn quản trị (không có giao diện đổi số ngày giới hạn).
  - Không làm hạn mức số lịch theo từng người.
  - Không làm luồng duyệt ngoại lệ.

## Hành vi
1. **Khoảng ngày hợp lệ khi đặt mới (`POST /api/bookings`)**:
   - Ngày hôm nay (`today`, tức ngày +0) **đặt được**.
   - Các ngày từ hôm nay đến hết ngày thứ 14 kể từ hôm nay (`today <= date <= today + 14 ngày`, **tính cả** ngày thứ 14) **đặt được**.
   - Ngày đã qua (`date < today`) **bị từ chối**.
   - Ngày vượt quá 14 ngày (`date > today + 14 ngày`, tức từ ngày thứ 15 trở đi) **bị từ chối**.
2. **Kiểm tra hai lớp (máy chủ là chốt chặn bắt buộc)**:
   - Máy chủ (`POST /api/bookings`) bắt buộc kiểm tra giới hạn ngày trên dữ liệu `YYYY-MM-DD` trước khi lưu vào cơ sở dữ liệu; nếu vi phạm thì từ chối với mã `HTTP 400`, không tạo bản ghi mới và trả về thông báo lỗi tiếng Việt.
   - Màn Đặt phòng hiển thị nguyên văn lời báo lỗi trả về (và có thể gợi ý trước trên giao diện để cải thiện trải nghiệm), nhưng không thay thế kiểm tra ở máy chủ.
3. **Nội dung lời báo lỗi**:
   - Khi chọn ngày vượt quá 14 ngày: lời báo **phải ghi rõ ngày xa nhất còn đặt được** theo định dạng ngày hiển thị của hệ thống (`Thứ ..., DD/MM/YYYY`), ví dụ: `"Chỉ được đặt phòng tối đa trong 14 ngày tới (xa nhất đến Thứ Ba, 29/12/2026)."`
   - Khi chọn ngày đã qua: `"Không thể đặt phòng cho ngày đã qua."`
4. **Lịch đã đặt từ trước**:
   - Mọi lịch đã tồn tại trong cơ sở dữ liệu trước khi áp dụng quy tắc đều được **giữ nguyên**, kể cả khi ngày họp xa hơn 14 ngày kể từ hôm nay. Hệ thống không tự động hủy hay ẩn các lịch này.

## Trường hợp biên
- **Biên dưới (ngày hôm nay và hôm qua)**: Ngày hôm nay (`+0`) hợp lệ và đặt thành công; ngày hôm qua (`-1`) và mọi ngày trước đó đều bị từ chối ở cả giao diện lẫn máy chủ.
- **Biên trên (ngày thứ 14 và ngày thứ 15)**: Đúng ngày thứ 14 (`today + 14 ngày`) hợp lệ và đặt thành công; ngày thứ 15 (`today + 15 ngày`) trở đi bị từ chối ở cả giao diện lẫn máy chủ, kèm lời báo ghi rõ ngày xa nhất còn đặt được (`today + 14 ngày`).
- **Căn cứ múi giờ tính "hôm nay"** *(tự chốt)*: Máy chủ xác định "hôm nay" theo ngày địa phương của máy chủ (`Asia/Ho_Chi_Minh`, `UTC+7`) dưới dạng chuỗi `YYYY-MM-DD` để so sánh trực tiếp theo ngày lịch (không tính theo giờ lẻ `14 × 24h`), tránh lệch ngày do đồng hồ máy khách hoặc chênh lệch múi giờ UTC.
- **Giờ đã qua trong chính ngày hôm nay** *(tự chốt)*: Chỉ áp dụng giới hạn theo **ngày** (`date >= today`), không chặn theo giờ trong ngày hôm nay để giữ đúng phạm vi "Hôm nay đặt được" và không phát sinh quy tắc phụ ngoài phạm vi.
- **Đổi giờ một lịch đã có (`PATCH /api/bookings/:id/reschedule`)** *(tự chốt)*:
  - Nếu là lịch đã đặt từ trước có ngày ở tương lai (kể cả lịch cũ xa hơn 14 ngày): **cho phép đổi giờ** trên cùng ngày đó vì lịch cũ được giữ nguyên và thao tác đổi giờ không kéo dài thêm ngày đặt.
  - Nếu là lịch có ngày đã qua (`date < today`): **từ chối đổi giờ** (HTTP 400) vì cuộc họp đã kết thúc trong quá khứ.
- **Gọi trực tiếp API bỏ qua giao diện**: Mọi request gửi thẳng tới `POST /api/bookings` với ngày đã qua hoặc ngày thứ 15 trở đi vẫn bị máy chủ từ chối với HTTP 400 và không thêm dòng nào vào bảng `bookings`.

## Tiêu chí nghiệm thu
1. Đặt phòng cho **ngày hôm nay** (`today + 0 ngày`) qua giao diện và qua API đều thành công (HTTP 201), lịch lưu trong cơ sở dữ liệu.
2. Đặt phòng cho **đúng ngày thứ 14** kể từ hôm nay (`today + 14 ngày`) qua giao diện và qua API đều thành công (HTTP 201), lịch lưu trong cơ sở dữ liệu.
3. Đặt phòng cho **ngày thứ 15** kể từ hôm nay (`today + 15 ngày`) trở đi trên màn Đặt phòng bị từ chối; lời báo lỗi hiển thị rõ ngày xa nhất còn đặt được (`today + 14 ngày`).
4. Gọi trực tiếp `POST /api/bookings` với **ngày thứ 15** kể từ hôm nay bị máy chủ từ chối (HTTP 400), trả về lời báo có ghi rõ ngày xa nhất còn đặt được và **không** thêm dòng mới trong bảng `bookings`.
5. Đặt phòng cho **ngày hôm qua** (`today - 1 ngày`) hoặc ngày cũ hơn — cả trên màn Đặt phòng lẫn khi gọi trực tiếp `POST /api/bookings` — đều bị máy chủ từ chối (HTTP 400) và **không** thêm dòng mới trong bảng `bookings`.
6. Các lịch đã có sẵn từ trước trong `server/data.db` với ngày xa hơn 14 ngày vẫn còn nguyên (`cancelled_at IS NULL`) và vẫn hiển thị bình thường ở màn "Lịch của tôi".
7. Không có màn hình quản trị hay API quản trị nào để thay đổi con số giới hạn 14 ngày.
