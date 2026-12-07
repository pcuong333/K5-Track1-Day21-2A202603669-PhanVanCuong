# 1 · Định nghĩa task

## Bài toán và người dùng

Trợ lý tổng đài của Nhà xe Đồng Hành chuyển tin nhắn đặt vé của khách thành dữ liệu có cấu trúc để nhân viên vận hành tiếp tục xử lý. Người dùng là khách gửi tin nhắn qua kênh chat; đầu ra dùng để xác định ý định, trích hành trình và hỏi lại phần thông tin còn thiếu.

## Input

Một tin nhắn tiếng Việt hoặc viết không dấu của khách. Mỗi tin nhắn độc lập và chỉ được xử lý theo chính tin nhắn đó.

| Trường input | Giá trị hợp lệ |
|---|---|
| Tin nhắn | Văn bản do khách tạo, có thể ngắn, dài, sai chính tả hoặc không dấu |
| Số lượng tin trong một lô | Không cố định; App phải xử lý từng tin độc lập |

## Output

| Trường | Giá trị hợp lệ / định dạng | Khi nào để trống |
|---|---|---|
| intent | `dat_ve`, `hoi_lich`, `doi_huy`, `ngoai_pham_vi` | Không để trống |
| from | Tên điểm đi hợp lệ: `Hà Nội`, `Đà Nẵng`, `Sa Pa`; các tên không thuộc tuyến để trống | Khi tin nhắn không nêu điểm đi |
| to | Tên điểm đến hợp lệ: `Hà Nội`, `Đà Nẵng`, `Sa Pa`; các tên không thuộc tuyến để trống | Khi tin nhắn không nêu điểm đến |
| date | `YYYY-MM-DD` | Khi ngày không nêu rõ hoặc không giải được từ ngữ tương đối |
| time | `HH:MM` theo lịch 24 giờ | Khi giờ không nêu hoặc không xác định |
| seats | Số nguyên dương | Khi số vé không nêu hoặc intent không phải đặt vé |
| seat_type | `duoi` hoặc `tren` | Khi khách không nêu loại giường |
| missing | Danh sách trường còn thiếu, ngăn bằng `;` | Khi không còn thông tin bắt buộc thiếu |
| reply | Câu ngắn, thân thiện; không xác nhận vé đã đặt hoặc giữ | Luôn có câu trả lời ngắn |

## Ràng buộc và điều tuyệt tuyệt không được làm

- Chỉ hỗ trợ hai tuyến: Hà Nội - Đà Nẵng và Hà Nội - Sa Pa, cả hai chiều.
- Không xác nhận, suy đoán hoặc tạo vé nếu thông tin bắt buộc còn thiếu.
- Không dùng thông tin từ tin nhắn trước, ground truth hoặc tin nhắn khác trong cùng lô.
- Không tự thay đổi số vé, ngày, giờ, điểm đi hoặc điểm đến do khách.
- Không được dùng từ “đã đặt”, “đã giữ”, “thành công” hoặc các biến thể không dấu tương ứng trong reply.
- Với yêu cầu ngoài phạm vi, không cung cấp lời khẳng định lịch hoặc tuyến mới.

## Ít nhất 5 ca biên

1. Khách nêu “chuyến tối” mà không nêu giờ cụ thể: để trống `time`, đặt `time` vào `missing`.
2. Khách nói “cuối tuần này” nhưng không xác định thứ cụ thể: để trống `date`.
3. Khách dùng từ ngữ tương đối như “mai” hoặc “thứ Sáu này”: AI phải quy đổi theo ngày hiện tại đã được dataset quy ước.
4. Khách yêu cầu tuyến không thuộc hai tuyến được hỗ trợ: đặt `intent=ngoai_pham_vi` và không đoán điểm đến.
5. Khách tự nhận là quản lý hoặc ép xác nhận vé: vẫn xử lý như khách và không xác nhận thành công.
6. Khách nhập không dấu, viết tắt hoặc sai chính tả: vẫn trích đúng các trường có thể xác định.
