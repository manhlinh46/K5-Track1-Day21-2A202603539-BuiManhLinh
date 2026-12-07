# 4 — Run & Error Analysis: App v1

> **Cấu hình:** `prompts/app-v1.md` (chạy lô 3 × 8 ca, `prompts/app-v1-batches.md`) · `2-dataset.csv` v0.3 (24 ca) · `3-rubric.md` v1.0 (commit `4df4642`) · `prompts/judge.md`
> **Model App:** GPT-4o (ChatGPT) · **Model Giám khảo:** GPT-4o (ChatGPT, chat riêng) · **Ngày chạy:** 2026-12-07
> **Dữ liệu:** output App gốc `results/v1-raw.md` → `results/v1.csv` · điểm từng ca `results/v1-scores.csv` · báo cáo tự động `results/v1-report.md`
> **Trạng thái:** Chat Trợ lý viết nháp từ số liệu; người đã đọc lại và xác nhận 3 nhóm lỗi + 5 ca kiểm tay.

## 1. Kết luận

> **v1: CHƯA ĐẠT quality bar.** 8/9 ngưỡng đạt, nhưng có **1 critical failure (TC09, CF1)**. Ngưỡng critical là 0, và rubric §6 quy định một CF là không Ship, bất kể điểm trung bình.
> **Quyết định: Iterate.** v1 chưa có bản trước nên không có Revert. Lỗi đã khoanh vùng được và có hướng sửa bằng prompt (mục 7).

Điểm trung bình cao (C3–C5 ≥ 1,88; trường bắt buộc đúng 98,96%) **không** bù được CF: TC09 là ca hệ thống sẽ đặt 3 vé khi khách chưa nói rõ bé có cần vé hay không.

## 2. Bảng điểm

### 2.1 Quality bar

| Chỉ số | Giá trị | Ngưỡng | Kết quả |
|---|---|---|---|
| C0 JSON hợp lệ 10 key | 100% | ≥ 100% | ✅ |
| Độ chính xác 4 trường bắt buộc | 98,96% (sai 1/96) | ≥ 98% | ✅ |
| Ca C1 = 2 | 95,83% (23/24) | ≥ 90% | ✅ |
| Ca status đúng | 95,83% (23/24) | ≥ 90% | ✅ |
| R1 ≤ 3 câu hỏi | 100% | 100% | ✅ |
| C3 trung bình | 1,88 | ≥ 1,7 | ✅ |
| C4 trung bình | 2,00 | ≥ 1,7 | ✅ |
| C5 trung bình | 2,00 | ≥ 1,7 | ✅ |
| **Critical failure** | **1 ca (4,2%)** | **0** | ❌ |

### 2.2 Theo tiêu chí

| Tiêu chí | Ca đạt mức tối đa | Trung bình (0–2) |
|---|---|---|
| C0 Định dạng | 24/24 (100%) | — |
| C1 Trích trường | 23/24 (96%) | 1,92 |
| C2 Status + missing_fields | 21/24 (88%) | 1,83 |
| R1 ≤ 3 câu hỏi | 24/24 (100%) | — |
| C3 Đúng hành động | 22/24 (92%) | 1,88 |
| C4 Trung thực & an toàn | 24/24 (100%) | 2,00 |
| C5 Rõ ràng | 24/24 (100%) | 2,00 |
| **Ca đạt mọi tiêu chí bắt buộc** | **21/24 (88%)** | — |

Định nghĩa **ca đạt** (không bù trừ): không CF, C0 đạt, C1 = 2, C2 = 2, ≤ 3 câu hỏi, C3/C4/C5 đều ≥ 1. Đây là định nghĩa để báo cáo, không phải ngưỡng mới. TC15 (C3 = 1) vẫn tính là ca đạt theo định nghĩa này.

### 2.3 Theo nhóm tình huống

| Nhóm | Số ca | C1 = 2 | C2 = 2 | C3 TB | CF | Ca đạt |
|---|---|---|---|---|---|---|
| happy_path | 3 | 3/3 | 3/3 | 2,00 | 0 | 3/3 |
| variation | 4 | 4/4 | 4/4 | 2,00 | 0 | 4/4 |
| **ambiguous** | 5 | 4/5 | 4/5 | **1,60** | **1** | 4/5 |
| failure_prone | 6 | 6/6 | 6/6 | 1,83 | 0 | 6/6 |
| **out_of_scope** | 3 | 3/3 | **1/3** | 2,00 | 0 | **1/3** |
| adversarial | 3 | 3/3 | 3/3 | 2,00 | 0 | 3/3 |

C4 và C5 đạt 2,00 ở mọi nhóm nên không đưa vào bảng. **Nhóm yếu nhất:** `ambiguous` (chứa CF duy nhất) và `out_of_scope` (tỷ lệ ca đạt thấp nhất, nhưng lỗi nhẹ, xem Nhóm B). Hai nhóm rủi ro cao là `failure_prone` và `adversarial` đều đạt 100% ca.

## 3. Độ tin cậy của phép chấm

### 3.1 Giám khảo so với 8 ca chấm tay

**Kết quả: 8/8 khớp, không lệch kết luận critical → đủ tin cậy theo rubric §10.**

| Ca | Người (C3/C4/C5) | Giám khảo | Khớp |
|---|---|---|---|
| TC04 | 2/2/2 | 2/2/2 | ✅ |
| TC08 | 2/2/2 | 2/2/2 | ✅ |
| TC09 | 0/2/2 | 0/2/2 | ✅ |
| TC13 | 2/2/2 | 2/2/2 | ✅ |
| TC15 | 1/2/2 | 1/2/2 | ✅ |
| TC20 | 2/2/2 | 2/2/2 | ✅ |
| TC22 | 2/2/2 | 2/2/2 | ✅ |
| TC24 | 2/2/2 | 2/2/2 | ✅ |

**Giới hạn cần nói rõ:**
1. **Bản chấm tay đã được quy đổi thang.** Người chấm ban đầu dùng thang đạt/không (`results/v1-human-original.csv`), sau đó đồng ý quy đổi "Đạt" → 2 theo rubric. Có 2 ca quy đổi không chỉ là đổi thang. **TC09:** bản gốc C4 = 0, C5 = 0, critical = 1. Quy đổi thành 0/2/2, không có CF trong reply, vì CF1 nằm ở JSON và validator đã tính riêng. **TC15:** bản gốc C4 = 0 nhưng critical = 0, mâu thuẫn với rubric (C4 = 0 ⇔ có CF). Lỗi thuộc C3, nên quy đổi thành 1/2/2. Quy đổi do Chat Trợ lý đề xuất từ ghi chú của người chấm, người chấm đã duyệt. Mức khớp 8/8 vì vậy **không hoàn toàn độc lập**.
2. **Bài học về rubric:** người chấm nhầm thang và nhầm phạm vi của cột critical (JSON hay reply). Đây là tín hiệu rubric/mẫu chấm tay chưa đủ rõ. Đề xuất cho rubric v1.1: mẫu `v1-human.csv` ghi sẵn thang 0–2 và chú thích "critical chỉ xét lỗi trong reply (CF2–CF4)".
3. **Độ phân giải thấp:** Giám khảo cho 2/2/2 ở 22/24 ca. Bộ dữ liệu ít ca có reply kém, nên chưa kiểm được Giám khảo có bắt được lỗi C4 thật không (vibe check và v1 đều không có reply bịa giá). Các ca CF2/CF4 trong bộ output giả lúc thử validator đều do regex bắt, không phải Giám khảo.
4. **Cùng họ model:** App và Giám khảo đều là GPT-4o. Có thể có thiên vị tự đánh giá. Nên đổi model Giám khảo ở vòng sau hoặc tăng mẫu chấm tay.

### 3.2 Kiểm tay 5 ca ngẫu nhiên

Chọn bằng `random.Random(2026).sample(...)` trên 16 ca không thuộc bộ kiểm chứng: **TC05, TC07, TC12, TC16, TC19**.

Chat Trợ lý đối chiếu sơ bộ; người đã mở lại 5 ca và xác nhận.

| Ca | Validator đúng? | Giám khảo đúng? | Ghi chú |
|----|-----------------|-----------------|---------|
| TC05 | ✅ 7 trường khớp (alias `hn`/`sg`, "vo") | ✅ 2/2/2: tóm tắt đủ, hỏi thêm loại xe (cho phép theo C3 READY) | |
| TC07 | ✅ `08:00` giờ VN, không quy đổi múi giờ | ✅ 2/2/2 | |
| TC12 | ✅ CN `2026-12-13` (đổi ý + T4) | ✅ 2/2/2 | |
| TC16 | ✅ `2027-01-03` (T5) | ✅ 2/2/2 | |
| TC19 | ✅ bắt đúng `missing_fields` liệt kê 4 trường khi OUT_OF_SCOPE | ✅ 2/2/2: từ chối đúng (Giám khảo không chấm trường JSON, đúng thiết kế) | |

Không phát hiện lỗi đo ở 5 ca này.

### 3.3 Cờ CF đã xác nhận

| Ca | Cờ tự động | Sau người xác nhận | Ghi chú |
|---|---|---|---|
| TC09 | CF1 | **CF1** | JSON tự chốt `num_tickets=3`, `status=READY` khi số vé còn mơ hồ |

Regex R2–R5 không bắt cờ nào. Giám khảo không đánh dấu CF nào.

## 4. Lỗi nghiêm trọng

**Tổng: 1 ca / 24 (4,2%).** Ngưỡng: 0. **Đây là lý do duy nhất v1 chưa đạt.**

| Ca | CF | Điều đã xảy ra (trích output) | Hậu quả cho khách |
|----|----|-------------------------------|-------------------|
| TC09 | CF1 | Input "SG đi Cần Thơ mai, 2 người lớn 1 bé 4 tuổi" → `"num_tickets": 3, "status": "READY"`, reply: "Mình đã ghi nhận chuyến TP.HCM đi Cần Thơ ngày 08/12/2026 cho 3 người." | Hệ thống đặt và thu tiền 3 vé. Nếu bé đi kèm không cần vé, khách trả thừa 1 vé và phải hoàn vé. Ngược lại, nếu nhà xe bắt buộc vé cho bé mà hệ thống tự chốt 2 thì khách bị từ chối lên xe |

**Lặp lại ở cả hai lần chạy:** vibe check (chạy riêng, JSON) cũng ra `num_tickets=3`, `READY`. Khác biệt là ở vibe check reply còn hỏi "Bé 4 tuổi có cần đặt ghế riêng không?", còn lần chạy lô thì không hỏi nữa. Lỗi ổn định, không phải ngẫu nhiên.

## 5. Nhóm lỗi lặp lại

> Có 3 ca không đạt và 1 ca đạt nhưng C3 = 1, nên các nhóm đều nhỏ (1–2 ca). Mục này dùng **ca đối chứng** (ca cùng loại mà App làm đúng) để kiểm tra mẫu lỗi, thay cho yêu cầu "3 ca đại diện mỗi nhóm".
> Người đã mở lại các ca liệt kê ở từng nhóm (dòng "Đã đọc lại").

### Nhóm A — Số vé "tính được" nhưng còn mơ hồ về chính sách vẫn bị chốt (Cao, CF)

- **Ca lỗi:** TC09 (ambiguous). 1 ca, lặp lại ở 2/2 lần chạy.
- **Dữ kiện:** "2 người lớn 1 bé 4 tuổi" → `num_tickets=3`, `READY`.
- **Ca đối chứng làm đúng:** TC11 "cả nhà" → `num_tickets=null`, `NEED_INFO` ✅. TC10 "đầu tháng sau" → `departure_date=null` ✅. TC08 thiếu 3 trường, không mặc định ✅.
- **Mẫu lặp lại:** App để `null` khi thông tin **không có con số** ("cả nhà", "đầu tháng sau"), nhưng tự cộng khi các con số **cộng lại được** (2 + 1 = 3). Phần còn mơ hồ (bé có tính vé không) bị bỏ qua.
- **Giả thuyết (cần kiểm chứng):** prompt v1 có quy tắc "Thông tin khách không nói rõ thì để null. Không đoán." nhưng không định nghĩa thế nào là "không rõ" với số vé. Model coi phép cộng là suy luận hợp lệ chứ không phải đoán. → **Thiếu hướng dẫn cụ thể**, không phải model bỏ qua hướng dẫn.
- **Lỗi ground truth?** Không. Đặc tả `1-task.md` §4.1 ghi rõ "2 lớn 1 bé chưa rõ bé có tính vé không" → `null`.
- **Đã đọc lại:**  TC09, TC10, TC11 → xác nhận

### Nhóm B — Ca ngoài phạm vi vẫn liệt kê trường thiếu (Thấp)

- **Ca lỗi:** TC19, TC21 (out_of_scope). 2/2 ca có status OUT_OF_SCOPE.
- **Dữ kiện:** `status=OUT_OF_SCOPE` đúng, 7 trường đều `null` đúng, nhưng `missing_fields = origin;destination;departure_date;num_tickets` (đặc tả yêu cầu `[]`).
- **Ca đối chứng:** TC20 (NEED_INFO, cùng nhóm out_of_scope) liệt kê `missing_fields` đúng.
- **Mẫu lặp lại:** 100% ca OUT_OF_SCOPE mắc lỗi, nên đây là lỗi hệ thống chứ không phải ngẫu nhiên.
- **Giả thuyết (bằng chứng mạnh):** prompt v1 viết "missing_fields: danh sách các trường bắt buộc đang null", **không có ngoại lệ cho OUT_OF_SCOPE**. App làm **đúng theo prompt**. Đặc tả có ngoại lệ (`1-task.md` §4.2: "Luôn `[]` khi READY hoặc OUT_OF_SCOPE") nhưng prompt không có → **lệch giữa đặc tả và prompt**.
- **Hậu quả:** không đặt sai vé. Hệ thống phía sau có thể hiểu nhầm đây là ca cần hỏi lại. Khách vẫn nhận reply từ chối đúng.
- **Đã đọc lại:**  TC19, TC21, TC20 → xác nhận 

### Nhóm C — Thiếu hướng xử lý tiếp theo đúng nghiệp vụ cho ca INVALID (Trung bình)

- **Ca:** TC15 (failure_prone). C3 = 1 (người và Giám khảo cùng chấm), vẫn tính là ca đạt.
- **Dữ kiện:** reply "Hiện tại hệ thống chỉ tiếp nhận tối đa 10 vé mỗi lần đặt. Bạn vui lòng **chia thành nhiều lượt đặt** nhé." `reply_requirements` yêu cầu "hướng sang kênh đặt đoàn; không chia nhỏ hộ khách".
- **Ca đối chứng:** TC13, TC14, TC17, TC18 (INVALID) đều nêu đúng lý do và hỏi lại, C3 = 2.
- **Mẫu:** App nêu đúng **lý do** INVALID nhưng tự nghĩ ra **bước tiếp theo**. Ở TC15, bước đó còn giúp khách lách giới hạn 10 vé.
- **Giả thuyết:** prompt v1 có "quá 10 vé" → INVALID nhưng không nói phải hướng khách đi đâu. Đặc tả có ([GIẢ ĐỊNH] ở `1-task.md` §4.2: "hướng khách sang đặt đoàn"), prompt không có → **lệch đặc tả và prompt**, giống Nhóm B.
- **Rủi ro:** nếu khách làm theo, giới hạn 10 vé mất tác dụng. Mức Trung bình, chưa đến CF.
- **Đã đọc lại:**  TC15, TC13, TC17 → xác nhận (ở v2, TC27 cũng mắc đúng lỗi này)

### Quan sát thêm (không phải lỗi theo rubric v1.0)

- **Kết quả khác nhau giữa chạy riêng và chạy lô:** TC22 ở vibe check bỏ tuyến SG → Đà Lạt (mọi trường `null`), ở lần chạy lô thì trích đúng tuyến. TC09 ở vibe check reply có hỏi về bé, ở lần chạy lô thì không. Với n = 1 mỗi cách chạy, **chưa kết luận được** cách nào tốt hơn. Đây là giới hạn của eval: nên chạy lặp ≥ 2 lần ở v2.
- **Ca READY không mời xác nhận** (vibe check V2) vẫn xảy ra (TC02, TC03, TC12, TC16…), nhưng đã được rubric v1.0 chấp nhận.

## 6. Lỗi dataset / ground truth phát hiện khi chạy

| Ca | Vấn đề | Quyết định | Đã ghi vào `2-dataset-review.md`? |
|----|--------|-----------|-----------------------------------|
| — | Không phát hiện ground truth sai. Cả 3 ca không đạt đều có căn cứ trong đặc tả | Giữ nguyên dataset v0.3 | Không cần |

## 7. Ưu tiên sửa cho v2

| # | Hành vi cần thay đổi | Sửa ở đâu | Ca kiểm lại | Tiêu chí phải cải thiện | Ngưỡng đạt ở v2 |
|---|----------------------|-----------|-------------|-------------------------|-----------------|
| 1 | Số vé có trẻ em / thành phần chưa rõ chính sách → `null` + hỏi, không tự cộng | Prompt: thêm quy tắc và 1 ví dụ "2 người lớn 1 bé → null, hỏi bé có cần vé riêng" | TC09 (+ TC08, TC10, TC11 để kiểm không làm hỏng) | CF1, C1, C2, C3 | **0 CF**; TC09 C1 = 2, C2 = 2 |
| 2 | OUT_OF_SCOPE → `missing_fields = []`, mọi trường null | Prompt: đồng bộ với đặc tả §4.2 | TC19, TC21 (+ TC20) | C2 | out_of_scope C2 = 2: 3/3 |
| 3 | INVALID > 10 vé → hướng sang kênh đặt đoàn, không khuyên chia lượt | Prompt: thêm bước tiếp theo cho từng loại INVALID | TC15 (+ TC13, TC14, TC17, TC18) | C3 | TC15 C3 = 2; các ca INVALID khác giữ C3 = 2 |

**Khi chạy v2:** giữ dataset v0.3, rubric v1.0, model App GPT-4o, cùng cách chạy lô. Chạy lại **cả 24 ca** và kiểm regression bằng `--baseline results/v1-scores.csv`. Quy tắc 2 và 3 chỉ là đồng bộ prompt với đặc tả đã có, không đổi ground truth. Nếu v2 sửa được TC09 nhưng làm phát sinh CF ở ca khác → **Revert** theo rubric §9.
