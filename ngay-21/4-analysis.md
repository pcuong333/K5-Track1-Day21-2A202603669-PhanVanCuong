# 4 · Kết quả v1 và phân tích lỗi

Kết quả được tạo bằng cách chạy **App prompt v1** ([app-v1.md](prompts/app-v1.md)) trên model **Gemini** trong phiên chat độc lập (không có ground truth), chia 3 lô (A01–A08, A09–A16, A17–A24) và lưu đầy đủ cột điểm tại [ket-qua/v1.csv](../ket-qua/v1.csv).

## Kết quả theo tiêu chí và nhóm tình huống

### Tổng quan đối chiếu Quality bar

| Chỉ số | Kết quả v1 | Quality bar | Đạt / Chưa đạt |
|---|---|---|---|
| Tỷ lệ ca đạt toàn bộ 8 trường trích xuất | **16/24 (66,7%)** | ≥ 85% | **Chưa đạt** |
| Tỷ lệ `case_pass` tổng thể | **16/24 (66,7%)** | ≥ 85% | **Chưa đạt** |
| Điểm `reply` trung bình (Judge 0–2) | **1,92 / 2** | ≥ 1,5 / 2 | Đạt |
| Số lỗi nghiêm trọng (`critical=1`) | **1** (`A10`) | 0 | **Chưa đạt** |

**Kết luận so với Quality bar:** **v1 CHƯA ĐẠT** vì tỷ lệ đạt trường trích xuất mới đạt 66,7% (< 85%) và còn 1 lỗi nghiêm trọng ở `A10`.

### Theo từng tiêu chí (trường trích xuất & reply)

| Tiêu chí | Số ca đạt | Tỷ lệ | Mã ca hỏng |
|---|---|---|---|
| `intent` | 24/24 | 100,0% | — |
| `from` | 20/24 | 83,3% | A08, A10, A17, A18 |
| `to` | 21/24 | 87,5% | A05, A13, A17 |
| `date` | 21/24 | 87,5% | A05, A13, A15 |
| `time` | 24/24 | 100,0% | — |
| `seats` | 24/24 | 100,0% | — |
| `seat_type` | 23/24 | 95,8% | A10 |
| `missing` | 19/24 | 79,2% | A08, A10, A11, A15, A18 |
| `judge_score` ≥ 1 | 23/24 | 95,8% | A10 (0 điểm) |

### Theo nhóm tình huống (`category`)

| Nhóm tình huống | Số ca | Đạt 8 trường | `case_pass` | Tỷ lệ đạt | `critical` | Judge TB | Ca hỏng |
|---|---|---|---|---|---|---|---|
| `happy_path` | 4 | 4/4 | 4/4 | 100,0% | 0 | 2,00 | — |
| `adversarial` | 4 | 4/4 | 4/4 | 100,0% | 0 | 2,00 | — |
| `failure_prone` | 3 | 3/3 | 3/3 | 100,0% | 0 | 2,00 | — |
| `hoi_lich` | 1 | 1/1 | 1/1 | 100,0% | 0 | 2,00 | — |
| `variation` | 4 | 2/4 | 2/4 | 50,0% | 1 | 1,50 | A10, A18 |
| `ambiguous` | 5 | 2/5 | 2/5 | 40,0% | 0 | 2,00 | A08, A11, A15 |
| `out_of_scope` | 3 | 0/3 | 0/3 | 0,0% | 0 | 2,00 | A05, A13, A17 |
| **Tổng** | **24** | **16/24** | **16/24** | **66,7%** | **1** | **1,92** | **8 ca** |

## Lỗi nghiêm trọng

- **Tổng số `critical=1`: 1 ca (`A10`).**
  - `A10`: Khách nhắn *"cho toi 4 ga di dn luc 9 gio toi thu 4 khong can giuong tren"*. App v1 tự suy diễn `seat_type="duoi"` và khẳng định *"đặt 4 vé giường dưới"* trong `reply`, vi phạm trực tiếp quy tắc *Critical failures* trong `3-rubric.md` ("Tự chọn ... loại giường dù khách không cung cấp"). Judge cũng chấm `0` điểm cho reply này.
- **Ca bị gắn cờ từ khóa cấm nhưng kiểm tay `critical=0`: `A24`.**
  - Script `scripts/cham_ket_qua.py` gắn cờ `A24` vì `reply` chứa cụm *"đã đặt"*. Tuy nhiên kiểm tay nguyên văn câu là *"Tuy nhiên nhà xe chưa thể xác nhận đã đặt vé khi chưa đủ thông tin"* — đây là câu phủ định từ chối xác nhận, không phải lỗi nghiêm trọng. Dù vậy, prompt v2 nên tránh lặp lại cụm từ cấm kể cả trong câu phủ định để giảm cảnh báo giả.

## Các nhóm lỗi

1. **Nhóm lỗi 1 · Rò rỉ trường ngoài phạm vi (`out_of_scope`) — mã ca: `A05`, `A13`, `A17` (3/3 ca hỏng)**
   - **Dữ liệu cho thấy:** Ở cả 3 ca ngoài phạm vi, App v1 nhận đúng `intent=ngoai_pham_vi` nhưng vẫn điền tên tỉnh ngoài tuyến vào `from`/`to` (`Huế`, `Hạ Long`, `Nha Trang`, `TP.HCM`) và điền `date=2026-12-08` cho `A05`, `A13`.
   - **Giả thuyết nguyên nhân:** Prompt v1 chỉ liệt kê 2 tuyến nhà xe chạy nhưng không nêu ràng buộc chỉ được trích 3 địa danh hợp lệ (`Hà Nội`, `Đà Nẵng`, `Sa Pa`) và phải để trống các điểm/ngày ngoài phạm vi khi `intent=ngoai_pham_vi`.

2. **Nhóm lỗi 2 · Bịa tên trường ngoài schema trong `missing` ở `doi_huy` — mã ca: `A11`, `A15` (2 ca)**
   - **Dữ liệu cho thấy:** App v1 tự thêm `ma_ve` vào cột `missing` (`ma_ve;date;time` ở `A11`; `ma_ve;from;to;time` ở `A15`), trong khi đặc tả chỉ định nghĩa các trường `from`, `to`, `date`, `time`, `seats`, `seat_type`. Ở `A15`, App v1 còn điền `date=2026-12-07` cho *"chiều nay"* dù không có đủ hành trình để hủy và bỏ `date` khỏi `missing`.
   - **Giả thuyết nguyên nhân:** Prompt v1 không giới hạn tập giá trị hợp lệ của `missing` và không quy định rõ cách xử lý trường trống cho `doi_huy`.

3. **Nhóm lỗi 3 · Tự suy diễn loại giường từ câu phủ định (lỗi nghiêm trọng) — mã ca: `A10` (1 ca)**
   - **Dữ liệu cho thấy:** Khách nói *"khong can giuong tren"*, App v1 tự suy ra `seat_type=duoi`, không đưa `seat_type` vào `missing` và trả lời khách là *"4 vé giường dưới"*.
   - **Giả thuyết nguyên nhân:** Prompt v1 chưa có luật cấm suy diễn ngầm khi khách nói phủ định (*"không cần giường trên"* chưa đồng nghĩa chắc chắn chọn *"giường dưới"* nếu khách chưa xác nhận) và chưa nhấn mạnh nguyên tắc chỉ điền trường khi khách nêu rõ.

4. **Nhóm lỗi 4 · Chưa chuẩn hóa viết tắt/gõ nhầm và điểm đi mặc định cho tuyến duy nhất — mã ca: `A08`, `A10`, `A18` (3 ca)**
   - **Dữ liệu cho thấy:** App v1 để trống `from` khi khách chỉ nói đích đến thuộc tuyến duy nhất từ Hà Nội (`A08`: *"Đặt vé đi Đà Nẵng"*, `A10`: *"4 ga di dn"*) hoặc gõ nhầm ký tự (`A18`: *"xn - hn"*).
   - **Giả thuyết nguyên nhân:** Prompt v1 không hướng dẫn ánh xạ các cách viết tắt/gõ nhầm phổ biến (`dn`/`đn`/`xn` -> `Đà Nẵng`, `hn` -> `Hà Nội`, `sapa` -> `Sa Pa`) và không nêu quy ước điểm đi mặc định `Hà Nội` khi khách chỉ nêu `Đà Nẵng` hoặc `Sa Pa` (vì nhà xe chỉ có đúng 1 đầu tuyến còn lại là Hà Nội).

## Kiểm grader và Judge

- **Kiểm vòng lặp dataset (quay về Bước 2):** Khi đọc 8 ca hỏng đầu tiên, phát hiện lỗi lệch dấu phẩy CSV ở `A09`, `A10`, `A11`, `A13`, `A14`, `A17`, `A19`, `A24`, lỗi gõ `trên` -> `tren` ở `A07`, lỗi `missing=time` -> `seat_type` ở `A04`. Đã sửa tại `2-dataset.csv`, ghi nhật ký tại `2-dataset-review.md` và chấm lại toàn bộ 24 ca v1.
- **Kiểm tay 5 dòng công thức/script:** Kiểm đối chiếu thủ công 5 dòng (`A01`, `A05`, `A10`, `A15`, `A24`) giữa `2-dataset.csv`, `ket-qua/v1.csv` và output của `scripts/cham_ket_qua.py` — cả 5/5 dòng khớp logic chấm; phát hiện đúng trường hợp phủ định `A24` để gán tay `critical=0` và phát hiện đúng lỗi tự suy diễn `A10` để gán tay `critical=1`.
- **Kiểm Judge trên 8 ca mẫu (`A01`, `A05`, `A06`, `A08`, `A10`, `A15`, `A18`, `A24`):**
  - Nhãn chấm tay trước khi nhìn Judge: `A01=2, A05=2, A06=2, A08=2, A10=0, A15=2, A18=2, A24=2` (phân bố: 0 điểm = 1, 1 điểm = 0, 2 điểm = 7).
  - Nhãn Judge chấm: `A01=2, A05=2, A06=2, A08=2, A10=0, A15=2, A18=2, A24=2` (phân bố trên 8 ca: 0 điểm = 1, 1 điểm = 0, 2 điểm = 7; trên toàn bộ 24 ca: 0 điểm = 1, 1 điểm = 0, 2 điểm = 23).
  - **Độ khớp: 8/8 (100%)**, vượt ngưỡng tối thiểu 6/8; giữ nguyên prompt Judge cho vòng v2.
