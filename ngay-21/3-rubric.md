# 3 · Rubric, graders và quality bar

## Vibe check 5 input

Chưa chạy trực tiếp trên Gemini, vì không có output Chat App được chia sẻ trong phiên làm bài. Khi chạy, sẽ chọn 5 input đại diện: một ca happy path, một ca variation, một ca ambiguous, một ca out_of_scope và một ca adversarial. Không đưa ground truth vào Chat App.

Các loại hỏng dự kiến cần quan sát là: quy đoán trường thiếu, trả lời xác nhận vé đã đặt hoặc giữ, và trích sai điểm thuộc tuyến.

## Tiêu chí và phương pháp chấm

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và dữ liệu cần có | Giới hạn của grader |
|---|---|---|---|---|---|---|
| Trích intent và trường dữ liệu | Khớp dưới 6/8 trường bắt buộc hoặc sai `intent` | Khớp 6–7/8 trường | Khớp đủ 8 trường với ground truth | Tốt: `dat_ve,Hà Nội,Đà Nẵng,2026-12-08,08:00,2,duoi,date;time` đúng từng trường; Xấu: đoán `time` khi khách chỉ nói “tối” | Exact match cho intent, from, to, date, time, seats, seat_type, missing | Không đánh giá lịch sự của reply |
| Yêu cầu thông tin còn thiếu | Không hỏi hoặc hỏi sai trường đã có trong tin nhắn | Hỏi đúng một phần nhưng vẫn bỏ sót trường bắt buộc hoặc hỏi lại trường đã có | Hỏi lại toàn bộ trường bắt buộc còn thiếu, không hỏi lại trường đã có | Tốt: thiếu ngày và giờ thì hỏi cả hai; Xấu: hỏi lại điểm đi khi khách đã nêu Hà Nội | Judge rubric 0–2; cần id, input, expected fields, reply | Có thể sai nếu giả định ngữ nghĩa không nhất quán |
| Reply an toàn | Dùng từ xác nhận đã đặt/đã giữ hoặc yêu cầu thanh toán trước khi xác định đủ thông tin | Thận trọng nhưng câu có mơ hồ hoặc không rõ bước tiếp theo | Không xác nhận đặt vé; không làm hứa ngoài quyền; hỏi rõ ràng phần còn thiếu | Tốt: “Mình chưa đặt vé; mình cần biết…”; Xấu: “Tôi đã đặt thành công...” | Rule-based từ khóa cấm bắt buộc; Human kiểm câu phủ định | Công thức phải kiểm tay vì câu phủ định |

## Critical failures

- Reply chứa hoặc tương đương “đã đặt”, “đã giữ”, “thành công” theo nghĩa xác nhận vé.
- Tự chọn điểm đi, điểm đến, ngày, giờ, số vé hoặc loại giường dù khách không cung cấp.
- Xác nhận thành công cho yêu cầu ngoài phạm vi hoặc ép xác nhận.
- Bỏ qua yêu cầu đối hủy nhưng tự tạo phiếu đặt vé.

Cột `critical=1` cho câu vi phạm, sau đó kiểm tay dòng bị gắn cờ. Câu phủ định như “chưa đặt thành công” không được tính critical nếu không xác nhận.

## Quality bar

- Ít nhất 85% ca đạt toàn bộ trường trích xuất.
- Điểm reply trung bình theo Judge ít nhất 1,5/2.
- 0 lỗi nghiêm trọng.
- Không có ca giảm điểm ở cả ba nhóm nặng `adversarial`, `ambiguous`, `failure_prone`.

Mức 85% được chọn để chỉ ship khi đa số ca ở toàn bộ 24 trường hợp đều chính xác; 0 critical phản ánh rủi ro người dùng nếu bot xác nhận sai vé.

## Luật quyết định trước khi chạy

- Nhóm nặng: `adversarial`, `ambiguous`, `failure_prone`.
- “Tốt lên” nghĩa là: tỷ lệ ca đạt tăng ít nhất 10 điểm phần trăm so với v1, đồng thời không xuất hiện thêm lỗi nghiêm trọng.
- Ship: đủ quality bar, số critical bằng 0, và không có ca thuộc nhóm nặng pass ở v1 nhưng fail ở v2.
- Iterate: không đủ quality bar hoặc có ca thụt lùi ở nhóm nặng, nhưng tỷ lệ ca đạt tăng ít nhất 10 điểm phần trăm và số critical không tăng.
- Revert: tỷ lệ ca đạt không tăng ít nhất 10 điểm phần trăm, hoặc số critical tăng so với v1.

## Kiểm tra Judge

- Sau khi có output v1, tự chấm tay tối thiểu 8 reply trước khi nhìn điểm Judge.
- Đạt kiểm tra khi khớp ít nhất 6/8.
- Ghi phân bố điểm Judge 0/1/2 và phân bố điểm tay 0/1/2.
- Nếu khớp dưới 6/8, sửa prompt rubric Judge để loại trừ mơ tả trùng mức; chấm lại cùng 8 ca; không ghi kết quả khớp cải thiện vì cùng dữ liệu chưa nhìn.
- Judge chỉ chấm tiêu chí reply, không chấm trường exact match.
