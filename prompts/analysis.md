# Prompt phân tích lỗi (chặng 4)

> Dùng trong **Chat Trợ lý**, không dùng Chat App hay Chat Giám khảo. Chỉ chạy **sau khi** Giám khảo đã được kiểm chứng (khớp ≥ 6/8, không lệch critical) và mọi cờ CF đã được người xác nhận.
> Dán prompt dưới đây, kèm 4 khối dữ liệu: `results/v1-report.md`, `results/v1-scores.csv`, `prompts/app-v1.md` (system prompt) và `3-rubric.md` mục 6 + 8.
> Kết quả AI trả về chỉ là **bản nháp**. Người phải mở lại 3 ca đại diện mỗi nhóm lỗi (xem mục 5 trong `4-analysis.md`) trước khi đưa vào báo cáo.

```text
Bạn là chuyên gia phân tích lỗi cho một bộ eval AI. Hệ thống được đánh giá: trợ lý trích thông tin đặt vé xe khách từ tin nhắn tiếng Việt, trả JSON 10 trường và một câu reply.

Dữ liệu tôi gửi kèm:
(1) Báo cáo tự động: quality bar, bảng theo tiêu chí, bảng theo nhóm, danh sách ca không đạt
(2) Bảng điểm từng ca (scores.csv): wrong_fields, out_status/gt_status, rule_flags, cf_final, c3-c5, judge_reason
(3) System prompt App v1
(4) Định nghĩa critical failure và quality bar

Yêu cầu, viết tiếng Việt, giữ thuật ngữ kỹ thuật tiếng Anh:
1. Tóm tắt v1 đạt hay chưa đạt từng ngưỡng quality bar. Chỉ dùng số trong dữ liệu, không tự tính lại khác đi.
2. Liệt kê RIÊNG các critical failure: mã ca, mã CF, điều đã xảy ra, hậu quả cho khách.
3. Gom các ca không đạt thành ÍT NHẤT 3 nhóm lỗi lặp lại. Mỗi nhóm có:
   - Tên nhóm (mô tả hành vi quan sát được, không phải nguyên nhân)
   - Mã ca thuộc nhóm, số ca, nhóm tình huống (category) liên quan
   - Bằng chứng: trích trường sai hoặc câu reply cụ thể từ dữ liệu
   - Mức độ nghiêm trọng: Cao (đặt sai vé, bịa, an toàn) / Trung bình (khách phải nhắn lại) / Thấp (trải nghiệm)
   - Giả thuyết nguyên nhân, GHI RÕ là giả thuyết. Đối chiếu với system prompt: prompt có hướng dẫn điều này không? Nếu có mà vẫn sai thì nguyên nhân có thể ở cách model ưu tiên hướng dẫn, không phải do thiếu hướng dẫn
   - Ca nào trong nhóm có thể là lỗi ground truth chứ không phải lỗi App (nếu có)
4. Tách rõ ba lớp: DỮ KIỆN (số liệu, output) / MẪU LẶP LẠI / GIẢ THUYẾT. Không trình bày giả thuyết như kết luận.
5. Đề xuất tối đa 3 hướng sửa, xếp theo ưu tiên (critical trước). Mỗi hướng nêu: hành vi cần thay đổi, ca dùng để kiểm lại, tiêu chí phải cải thiện, ngưỡng đạt ở vòng sau.

Không bịa mã ca hay số liệu không có trong dữ liệu. Nếu dữ liệu không đủ để kết luận, nói rõ.
```
