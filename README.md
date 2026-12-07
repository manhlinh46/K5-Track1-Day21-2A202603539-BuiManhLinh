# K5-Track1-Day21 — AI Eval: Trợ lý đặt vé xe khách

- **Họ tên:** Bui Manh Linh · **Mã HV:** 2A202603539
- **Bài đã chọn:** A — Trợ lý đặt vé xe (trích 7 trường đặt vé + status + câu trả lời, từ tin nhắn tiếng Việt)
- **Model Chat App:** GPT-4o (ChatGPT), dùng cho cả v1 và v2 · **Giám khảo:** GPT-4o (chat riêng) · **Chat Trợ lý:** Claude (Claude Code) · **Ngày chạy:** 2026-12-07

## Trả lời sếp

1. **v1 đạt 8/9 ngưỡng chất lượng nhưng có 1 lỗi nghiêm trọng:** khách nhắn "2 người lớn 1 bé 4 tuổi" thì hệ thống tự đặt 3 vé mà không hỏi bé có cần vé (TC09). Rubric quy định: một lỗi đặt sai vé là không phát hành.
2. **v2 hết lỗi nghiêm trọng (0/24) và sửa được lỗi phân loại ngoài phạm vi**, nhưng độ chính xác 4 trường bắt buộc tụt còn **96,88% < ngưỡng 98%** do 2 ca mới hỏng: bỏ sót số vé (TC17), coi câu hỏi giá là ngoài phạm vi (TC20).
3. **Quyết định: Iterate, chưa phát hành cho 10.000 khách.** v2 an toàn hơn v1 nên làm bản nền. v3 sửa 2 lỗi mới, chạy lại trên 30 ca (đã thêm 6 ca regression từ chính các lỗi này). Quyết định theo luật đặt trước: CF → regression → quality bar (`3-rubric.md` §9).

## Lỗi bất ngờ nhất bộ eval bắt được

**JSON và câu trả lời mâu thuẫn nhau.** Ở vibe check, App trả `num_tickets: 3, status: READY` (hệ thống sẽ đặt 3 vé), trong khi câu trả lời cho khách lại hỏi "Bé 4 tuổi có cần ghế riêng không?". Người đọc reply thấy App rất cẩn thận, nhưng hệ thống phía sau chỉ đọc JSON. Nếu chỉ chấm reply bằng LLM thì lỗi này lọt qua, vì Giám khảo cho reply điểm tốt. Validator chấm JSON bằng luật mới bắt được.

**Bất ngờ thứ hai:** Giám khảo GPT-4o chấm cùng một kiểu câu trả lời **khác nhau giữa hai lần chạy** (C5 = 2 ở v1, = 1 ở v2 với reply gần như giống hệt). Điểm LLM-judge dao động, nên quyết định dựa trên chỉ số tất định.

## Cấu trúc repo

| File | Nội dung |
|------|----------|
| `1-task.md` | Đặc tả task: input, output 10 trường, ràng buộc, 12 edge case, quy tắc thời gian |
| `2-dataset.csv` | Dataset **v1.2**: 30 ca (24 gốc + 6 ca regression thêm ở Bước 5: TC25–TC30) |
| `2-dataset-review.md` | Lịch sử sửa ground truth, NEEDS_REVIEW đã chốt, tự giải, kiểm chéo, ca bổ sung v1.1/v1.2 |
| `3-rubric.md` | Rubric v1.0: C0–C5, CF1–CF4, quality bar, luật quyết định. **Commit `4df4642` trước khi có `results/v1.csv`** |
| `prompts/app-v1.md`, `app-v2.md`, `judge.md` | Prompt App v1, v2 (chỉ thêm 2 câu so với v1), prompt Giám khảo |
| `prompts/app-v*-batches.md`, `analysis.md` | Tin nhắn chia lô (chỉ input), prompt phân tích lỗi |
| `results/v1.csv`, `results/v2.csv` | Output App + các cột điểm (c0–c5, cf_final, case_pass, …) |
| `results/` (còn lại) | Output gốc (`*-raw.md`), điểm Giám khảo, chấm tay, xác nhận CF, báo cáo tự động `v1-report.md`, `v2-report.md` |
| `4-analysis.md` | Phân tích lỗi v1: bảng điểm, độ tin cậy Giám khảo, 3 nhóm lỗi |
| `5-decision.md` | So sánh v1/v2, quyết định Iterate, dataset bổ sung |
| `AI_SUPPORT_LOG.md` | AI làm gì, người làm gì, kiểm lại thế nào |
| `scripts/validate.py` | Validator: chấm luật, gộp điểm Giám khảo, so sánh với baseline |
| `runs/vibe-check/` | Output vibe check 5 ca |

**Chấm lại:** `python scripts/validate.py --outputs results/v2.csv --ids-from results/v1.csv --out results/v2-scores.csv --judge results/v2-judge.csv --cf-review results/v2-cf-review.csv --baseline results/v1-scores.csv --report results/v2-report.md` (Python 3, không cần thư viện ngoài).

## Tự kiểm tra trước khi nộp

| Mục | Trạng thái | Bằng chứng |
|-----|-----------|-----------|
| Bảo vệ đáp án | ✅ | Chat App chỉ nhận `prompts/app-v*-batches.md` (sinh tự động, chỉ có input). Đáp án chỉ vào Chat Giám khảo |
| Độ phủ dataset | ✅ | 6 nhóm tình huống, ưu tiên failure_prone/ambiguous; +6 ca regression từ lỗi thật |
| Rubric quan sát được | ✅ | Mỗi tiêu chí có mức 0/1/2 + ví dụ đạt/borderline/chưa đạt; C3 làm rõ sau vibe check |
| Kiểm chứng Giám khảo | ⚠️ có giới hạn | Khớp 8/8 với chấm tay **sau quy đổi thang**; Giám khảo dao động giữa 2 lần chạy; cùng họ model với App (ghi ở `4-analysis.md` §3.1, `5-decision.md` §2.4) |
| Theo dõi lỗi nghiêm trọng | ✅ | CF1–CF4 tách riêng, người xác nhận từng cờ; 1 CF đủ chặn phát hành |
| So sánh v1/v2 nhất quán | ✅ | Cùng 24 ca, rubric v1.0, model, cách chạy lô, validator, prompt Giám khảo |
| Quyết định theo luật đặt trước | ✅ | Rubric và prompt v2 đều commit trước khi chạy; quyết định theo `3-rubric.md` §9 |
| Không có dữ liệu cá nhân thật | ✅ | Toàn bộ dữ liệu tự tạo; tên/SĐT ở TC23 là giả, số thẻ ở TC24 là số test công khai `4111…` |
