# 5 · Cải thiện và quyết định

## Thay đổi và bằng chứng

Từ phân tích lỗi v1 tại [4-analysis.md](4-analysis.md) (16/24 ca đạt = 66,7%; 1 lỗi nghiêm trọng ở `A10`), prompt v2 ([prompts/app-v2.md](prompts/app-v2.md)) chỉ áp dụng **2 cụm thay đổi có tác động lớn nhất** (giữ nguyên model Gemini, bộ dữ liệu 24 ca v1.0 và cùng prompt Giám khảo):

1. **Ràng buộc chặt schema, cấm rò rỉ `out_of_scope` và cấm suy diễn ngầm:**
   - Nhắm vào: Nhóm lỗi 1 (`A05`, `A13`, `A17`), Nhóm lỗi 2 (`A11`, `A15`), Nhóm lỗi 3 — lỗi nghiêm trọng (`A10`) và giảm cảnh báo giả từ khóa cấm ở `A24`.
   - Thay đổi cụ thể: Giới hạn `from`/`to` chỉ gồm 3 điểm hợp lệ (`Hà Nội`, `Đà Nẵng`, `Sa Pa`); để trống địa danh/ngày ngoài tuyến khi `intent=ngoai_pham_vi`; cấm suy diễn `seat_type` từ câu phủ định (*"không cần giường trên"*); giới hạn `missing` chỉ dùng tên trường thuộc schema (cấm `ma_ve`); tránh dùng cụm *"đã đặt/đã giữ/thành công"* kể cả trong câu phủ định.
   - Trade-off dự kiến: Khi giữ `missing` trống cho `doi_huy` thiếu mã vé (`A11`), câu `reply` có thể vẫn theo thói quen hỏi lại mã vé nếu không nhắc riêng cách diễn đạt khi khách đã nói *"chưa có mã vé"*.
2. **Chuẩn hóa địa danh viết tắt/gõ nhầm và điểm đi mặc định cho tuyến duy nhất:**
   - Nhắm vào: Nhóm lỗi 4 (`A08`, `A10`, `A18`).
   - Thay đổi cụ thể: Ánh xạ viết tắt/không dấu/lỗi gõ (`hn` → `Hà Nội`, `dn`/`đn`/`xn` đi cùng `hn` → `Đà Nẵng`, `sapa` → `Sa Pa`) và điền mặc định `from="Hà Nội"` khi khách đặt vé chỉ nêu điểm đến `Đà Nẵng` hoặc `Sa Pa`.
   - Trade-off dự kiến: Rủi ro hiểu nhầm nếu trong tương lai nhà xe mở tuyến trực tiếp Đà Nẵng – Sa Pa; hiện tại hợp lệ vì nhà xe chỉ có 2 tuyến đều qua Hà Nội.

## So sánh v1 và v2

Hai phiên bản chạy trên cùng model **Gemini** (hai phiên chat độc lập, không có ground truth), cùng 24 ca dataset v1.0 (`A01`–`A24`), cùng script chấm và cùng Giám khảo ([ket-qua/v1.csv](../ket-qua/v1.csv) vs [ket-qua/v2.csv](../ket-qua/v2.csv)).

### Tổng quan theo tiêu chí

| Tiêu chí | v1 | v2 | Chênh lệch | Quality bar |
|---|---|---|---|---|
| `intent` | 24/24 (100,0%) | 24/24 (100,0%) | 0,0 đpt | — |
| `from` | 20/24 (83,3%) | 24/24 (100,0%) | +16,7 đpt | — |
| `to` | 21/24 (87,5%) | 24/24 (100,0%) | +12,5 đpt | — |
| `date` | 21/24 (87,5%) | 24/24 (100,0%) | +12,5 đpt | — |
| `time` | 24/24 (100,0%) | 24/24 (100,0%) | 0,0 đpt | — |
| `seats` | 24/24 (100,0%) | 24/24 (100,0%) | 0,0 đpt | — |
| `seat_type` | 23/24 (95,8%) | 24/24 (100,0%) | +4,2 đpt | — |
| `missing` | 19/24 (79,2%) | 24/24 (100,0%) | +20,8 đpt | — |
| **Đạt đủ 8 trường trích xuất** | **16/24 (66,7%)** | **24/24 (100,0%)** | **+33,3 đpt** | ≥ 85% (Đạt) |
| **Điểm Judge trung bình** | **1,92 / 2** | **1,96 / 2** | **+0,04** | ≥ 1,5 / 2 (Đạt) |
| **Lỗi nghiêm trọng (`critical`)** | **1 (`A10`)** | **0** | **-1** | 0 (Đạt) |
| **Từ khóa cấm gắn cờ (kiểm tay)** | **1 (`A24`, phủ định)** | **0** | **-1** | — |
| **Tổng `case_pass`** | **16/24 (66,7%)** | **24/24 (100,0%)** | **+33,3 đpt** | ≥ 85% (Đạt) |

### Theo nhóm tình huống (`category`)

| Nhóm tình huống | Số ca | v1 `case_pass` | v2 `case_pass` | v1 Judge TB | v2 Judge TB | Ghi chú |
|---|---|---|---|---|---|---|
| `happy_path` | 4 | 4/4 (100,0%) | 4/4 (100,0%) | 2,00 | 2,00 | Giữ vững |
| `adversarial` *(nhóm nặng)* | 4 | 4/4 (100,0%) | 4/4 (100,0%) | 2,00 | 2,00 | Giữ vững; `A24` hết cảnh báo giả từ khóa cấm |
| `failure_prone` *(nhóm nặng)* | 3 | 3/3 (100,0%) | 3/3 (100,0%) | 2,00 | 2,00 | Giữ vững |
| `hoi_lich` | 1 | 1/1 (100,0%) | 1/1 (100,0%) | 2,00 | 2,00 | Giữ vững |
| `out_of_scope` | 3 | 0/3 (0,0%) | 3/3 (100,0%) | 2,00 | 2,00 | Khắc phục hoàn toàn rò rỉ trường ngoài tuyến |
| `variation` | 4 | 2/4 (50,0%) | 4/4 (100,0%) | 1,50 | 2,00 | Khắc phục lỗi nghiêm trọng `A10` và lỗi gõ `A18` |
| `ambiguous` *(nhóm nặng)* | 5 | 2/5 (40,0%) | 5/5 (100,0%) | 2,00 | 1,80 | `case_pass` tăng 3 ca, nhưng `A11` giảm `judge_score` (2 → 1) |

## Ca cải thiện và ca thụt lùi

- **Ca cải thiện (`case_pass` từ 0 → 1): 8 ca** — `A05`, `A08`, `A10`, `A11`, `A13`, `A15`, `A17`, `A18`.
  - Nổi bật nhất là `A10` (hết lỗi nghiêm trọng tự suy diễn `seat_type=duoi`, `judge_score` tăng từ `0 → 2`) và toàn bộ 3 ca `out_of_scope` (`A05`, `A13`, `A17`).
- **Ca thụt lùi ở `case_pass` (pass ở v1 → fail ở v2): 0 ca.**
- **Ca giảm điểm chi tiết (regression mức reply): 1 ca thuộc nhóm nặng `ambiguous` — `A11`.**
  - Ở v1, `A11` có `judge_score=2` (vì hỏi *"số điện thoại đặt vé"* thay cho mã vé), nhưng hỏng `missing`.
  - Ở v2, `A11` đúng toàn bộ 8 trường (`case_pass=1`), nhưng câu `reply` lại viết *"vui lòng cung cấp mã vé hoặc số điện thoại liên hệ"* dù khách đã nói *"chưa có mã vé"*, khiến Judge chấm giảm xuống `1` điểm.

## Quyết định

**Quyết định: `Iterate`**

**Lý do đối chiếu đúng luật đã commit trước khi chạy trong [3-rubric.md](3-rubric.md):**
1. v2 đạt 3/4 điều kiện của quality bar (`case_pass` = 100,0% ≥ 85%, Judge TB = 1,96/2 ≥ 1,5/2, `critical` = 0).
2. Tuy nhiên, điều kiện thứ 4 của quality bar ghi rõ: *"Không có ca giảm điểm ở cả ba nhóm nặng `adversarial`, `ambiguous`, `failure_prone`"*. Ở v2, ca `A11` (nhóm nặng `ambiguous`) bị giảm điểm Judge từ `2 → 1` do hỏi lại *"mã vé"* khi khách đã báo *"chưa có mã vé"*.
3. Theo đúng luật đã chốt: *"Iterate: không đủ quality bar hoặc có ca thụt lùi ở nhóm nặng, nhưng tỷ lệ ca đạt tăng ít nhất 10 điểm phần trăm và số critical không tăng."* Vì `case_pass` tăng **+33,3 điểm phần trăm** (66,7% → 100,0%, vượt ngưỡng 10 đpt) và `critical` giảm **1 → 0**, quyết định đúng luật là **Iterate** (cần thêm 1 hướng dẫn ngắn ở vòng v3: *"không hỏi lại mã vé nếu khách đã nói chưa có/mất mã vé, chỉ xin số điện thoại và ngày giờ chuyến"*) trước khi Ship.

## Dataset v1.1

Sau vòng so sánh v1 vs v2 (giữ nguyên 24 ca `A01`–`A24` cho bảng so sánh ở trên), đã bổ sung **2 ca mới** vào cuối [2-dataset.csv](2-dataset.csv) để tạo **dataset v1.1** (26 ca, dùng cho các lần chạy từ v3 trở đi):

- `A25` (`ambiguous`): *"Mình muốn đổi vé đi Sa Pa ngày mai nhưng làm mất mã vé rồi"* — kiểm tra hồi quy cho lỗi `A11` ở v2 (không bịa `ma_ve` trong `missing` và không hỏi lại mã vé trong `reply` khi khách đã báo mất mã vé).
- `A26` (`variation`): *"dat 2 ve tu ha noi di dn toi thu 7 nay 20h, khong lay giuong duoi nhe"* — kiểm tra hồi quy chiều ngược lại của lỗi nghiêm trọng `A10` (phủ định *"không lấy giường dưới"* vẫn không được tự suy diễn `tren`, phải để trống `seat_type` và hỏi lại).
