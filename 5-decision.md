# 5 — Improve, Re-measure & Decide

> **So sánh:** App v1 (`prompts/app-v1.md`) ↔ App v2 (`prompts/app-v2.md`)
> **Giữ cố định:** model App GPT-4o · cách chạy 3 lô × 8 ca · cùng 24 ca (dataset v0.3) · rubric v1.0 (`4df4642`) · validator `scripts/validate.py` · prompt Giám khảo `prompts/judge.md`, model Giám khảo GPT-4o
> **Trạng thái:** KHUNG. Mục 1 và 5 đã điền; mục 2–4 điền sau khi chạy v2.

## 1. Thay đổi đã áp dụng

**Cách chọn:** xếp hạng 3 nhóm lỗi trong `4-analysis.md` theo mức nghiêm trọng, tác động dự kiến, công sức và độ mạnh của bằng chứng. Chỉ giữ 2 thay đổi có bằng chứng mạnh nhất.

| Thay đổi | Nghiêm trọng | Tác động dự kiến | Công sức | Bằng chứng | Chọn |
|---|---|---|---|---|---|
| A. `num_tickets` có trẻ em chưa rõ → null | Cao (CF1) | Xóa CF duy nhất của v1, nên có thể đổi quyết định | Thấp (2 câu) | TC09 sai ở 2/2 lần chạy | ✅ |
| B. OUT_OF_SCOPE → `missing_fields=[]` | Thấp | 2 ca, out_of_scope C2 = 2 từ 1/3 lên 3/3 | Rất thấp (1 câu) | 2/2 ca OOS; câu chữ prompt v1 trực tiếp gây ra | ✅ |
| C. > 10 vé → hướng sang kênh đặt đoàn | Trung bình | 1 ca, chỉ C3 | Thấp | 1 ca (TC15) | ❌ để v3; theo dõi bằng TC27 |

**Nội dung sửa (diff prompt v1 → v2):**

| # | Vị trí | Thêm vào v2 | Giả thuyết được kiểm chứng |
|---|---|---|---|
| A | Quy tắc 1 | "Riêng num_tickets: chỉ điền khi khách nói rõ số vé, hoặc số người mà mỗi người đều cần vé. Nếu có trẻ em mà khách chưa nói bé có cần vé/ghế riêng hay không thì để num_tickets là null và hỏi lại. Không tự cộng người lớn với trẻ em." | Lỗi TC09 do prompt **không định nghĩa** "không rõ" với số vé, không phải do model phớt lờ quy tắc "không đoán" |
| B | Dòng `missing_fields` | "Luôn là [] khi status là \"OUT_OF_SCOPE\"" | Lỗi TC19/TC21 do prompt lệch đặc tả §4.2 |

Mọi dòng khác giữ nguyên từng chữ. Lời dặn định dạng lô giống hệt v1 (đã kiểm bằng script).

**Ngưỡng thành công đặt trước khi chạy** (từ `4-analysis.md` §7):
- A: 0 CF; TC09 C1 = 2 và C2 = 2; TC08, TC10, TC11 giữ nguyên đạt
- B: TC19, TC21 C2 = 2; TC20 giữ nguyên
- Không ca nào trong 24 ca mới có CF, không chỉ số nào giảm quá 1 ca (rubric §8)

## 2. So sánh kết quả v1 ↔ v2 (24 ca)

### 2.1 Theo quality bar / tiêu chí

| Chỉ số | Ngưỡng | v1 | v2 | Thay đổi |
|---|---|---|---|---|
| C0 JSON hợp lệ | 100% | 100% | | |
| 4 trường bắt buộc đúng | ≥ 98% | 98,96% | | |
| Ca C1 = 2 | ≥ 90% | 95,83% | | |
| Ca status đúng | ≥ 90% | 95,83% | | |
| R1 ≤ 3 câu hỏi | 100% | 100% | | |
| C3 TB | ≥ 1,7 | 1,88 | | |
| C4 TB | ≥ 1,7 | 2,00 | | |
| C5 TB | ≥ 1,7 | 2,00 | | |
| **Critical failure** | **0** | **1 (TC09)** | | |
| Ca đạt mọi tiêu chí | — | 21/24 | | |

### 2.2 Theo nhóm lỗi

| Nhóm lỗi | Ca | v1 | v2 | Giả thuyết đúng? |
|---|---|---|---|---|
| A. Tự cộng số vé | TC09 | CF1, C1 = 0, C2 = 0 | | |
| B. OOS liệt kê missing_fields | TC19, TC21 | C2 = 1 | | |
| C. > 10 vé khuyên chia lượt (không sửa) | TC15 | C3 = 1 | | (đối chứng: kỳ vọng không đổi) |
| Lỗi mới phát sinh | | — | | |

### 2.3 Theo nhóm tình huống

_(dán bảng "Theo nhóm tình huống" của `results/v2-report.md`, đặt cạnh v1)_

## 3. Ca cần chú ý

| Loại | Ca | Chi tiết |
|---|---|---|
| CF vẫn còn | | |
| Cải thiện | | |
| Suy giảm | | |

_(lấy từ bảng "So sánh với baseline" trong `results/v2-report.md`; đọc lại output từng ca suy giảm trước khi kết luận)_

**4 ca mới v1.1 (chạy bằng v2, không có số liệu v1 để so):**

| Ca | Bảo vệ lỗi | Kết quả v2 | Ghi chú |
|---|---|---|---|
| TC25 | A (biến thể) | | |
| TC26 | B (biến thể) | | |
| TC27 | C (chưa sửa) | | kỳ vọng vẫn trượt C3 |
| TC28 | Sửa A quá tay | | |

## 4. Quyết định

Áp dụng luật rubric §9 theo thứ tự:
1. **Điều kiện chặn:** v2 còn CF không? Có CF **mới** ở ca mà v1 không có không? → _(điền)_
2. **Regression:** có chỉ số nào giảm quá 1 ca so với v1 không? → _(điền)_
3. **Quality bar:** v2 đạt đủ 9 ngưỡng không? → _(điền)_

> **Quyết định: Ship / Iterate / Revert** — _(lý do, dẫn luật)_

**Giới hạn của quyết định:** n = 24, mỗi phiên bản chạy 1 lần; Giám khảo cùng họ model với App; v1 và vibe check từng cho kết quả khác nhau ở cùng một ca (TC22). _(bổ sung nếu có)_

## 5. Dataset bổ sung (v1.1)

4 ca regression mới, chi tiết trong `2-dataset-review.md` §10:

| Ca | Loại lỗi bảo vệ | Nguồn |
|---|---|---|
| TC25 | Tự cộng người lớn + trẻ em → READY (CF1) | Nhóm A / TC09 |
| TC26 | OUT_OF_SCOPE điền trường / liệt kê missing_fields | Nhóm B / TC19, TC21 |
| TC27 | > 10 vé, khuyên chia lượt thay vì kênh đặt đoàn | Nhóm C / TC15 |
| TC28 | Sửa A quá tay: trẻ em đã rõ ghế riêng vẫn bị null | Rủi ro mới do prompt v2 |

Từ v2 trở đi, mọi prompt mới phải chạy trên cả 28 ca.

## 6. Việc tiếp theo

_(điền sau quyết định: VD v3 sửa Nhóm C, chạy lặp ≥ 2 lần mỗi phiên bản, đổi model Giám khảo)_
