# Báo cáo duyệt spec — Session 07 Bài 04 (`booking-window.md`)

Tài liệu đối chiếu:
- Điều đã chốt của nhóm: [docs/team-answers.md](docs/team-answers.md)
- Spec sau khi sửa và chốt: [docs/specs/booking-window.md](docs/specs/booking-window.md)

---

## 1. Bảng tự đọc và phát hiện chỗ hở (trước khi hỏi agent)

| STT | Câu trong spec | Loại (bỏ ngỏ / tự thêm / đổi điều đã chốt / thiếu) | Chốt lại thế nào |
|---|---|---|---|
| 1 | `- Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` | Đổi điều đã chốt, thiếu | Đổi "khoảng một tháng tới" thành **14 ngày kể từ hôm nay (tính cả ngày thứ 14)**; bổ sung yêu cầu lời báo phải **ghi rõ ngày xa nhất còn đặt được** và chặn ở cả máy chủ. |
| 2 | `- Nếu muốn, thêm màn quản trị để đổi số ngày.` | Tự thêm, đổi điều đã chốt, bỏ ngỏ | Xóa hoàn toàn dòng này; đưa **"Không làm màn quản trị"** vào mục `Không làm` đúng theo `team-answers.md`. |
| 3 | `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` | Bỏ ngỏ, thiếu | Không dùng từ mơ hồ "web từ chối" và "báo lỗi phù hợp". Ghi rõ: **hôm nay đặt được**, ngày đã qua hoặc quá 14 ngày bị **máy chủ (`POST /api/bookings`) và màn hình từ chối** (HTTP 400); lời báo quá xa phải ghi rõ ngày xa nhất còn đặt được. |
| 4 | `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` | Bỏ ngỏ, đổi điều đã chốt | Bỏ kiểu nói hai đường "bị hủy hoặc giữ nguyên". Chốt dứt khoát: **Lịch đã đặt từ trước được giữ nguyên, kể cả khi xa hơn 14 ngày.** |
| 5 | `- Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` | Bỏ ngỏ, đổi điều đã chốt | Bỏ kiểu nói hai đường. Chốt dứt khoát: **Tính cả ngày thứ 14** (`today <= date <= today + 14 ngày`); ngày thứ 15 trở đi bị từ chối. |
| 6 | `- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` | Tự thêm (chưa bàn trong buổi hỏi đáp) | Tách rõ hai trường hợp và tự chốt có lý do: lịch đã đặt trước có ngày tương lai (kể cả > 14 ngày) vẫn cho đổi giờ cùng ngày; lịch có ngày đã qua (`date < today`) thì từ chối đổi giờ. |
| 7 | `- Giới hạn được kiểm ở màn Đặt phòng.` | Đổi điều đã chốt, thiếu | Mâu thuẫn với điều chốt *"Máy chủ phải từ chối, không chỉ chặn trên màn hình"*. Chốt: **máy chủ (`POST /api/bookings`) bắt buộc kiểm tra và từ chối (HTTP 400)**; màn Đặt phòng chỉ kiểm bổ trợ để cải thiện trải nghiệm. |
| 8 | `1. Đặt một ngày trong khoảng cho phép thì thành công.` | Thiếu | Tách thành tiêu chí kiểm đúng hai mốc biên: **ngày hôm nay (`+0`)** và **đúng ngày thứ 14 (`+14`)** đều đặt thành công. |
| 9 | `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` | Bỏ ngỏ, thiếu | Thay cụm mơ hồ "xử lý hợp lý" bằng tiêu chí đo được: ngày `+15` bị từ chối cả UI lẫn gọi thẳng API (HTTP 400, không thêm bản ghi), lời báo chứa đúng ngày xa nhất còn đặt được; thêm tiêu chí cho ngày đã qua (`-1`), giữ nguyên lịch cũ > 14 ngày, và không có màn quản trị. |

---

## 2. Kết quả nhờ agent duyệt ở hội thoại mới & đối chiếu

Đã mở một hội thoại mới hoàn toàn độc lập (không đưa bảng tự đọc ở mục 1) để agent đọc `docs/team-answers.md` và `docs/specs/booking-window.md`, sau đó đối chiếu với bảng tự đọc:

### 2.1. Chỗ agent tìm thêm được
1. **Dòng 8 (`- Không làm: hạn mức theo người; duyệt ngoại lệ.`)**: Agent phát hiện mục `Không làm` đang **thiếu** điều đã chốt quan trọng nhất là `"Không làm màn quản trị"`, đồng thời chỉ ra `"hạn mức theo người; duyệt ngoại lệ"` không có trong biên bản `team-answers.md` (cần kiểm tra xem có nên giữ lại để khóa scope hay không).
2. **Mơ hồ ngữ nghĩa của cụm `"khoảng một tháng"` ở dòng 7**: Ngoài lỗi đổi từ 14 ngày thành 1 tháng, agent chỉ ra thêm rằng bản thân cụm `"khoảng một tháng"` còn **bỏ ngỏ** vì không rõ là 28, 30, 31 ngày hay cùng số ngày của tháng kế tiếp.

### 2.2. Chỗ agent bỏ sót
1. **Múi giờ / căn cứ tính "hôm nay"**: Agent không nêu trường hợp biên về múi giờ khi xác định `today` (giờ máy chủ `Asia/Ho_Chi_Minh` hay UTC hay giờ trình duyệt) và so sánh theo ngày lịch `YYYY-MM-DD` thay vì `14 × 24 giờ`.
2. **Định dạng ngày cụ thể trong lời báo lỗi**: Agent chỉ đề xuất chung chung *"theo định dạng cụ thể"* mà không gắn với quy ước hiển thị ngày tiếng Việt của dự án (`Thứ ..., DD/MM/YYYY`).
3. **Phân tách trường hợp biên khi đổi giờ (`reschedule`)**: Agent chỉ khuyên xóa dòng 17 hoặc hỏi lại team, chưa chỉ ra rủi ro cụ thể giữa **đổi giờ lịch đã qua** (`date < today`) và **đổi giờ lịch tương lai đã đặt trước xa hơn 14 ngày**.
4. **Đặt trong ngày hôm nay khi giờ bắt đầu đã trôi qua**: Agent chưa nêu biên giữa quy tắc "Hôm nay đặt được" với giờ họp đã qua trong chính ngày hôm nay.

### 2.3. Chỗ agent báo nhầm / nhận xét quá tay
1. **Dòng 4 (`## Vấn đề`: `Có người giữ chỗ trước cả quý rồi không dùng.`)**: Agent gắn nhãn đây là `"Tự thêm (mức độ nhẹ)"` vì `team-answers.md` không nhắc từ "cả quý". Thực chất mục `## Vấn đề` chỉ mô tả bối cảnh phát sinh yêu cầu, không phải quy tắc nghiệp vụ hay phạm vi tính năng nên không phải chỗ hở cần xóa.
2. **Gắn nhãn `"Tự thêm"` tuyệt đối cho dòng 8 (`hạn mức theo người; duyệt ngoại lệ`)**: Đây là các hạng mục liệt kê trong phần **Không làm** (explicit non-goals) nhằm ngăn agent cài thêm tính năng ngoài ý muốn — giữ lại chúng là có lợi cho việc khóa phạm vi, lỗi chính ở mục này là **thiếu** mục `"Không làm màn quản trị"` chứ không phải do có hai gạch đầu dòng chặn scope creep.

---

## 3. Các chỗ chưa có câu trả lời trong `team-answers.md` — Tự chốt và lý do

| STT | Tình huống chưa có trong `team-answers.md` | Phương án tự chốt | Lý do |
|---|---|---|---|
| 1 | Cách xác định "hôm nay" và múi giờ so sánh | Tính theo ngày địa phương máy chủ (`Asia/Ho_Chi_Minh`, `UTC+7`), so sánh chuỗi ngày lịch `YYYY-MM-DD` (`today <= date <= today + 14 ngày`). | Khớp với định dạng lưu trữ `YYYY-MM-DD` của hệ thống, tránh lệch ngày trong khung 00:00–07:00 (UTC vs UTC+7) và không bị phụ thuộc đồng hồ máy người dùng. |
| 2 | Định dạng ngày xa nhất hiển thị trong lời báo lỗi | Hiển thị dạng tiếng Việt rõ ràng `Thứ ..., DD/MM/YYYY` (ví dụ `Thứ Ba, 29/12/2026`). | Đồng nhất với quy ước hiển thị ngày tiếng Việt của dự án và có thêm năm để không gây nhầm lẫn khi cửa sổ 14 ngày vắt qua cuối tháng 12 sang tháng 1 năm mới. |
| 3 | Đổi giờ (`reschedule`) cho lịch đã tồn tại | Lịch cũ có ngày tương lai (kể cả > 14 ngày): **cho phép đổi giờ** cùng ngày; lịch có ngày đã qua (`date < today`): **từ chối đổi giờ** (HTTP 400). | Tôn trọng quyết định giữ nguyên lịch cũ > 14 ngày và không tạo lỗ hổng cho phép sửa lịch của cuộc họp đã diễn ra trong quá khứ. |
| 4 | Đặt lịch trong chính ngày hôm nay với giờ đã qua | Chỉ chặn theo **ngày** (`date >= today`), không chặn theo giờ lẻ trong ngày hôm nay. | Bám sát câu chốt *"Hôm nay đặt được. Ngày đã qua thì không"*, tránh phình phạm vi sang kiểm tra đồng hồ thời gian thực. |

---

## 4. Xác nhận phần thay đổi sau khi giao agent sửa spec (Không viết code)

- Đã đọc lại toàn bộ `docs/specs/booking-window.md` sau khi sửa:
  - Khớp 6/6 điều đã chốt trong `docs/team-answers.md`: tối đa 14 ngày tính cả ngày 14; hôm nay đặt được, ngày đã qua từ chối; giữ nguyên lịch cũ > 14 ngày; máy chủ bắt buộc từ chối (HTTP 400); lời báo ghi rõ ngày xa nhất còn đặt được; không làm màn quản trị.
  - Không còn câu nào nói hai đường ("hoặc", "có thể... hoặc không", "nếu muốn", "xử lý hợp lý", "báo lỗi phù hợp").
  - Các điểm tự chốt đều ghi chú rõ *(tự chốt)* ở mục Trường hợp biên để nhóm dễ rà soát lại.
  - **Không viết hay sửa bất kỳ dòng code ứng dụng nào** theo đúng yêu cầu bài toán.
