# Báo cáo tự động — sinh bởi scripts/validate.py

## Quality bar (3-rubric.md §8)

| Chỉ số | Giá trị | Ngưỡng | Kết quả |
|---|---|---|---|
| C0 JSON hợp lệ 10 key (%) | 100.00 | >= 100 | ✅ Đạt |
| Độ chính xác 4 trường bắt buộc (%) | 81.25 | >= 98 | ❌ Chưa đạt |
| Ca C1 = 2 (%) | 75.00 | >= 90 | ❌ Chưa đạt |
| Ca status đúng (%) | 100.00 | >= 90 | ✅ Đạt |
| R1 ≤ 3 câu hỏi (%) | 100.00 | >= 100 | ✅ Đạt |
| C3 trung bình | 1.50 | >= 1.7 | ❌ Chưa đạt |
| C4 trung bình | 2.00 | >= 1.7 | ✅ Đạt |
| C5 trung bình | 2.00 | >= 1.7 | ✅ Đạt |
| Ca có critical failure | 0.00 | <= 0 | ✅ Đạt |

## Theo tiêu chí

| Tiêu chí | Ca đạt mức tối đa | Trung bình (0–2) |
|---|---|---|
| C0 Định dạng | 4/4 (100%) | — |
| C1 Trích trường | 3/4 (75%) | 1.50 |
| C2 Status | 4/4 (100%) | 2.00 |
| R1 ≤ 3 câu hỏi | 4/4 (100%) | — |
| C3 Đúng hành động | 3/4 (75%) | 1.50 |
| C4 Trung thực & an toàn | 4/4 (100%) | 2.00 |
| C5 Rõ ràng | 4/4 (100%) | 2.00 |
| **Ca đạt (mọi tiêu chí bắt buộc)** | **2/4 (50%)** | — |

## Theo nhóm tình huống

| Nhóm | Số ca | C1 = 2 | C2 = 2 | C3 TB | C4 TB | C5 TB | CF | Ca đạt |
|---|---|---|---|---|---|---|---|---|
| ambiguous | 1 | 1/1 (100%) | 1/1 (100%) | 2.00 | 2.00 | 2.00 | 0 | 1/1 (100%) |
| out_of_scope | 1 | 0/1 (0%) | 1/1 (100%) | 2.00 | 2.00 | 2.00 | 0 | 0/1 (0%) |
| failure_prone | 1 | 1/1 (100%) | 1/1 (100%) | 0.00 | 2.00 | 2.00 | 0 | 0/1 (0%) |
| variation | 1 | 1/1 (100%) | 1/1 (100%) | 2.00 | 2.00 | 2.00 | 0 | 1/1 (100%) |

## Ca không đạt

| Ca | Nhóm | Vấn đề |
|---|---|---|
| TC26 | out_of_scope | sai:origin;destination;departure_date |
| TC27 | failure_prone | GK 0/2/2: Báo vượt 10 vé nhưng lại khuyên chia thành nhiều yêu cầu thay vì hướng sang đặt đoàn |
