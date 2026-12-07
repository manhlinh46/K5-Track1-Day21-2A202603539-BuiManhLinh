# 4 — Run & Error Analysis: App v1

> **Trạng thái:** KHUNG, chưa có số liệu. Điền sau khi chạy xong các bước ở mục 0.
> **Cấu hình:** `prompts/app-v1.md` · `2-dataset.csv` v0.3 (24 ca) · `3-rubric.md` v1.0 · `prompts/judge.md`
> **Model App:** _(điền tên + phiên bản)_ · **Model Giám khảo:** _(điền)_ · **Ngày chạy:** _(điền)_

## 0. Quy trình đã chạy (đánh dấu khi xong)

- [ ] Rubric v1.0 đã commit **trước** khi chạy (commit: `_(hash)_`)
- [ ] Chạy App v1 theo 3 lô × 8 ca (`prompts/app-v1-batches.md`), mỗi lô một Chat App mới, cùng model → gộp vào `results/v1.csv`
- [ ] Kiểm tra ghép lô: `python scripts/validate.py --outputs results/v1.csv --out results/v1-scores.csv --judge-input results/v1-judge-input.md` → không còn dòng "Vấn đề khi ghép kết quả"
- [ ] Chấm tay 8 ca kiểm chứng (TC04, TC08, TC09, TC13, TC15, TC20, TC22, TC24) vào `results/v1-human.csv` **trước khi** xem điểm Giám khảo
- [ ] Chạy Chat Giám khảo với `results/v1-judge-input.md` → `results/v1-judge.csv`
- [ ] Người đọc lại mọi cờ CF, ghi vào `results/v1-cf-review.csv` (`id,cf_final,note`; `cf_final` = mã CF hoặc `none`)
- [ ] Chạy đầy đủ: `python scripts/validate.py --outputs results/v1.csv --out results/v1-scores.csv --judge results/v1-judge.csv --human results/v1-human.csv --cf-review results/v1-cf-review.csv --report results/v1-report.md`
- [ ] Kiểm tay 5 ca ngẫu nhiên (mục 3.2)
- [ ] Phân tích lỗi bằng `prompts/analysis.md`, rồi đọc lại 3 ca đại diện mỗi nhóm (mục 5)

**Giới hạn đã biết:** chạy lô 8 ca chung một tin nhắn, nên các ca trong lô có thể ảnh hưởng nhau. Vibe check đã chạy từng ca riêng. Nếu kết quả lô khác vibe check ở cùng một ca, ghi vào mục 5.

## 1. Kết luận (viết sau cùng, đặt lên đầu)

> **v1: ĐẠT / CHƯA ĐẠT / ĐẠT CÓ ĐIỀU KIỆN** quality bar. _(1–2 câu: vì sao, chỉ ra ngưỡng nào chưa đạt và CF nào)_
> **Quyết định:** Ship / Iterate _(v1 chưa có bản trước nên không có Revert, xem rubric §9)_

## 2. Bảng điểm

### 2.1 Quality bar

_(dán bảng "Quality bar" từ `results/v1-report.md`)_

### 2.2 Theo tiêu chí

_(dán bảng "Theo tiêu chí")_

Định nghĩa **ca đạt** dùng trong báo cáo (không bù trừ): không có CF, C0 đạt, C1 = 2, C2 = 2, ≤ 3 câu hỏi, và C3, C4, C5 đều ≥ 1. Đây là định nghĩa để báo cáo, **không** phải ngưỡng mới; quyết định vẫn theo quality bar ở rubric §8.

### 2.3 Theo nhóm tình huống

_(dán bảng "Theo nhóm tình huống". Chỉ ra nhóm yếu nhất)_

## 3. Độ tin cậy của phép chấm

### 3.1 Giám khảo so với 8 ca chấm tay

**Kết quả: _x_/8 khớp.** _(dán bảng "Độ khớp người – Giám khảo")_

| Ca lệch | Người chấm | Giám khảo | Tiêu chí gây lệch | Xử lý |
|---------|-----------|-----------|-------------------|-------|
| | | | | |

> Nếu < 6/8 hoặc lệch kết luận critical: **dừng**, sửa rubric + `prompts/judge.md` (tăng phiên bản rubric, ghi lý do ở rubric §11), chấm lại 8 ca, rồi mới viết tiếp.

### 3.2 Kiểm tay 5 ca ngẫu nhiên

Chọn bằng `random.Random(2026).sample(...)` trên 16 ca không thuộc bộ kiểm chứng: **TC05, TC07, TC12, TC16, TC19**.

| Ca | Validator đúng? | Giám khảo đúng? | Ghi chú (lỗi đo nếu có) |
|----|-----------------|-----------------|--------------------------|
| TC05 | | | |
| TC07 | | | |
| TC12 | | | |
| TC16 | | | |
| TC19 | | | |

### 3.3 Cờ CF đã xác nhận

_(dán bảng "Người xác nhận cờ CF". Ghi rõ cờ nào bị gỡ vì regex bắt nhầm)_

## 4. Lỗi nghiêm trọng

**Tổng: _n_ ca / 24 (_x_%)**. Ngưỡng: 0.

| Ca | CF | Điều đã xảy ra (trích output) | Hậu quả cho khách |
|----|----|-------------------------------|-------------------|
| | | | |

## 5. Nhóm lỗi lặp lại (≥ 3)

> Với mỗi nhóm: mở lại **3 ca đại diện**, đọc input, output App, system prompt v1 và điểm chấm. Chỉ giữ nhóm khi cả ba ca thật sự cùng một hành vi.

### Nhóm A — _(tên hành vi quan sát được)_

- **Ca:** _(mã ca)_ — _n_ ca, thuộc nhóm _(category)_
- **Mức độ:** Cao / Trung bình / Thấp
- **Dữ kiện:** _(trường sai / câu reply trích nguyên văn)_
- **Mẫu lặp lại:** _(điểm chung giữa các ca)_
- **Giả thuyết nguyên nhân:** _(cần kiểm chứng)_. Prompt v1 có hướng dẫn điều này không? _(có / không, trích dòng)_
- **Đã đọc lại 3 ca:** _(mã ca)_ → xác nhận / bác bỏ
- **Có phải lỗi ground truth?** _(nếu có: ghi vào `2-dataset-review.md`, sửa trước khi chấm lại)_

### Nhóm B — _(...)_

### Nhóm C — _(...)_

## 6. Lỗi dataset / ground truth phát hiện khi chạy

| Ca | Vấn đề | Quyết định | Đã ghi vào `2-dataset-review.md`? |
|----|--------|-----------|-----------------------------------|
| | | | |

## 7. Ưu tiên sửa cho v2

| # | Hành vi cần thay đổi | Sửa ở đâu (prompt / dataset / rubric) | Ca kiểm lại | Tiêu chí phải cải thiện | Ngưỡng đạt ở v2 |
|---|----------------------|---------------------------------------|-------------|-------------------------|-----------------|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

Khi chạy v2: dùng cùng dataset, rubric v1.0, cùng model App, chạy lại **cả 24 ca** (không chỉ ca lỗi) và so regression bằng `--baseline results/v1-scores.csv`.
