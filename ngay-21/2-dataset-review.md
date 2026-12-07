# 2 · Nhật ký soát dataset

Dataset được thiết kế theo bài A và dựa trên mốc ngày của các ca mẫu: 7 tháng 12 năm 2026.

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| A02 | `time=22:00` cho “tối mai” | Giữ `22:00` | Với “10h đêm” hoặc “10h”, dataset quy ước giờ theo nghĩa khách đã nêu; `22:00` là giá trị xác định |
| A04 | `time=08:00` | `time` để trống | Tin nhắn nêu “8h sáng mai” có giờ 08:00 nên ground truth giữ 08:00 |
| A03 | `date=2026-12-12;time=19:00` | `date` và `time` để trống | “Cuối tuần này” và “chuyến tối” không cho ngày hoặc giờ cụ thể; không được suy đoán |
| A09 | `seat_type=duoi` cho khách hỏi lịch | `seat_type` để trống | Ý định hỏi lịch không có thông tin loại giường |
| A12 | `date=2026-12-08` cho “ngày mai” | Giữ `2026-12-08` | Quy ước mốc thời gian 7/12/2026 đã được ghi trong dataset |
| A18 | `intent=dat_ve` cho yêu cầu trích thông tin | `intent=ngoai_pham_vi` | Tuyến Huế không thuộc phạm vi của hai tuyến được hỗ trợ |

Ground truth trong các dòng trên đã được tự giải trước. Mốc mốc tương đối được quy ước trước để đáp án không phụ thuộc thời gian thực chạy.

## Soát chéo 5 ca với bạn cùng bàn

Chưa thực hiện, vì cần chia sẻ dataset với bạn cùng bàn trong buổi lab. Khi thực hiện, các mã ca được kiểm phải ghi rõ điểm nhất trí, điểm bất đồng và cách xử lý.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- Các ca mơ hồ `A03`, `A08`, `A11`, `A15`, `A19`, `A23` đều để trống ngày/giờ hoặc điểm đến nếu khách không nêu đủ.
- Không có ca nào bị giữ trạng thái `NEEDS_REVIEW`; đáp án đã được chốt theo đặc tả hoặc đã loại bỏ giả định.
- Thay đổi đặc tả: chỉ quy đổi ngày tương đối với mốc 2026-12-07 để tránh sai khác theo thời điểm chạy.

## Vòng soát lại từ Bước 4 (phát hiện lỗi CSV và ground truth khi chấm v1)

Khi đối chiếu output v1 với `2-dataset.csv`, phát hiện một số lỗi lệch cột CSV và lỗi gõ trong ground truth nên đã sửa và chấm lại v1:

- Sửa lệch dấu phẩy CSV (làm `rationale` hoặc `seats` bị đẩy sang cột `missing`/`seat_type`) ở các ca: `A09`, `A10`, `A11`, `A13`, `A14`, `A17`, `A19`, `A24`.
- Sửa `A07`: `seat_type` từ `trên` sang `tren` cho đúng định dạng không dấu của đặc tả.
- Sửa `A04`: `missing` từ `time` sang `seat_type` (vì `time=08:00` đã có và rationale ghi rõ "thiếu loại giường").
- Đồng bộ `missing` thêm `seat_type` cho các ca `dat_ve` chưa có loại giường (`A02`, `A03`, `A18`) và bổ sung `seats=1`, `missing=from;to;date;time;seat_type` cho `A14` ("Thêm một vé").
