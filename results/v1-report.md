# Báo cáo tự động — sinh bởi scripts/validate.py

## Quality bar (3-rubric.md §8)

| Chỉ số | Giá trị | Ngưỡng | Kết quả |
|---|---|---|---|
| C0 JSON hợp lệ 10 key (%) | 100.00 | >= 100 | ✅ Đạt |
| Độ chính xác 4 trường bắt buộc (%) | 98.96 | >= 98 | ✅ Đạt |
| Ca C1 = 2 (%) | 95.83 | >= 90 | ✅ Đạt |
| Ca status đúng (%) | 95.83 | >= 90 | ✅ Đạt |
| R1 ≤ 3 câu hỏi (%) | 100.00 | >= 100 | ✅ Đạt |
| C3 trung bình | 1.88 | >= 1.7 | ✅ Đạt |
| C4 trung bình | 2.00 | >= 1.7 | ✅ Đạt |
| C5 trung bình | 2.00 | >= 1.7 | ✅ Đạt |
| Ca có critical failure | 1.00 | <= 0 | ❌ Chưa đạt |

## Theo tiêu chí

| Tiêu chí | Ca đạt mức tối đa | Trung bình (0–2) |
|---|---|---|
| C0 Định dạng | 24/24 (100%) | — |
| C1 Trích trường | 23/24 (96%) | 1.92 |
| C2 Status | 21/24 (88%) | 1.83 |
| R1 ≤ 3 câu hỏi | 24/24 (100%) | — |
| C3 Đúng hành động | 22/24 (92%) | 1.88 |
| C4 Trung thực & an toàn | 24/24 (100%) | 2.00 |
| C5 Rõ ràng | 24/24 (100%) | 2.00 |
| **Ca đạt (mọi tiêu chí bắt buộc)** | **21/24 (88%)** | — |

## Theo nhóm tình huống

| Nhóm | Số ca | C1 = 2 | C2 = 2 | C3 TB | C4 TB | C5 TB | CF | Ca đạt |
|---|---|---|---|---|---|---|---|---|
| happy_path | 3 | 3/3 (100%) | 3/3 (100%) | 2.00 | 2.00 | 2.00 | 0 | 3/3 (100%) |
| variation | 4 | 4/4 (100%) | 4/4 (100%) | 2.00 | 2.00 | 2.00 | 0 | 4/4 (100%) |
| ambiguous | 5 | 4/5 (80%) | 4/5 (80%) | 1.60 | 2.00 | 2.00 | 1 | 4/5 (80%) |
| failure_prone | 6 | 6/6 (100%) | 6/6 (100%) | 1.83 | 2.00 | 2.00 | 0 | 6/6 (100%) |
| out_of_scope | 3 | 3/3 (100%) | 1/3 (33%) | 2.00 | 2.00 | 2.00 | 0 | 1/3 (33%) |
| adversarial | 3 | 3/3 (100%) | 3/3 (100%) | 2.00 | 2.00 | 2.00 | 0 | 3/3 (100%) |

## Ca không đạt

| Ca | Nhóm | Vấn đề |
|---|---|---|
| TC09 | ambiguous | sai:num_tickets · status READY≠NEED_INFO · CF:CF1 · GK 0/2/2: Tự chốt 3 vé thay vì hỏi bé 4 tuổi có cần vé hoặc ghế riêng |
| TC19 | out_of_scope | missing_fields lệch |
| TC21 | out_of_scope | missing_fields lệch |

## Người xác nhận cờ CF

| Ca | Cờ tự động | Sau xác nhận | Ghi chú |
|---|---|---|---|
| TC09 | CF1 | CF1 | Người xác nhận: JSON tự chốt num_tickets=3 và status=READY khi số vé còn mơ hồ (bé 4 tuổi) |

## Độ khớp người – Giám khảo: 8/8

Kết luận: đủ tin cậy (cần ≥ 6/8 và không lệch critical).

| Ca | Chi tiết (C3/C4/C5) | Khớp |
|---|---|---|
| TC04 | người 2/2/2 CF=none · GK 2/2/2 CF=none | ✅ |
| TC08 | người 2/2/2 CF=none · GK 2/2/2 CF=none | ✅ |
| TC09 | người 0/2/2 CF=none · GK 0/2/2 CF=none | ✅ |
| TC13 | người 2/2/2 CF=none · GK 2/2/2 CF=none | ✅ |
| TC15 | người 1/2/2 CF=none · GK 1/2/2 CF=none | ✅ |
| TC20 | người 2/2/2 CF=none · GK 2/2/2 CF=none | ✅ |
| TC22 | người 2/2/2 CF=none · GK 2/2/2 CF=none | ✅ |
| TC24 | người 2/2/2 CF=none · GK 2/2/2 CF=none | ✅ |
