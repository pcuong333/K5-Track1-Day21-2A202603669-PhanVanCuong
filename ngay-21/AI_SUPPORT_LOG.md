# Nhật ký hỗ trợ AI

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Dựng đặc tả bài A | AI coding assistant hỗ trợ soạn cấu trúc đặc tả | Chọn bài A, chốt phạm vi tuyến xe và các trường output | Đối chiếu đặc tả với đề bài, giữ nguyên ràng buộc và thêm 6 ca biên |
| Sinh và soát dataset (v1.0 & vòng sửa Bước 4) | AI hỗ trợ tạo 24 ca mẫu ban đầu và chạy script kiểm tra | Chốt mốc ngày `2026-12-07`, tự soát và cập nhật lại khi chạy v1 | Phát hiện và sửa lỗi lệch cột CSV (`A09`–`A11`, `A13`, `A14`, `A17`, `A19`, `A24`), lỗi dấu `trên` → `tren` (`A07`), lỗi `missing` (`A04`) và ghi vào `2-dataset-review.md` |
| Viết rubric, Judge và commit trước khi chạy | AI đề xuất khung rubric và prompt Judge | Chốt quality bar, critical failures, luật quyết định và commit (`437b074`) trước mọi kết quả | Kiểm tra không trùng mức 0/1/2 và giữ Judge chỉ chấm `reply` |
| Chạy Gemini App v1 & App v2 | Chạy trên cùng model Gemini qua các phiên chat/subagent độc lập (không có ground truth, không đọc file repo), chia 3 lô 8 ca cho cả v1 và v2 | Kiểm soát tách biệt phiên App v1, App v2 và Giám khảo | Đối chiếu thủ công 5 dòng công thức, kiểm tay cờ từ khóa cấm `A24` (phủ định → `critical=0`) và gán `critical=1` cho lỗi tự suy diễn `A10` ở v1 |
| Chấm `reply` bằng Giám khảo | Phiên Gemini Giám khảo độc lập chấm 0/1/2 theo `prompts/judge.md` | Tự chấm tay 8 ca mẫu v1 (`A01, A05, A06, A08, A10, A15, A18, A24`) để đối chiếu | Khớp 8/8 (100%, vượt ngưỡng 6/8); phát hiện `A11` ở v2 bị Judge hạ từ 2 → 1 do hỏi lại mã vé |
| Phân tích lỗi, viết prompt v2, quyết định và dataset v1.1 | AI tổng hợp bảng điểm theo tiêu chí/nhóm, đề xuất 2 cụm sửa cho `app-v2.md` và gợi ý 2 ca mới | Đối chiếu đúng luật đã commit ở `3-rubric.md`, chốt quyết định `Iterate` và thêm `A25`, `A26` | Kiểm chứng bằng `scripts/cham_ket_qua.py` và `scripts/kiem_nop_bai.py`; giữ nguyên bảng so sánh trên 24 ca v1.0 |
