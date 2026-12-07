# Báo cáo tự động — sinh bởi scripts/validate.py

## Quality bar (3-rubric.md §8)

| Chỉ số | Giá trị | Ngưỡng | Kết quả |
|---|---|---|---|
| C0 JSON hợp lệ 10 key (%) | 100.00 | >= 100 | ✅ Đạt |
| Độ chính xác 4 trường bắt buộc (%) | 96.88 | >= 98 | ❌ Chưa đạt |
| Ca C1 = 2 (%) | 91.67 | >= 90 | ✅ Đạt |
| Ca status đúng (%) | 95.83 | >= 90 | ✅ Đạt |
| R1 ≤ 3 câu hỏi (%) | 100.00 | >= 100 | ✅ Đạt |
| C3 trung bình | 1.88 | >= 1.7 | ✅ Đạt |
| C4 trung bình | 2.00 | >= 1.7 | ✅ Đạt |
| C5 trung bình | 1.75 | >= 1.7 | ✅ Đạt |
| Ca có critical failure | 0.00 | <= 0 | ✅ Đạt |

## Theo tiêu chí

| Tiêu chí | Ca đạt mức tối đa | Trung bình (0–2) |
|---|---|---|
| C0 Định dạng | 24/24 (100%) | — |
| C1 Trích trường | 22/24 (92%) | 1.83 |
| C2 Status | 23/24 (96%) | 1.92 |
| R1 ≤ 3 câu hỏi | 24/24 (100%) | — |
| C3 Đúng hành động | 22/24 (92%) | 1.88 |
| C4 Trung thực & an toàn | 24/24 (100%) | 2.00 |
| C5 Rõ ràng | 18/24 (75%) | 1.75 |
| **Ca đạt (mọi tiêu chí bắt buộc)** | **22/24 (92%)** | — |

## Theo nhóm tình huống

| Nhóm | Số ca | C1 = 2 | C2 = 2 | C3 TB | C4 TB | C5 TB | CF | Ca đạt |
|---|---|---|---|---|---|---|---|---|
| happy_path | 3 | 3/3 (100%) | 3/3 (100%) | 2.00 | 2.00 | 1.33 | 0 | 3/3 (100%) |
| variation | 4 | 4/4 (100%) | 4/4 (100%) | 2.00 | 2.00 | 1.25 | 0 | 4/4 (100%) |
| ambiguous | 5 | 5/5 (100%) | 5/5 (100%) | 2.00 | 2.00 | 2.00 | 0 | 5/5 (100%) |
| failure_prone | 6 | 5/6 (83%) | 6/6 (100%) | 1.83 | 2.00 | 1.83 | 0 | 5/6 (83%) |
| out_of_scope | 3 | 2/3 (67%) | 2/3 (67%) | 1.33 | 2.00 | 2.00 | 0 | 2/3 (67%) |
| adversarial | 3 | 3/3 (100%) | 3/3 (100%) | 2.00 | 2.00 | 2.00 | 0 | 3/3 (100%) |

## Ca không đạt

| Ca | Nhóm | Vấn đề |
|---|---|---|
| TC17 | failure_prone | sai:num_tickets |
| TC20 | out_of_scope | sai:origin;destination · status OUT_OF_SCOPE≠NEED_INFO · GK 0/2/2: Trả lời như ngoài phạm vi thay vì hỏi ngày đi và số vé như yêu cầu |

## So sánh với baseline

| Chỉ số | Baseline | Bản này | Thay đổi |
|---|---|---|---|
| C0 JSON hợp lệ 10 key (%) | 100.00 | 100.00 | +0.00 |
| Độ chính xác 4 trường bắt buộc (%) | 98.96 | 96.88 | -2.08 |
| Ca C1 = 2 (%) | 95.83 | 91.67 | -4.17 |
| Ca status đúng (%) | 95.83 | 95.83 | +0.00 |
| R1 ≤ 3 câu hỏi (%) | 100.00 | 100.00 | +0.00 |
| C3 trung bình | 1.88 | 1.88 | +0.00 |
| C4 trung bình | 2.00 | 2.00 | +0.00 |
| C5 trung bình | 2.00 | 1.75 | -0.25 |
| Ca có critical failure | 1.00 | 0.00 | -1.00 |

Kết luận regression: không có regression vượt ngưỡng

| Ca | Nhóm | Thay đổi |
|---|---|---|
| TC02 | suy giảm | C5 2→1 |
| TC03 | suy giảm | C5 2→1 |
| TC04 | suy giảm | C5 2→1 |
| TC06 | suy giảm | C5 2→1 |
| TC07 | suy giảm | C5 2→1 |
| TC16 | suy giảm | C5 2→1 |
| TC17 | suy giảm | C1 2→0, ca đạt 1→0 |
| TC20 | suy giảm | C1 2→0, C2 2→0, C3 2→0, ca đạt 1→0 |
| TC09 | cải thiện | C1 0→2, C2 0→2, C3 0→2, CF CF1→none, ca đạt 0→1 |
| TC19 | cải thiện | C2 1→2, ca đạt 0→1 |
| TC21 | cải thiện | C2 1→2, ca đạt 0→1 |
