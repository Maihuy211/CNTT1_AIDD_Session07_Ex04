# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Hãy đọc hai tệp docs/team-answers.md và docs/specs/booking-window.md. Hãy duyệt tệp spec booking-window.md đối chiếu với team-answers.md. Chỉ ra tất cả các chỗ hở theo 4 nhóm: bỏ ngỏ (nói hai đường / mơ hồ), tự thêm (thêm ngoài những điều đã chốt), đổi điều đã chốt (mâu thuẫn với team-answers.md), thiếu (chưa nêu điều đã chốt hoặc thiếu trường hợp biên/tiêu chí nghiệm thu cụ thể). Trả lời bằng tiếng Việt dạng bảng liệt kê từng câu trong spec, phân loại và đề xuất cách sửa. Không sửa tệp và không viết code.` | Agent ở hội thoại mới trả về bảng rà soát 11 dòng của `booking-window.md` kèm tổng hợp 6 tiêu chí nghiệm thu đề xuất. Agent phát hiện đúng các lỗi đổi 14 ngày thành 1 tháng, dòng "Nếu muốn, thêm màn quản trị", câu nước đôi "bị hủy hoặc giữ nguyên", "có thể được tính hoặc không", thiếu chặn ở máy chủ, thiếu ngày xa nhất trong lời báo, và chỉ ra thêm cụm "khoảng một tháng" bị bỏ ngỏ + mục Không làm thiếu "màn quản trị". | Đối chiếu từng dòng kết quả của agent với bảng mình đã tự lập trước đó (xem `review-spec.md`): xác nhận 2 chỗ agent tìm thêm được, 4 chỗ agent bỏ sót (múi giờ, định dạng ngày trong lời báo, phân tách đổi giờ lịch quá khứ vs lịch cũ > 14 ngày, giờ trong ngày hôm nay), và 2 chỗ agent báo nhầm/quá tay (dòng Vấn đề và dòng Không làm). |
| 2 | `Hãy sửa lại tệp docs/specs/booking-window.md dựa trên toàn bộ 6 điều đã chốt trong docs/team-answers.md và 4 quyết định tự chốt (múi giờ máy chủ Asia/Ho_Chi_Minh so sánh YYYY-MM-DD, định dạng ngày Thứ ..., DD/MM/YYYY trong lời báo, đổi giờ cho phép với lịch tương lai kể cả > 14 ngày nhưng từ chối lịch đã qua, chỉ kiểm theo ngày không kiểm giờ trong ngày hôm nay). Xóa mọi câu nói hai đường, viết lại tiêu chí nghiệm thu đo kiểm được cho cả UI và gọi trực tiếp API. Tuyệt đối không viết code.` | Agent cập nhật tệp `docs/specs/booking-window.md` đủ 5 mục (Vấn đề, Phạm vi, Hành vi, Trường hợp biên, Tiêu chí nghiệm thu gồm 7 tiêu chí kiểm thử cụ thể) và không tạo/sửa bất kỳ tệp mã nguồn nào. | Đọc lại từng dòng diff giữa bản gốc và bản mới của `docs/specs/booking-window.md`, kiểm chéo từng điều trong `docs/team-answers.md` (6/6 đạt), kiểm tra không còn từ mơ hồ ("hoặc", "nếu muốn", "phù hợp", "hợp lý"), kiểm tra thư mục dự án không chứa mã nguồn mới. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Căn cứ tính "hôm nay" và múi giờ | Dùng ngày địa phương máy chủ (`Asia/Ho_Chi_Minh`, `UTC+7`), so sánh theo chuỗi `YYYY-MM-DD` (`today <= date <= today + 14 ngày`) | Đồng bộ với dữ liệu ngày `YYYY-MM-DD` của API/DB, tránh sai lệch múi giờ UTC lúc 00:00–07:00 và không phụ thuộc đồng hồ máy khách. |
| Định dạng ngày xa nhất còn đặt được trong lời báo lỗi | `Thứ ..., DD/MM/YYYY` (ví dụ `Thứ Ba, 29/12/2026`) | Dễ đọc với người dùng tiếng Việt, khớp quy ước `AGENTS.md` và tránh nhầm năm khi khoảng 14 ngày vắt qua Tết Dương lịch. |
| Đổi giờ (`reschedule`) đối với lịch đã có | Cho phép đổi giờ cùng ngày với lịch tương lai đã đặt trước (kể cả > 14 ngày); từ chối đổi giờ với lịch có ngày đã qua (`date < today`) | Giữ đúng cam kết bảo toàn lịch cũ > 14 ngày, đồng thời chặn thao tác sửa đổi lịch của cuộc họp đã diễn ra trong quá khứ. |
| Đặt lịch trong chính ngày hôm nay khi giờ đã qua | Chỉ kiểm giới hạn theo ngày (`date >= today`), không chặn theo giờ trong ngày hôm nay | Bám sát câu chốt *"Hôm nay đặt được. Ngày đã qua thì không"*, tránh tự mở rộng phạm vi spec. |
| Giữ hay xóa các mục `Không làm: hạn mức theo người; duyệt ngoại lệ` | Giữ lại và bổ sung thêm `Không làm màn quản trị` lên đầu danh sách | Giữ các gạch đầu dòng chặn mở rộng phạm vi giúp agent không tự đoán thêm tính năng thừa khi lập plan/code sau này. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì**: Ở hội thoại duyệt spec độc lập (Lần 1), agent vừa **báo nhầm/quá tay** khi gắn nhãn câu mô tả bối cảnh ở mục `## Vấn đề` (`"Có người giữ chỗ trước cả quý rồi không dùng."`) là lỗi "tự thêm", vừa **bỏ sót** các trường hợp biên quan trọng chưa có câu trả lời trong `team-answers.md` (múi giờ so sánh `today`, định dạng ngày trong lời báo lỗi, và phân biệt hành vi đổi giờ giữa lịch quá khứ với lịch cũ > 14 ngày).
- **Phát hiện bằng cách nào**: Tự đọc và lập bảng chỗ hở trước khi hỏi agent, sau đó đối chiếu từng dòng bảng của mình với bảng agent trả về để kiểm tra chéo.
- **Đã xử lý và kiểm lại ra sao**: Không nghe theo đề xuất xóa/đánh lỗi ở mục `## Vấn đề`; giữ nguyên bối cảnh, tự chốt 4 điểm còn trống kèm lý do rõ ràng, rồi giao agent sửa `docs/specs/booking-window.md` và đọc lại toàn văn từng mục + kiểm tra diff để xác nhận khớp 6/6 điều trong `team-answers.md` và không viết bất kỳ dòng code nào.
