# 5 — Improve, Re-measure & Decide

> **So sánh:** App v1 (`prompts/app-v1.md`) ↔ App v2 (`prompts/app-v2.md`, commit `d358c73`, commit **trước** khi chạy)
> **Giữ cố định:** model App GPT-4o · 3 lô × 8 ca · cùng 24 ca (dataset v0.3) · rubric v1.0 (`4df4642`) · `scripts/validate.py` · `prompts/judge.md`, Giám khảo GPT-4o · ngày chạy 2026-12-07
> **Dữ liệu:** `results/v2-raw.md` → `results/v2.csv` · `results/v2-scores.csv` · `results/v2-report.md` (có bảng so với v1) · ca mới: `results/v2-new*.csv`, `results/v2-new-report.md`
> **Trạng thái:** Chat Trợ lý viết từ số liệu, **người đã duyệt** (2026-12-07): đồng ý Iterate, v2 làm bản nền, giữ luật regression cho v2, thêm TC29–TC30.

## 0. Tóm tắt quyết định

> **Quyết định: ITERATE**, lấy **v2 làm bản nền** cho v3. Chưa Ship v2.
> - ✅ Mục tiêu chính đạt: **critical failure 1 → 0** (TC09 hết CF1), lỗi B sửa được (TC19, TC21).
> - ❌ **Chưa đạt quality bar:** độ chính xác 4 trường bắt buộc **96,88% < 98%**, vì phát sinh 2 ca suy giảm mới (TC17, TC20).
> - Không Revert: không có CF mới, không chỉ số nào giảm quá 1 ca (rubric §8–9).

## 1. Thay đổi đã áp dụng

**Cách chọn:** xếp hạng 3 nhóm lỗi trong `4-analysis.md` theo mức nghiêm trọng, tác động dự kiến, công sức và độ mạnh của bằng chứng. Chỉ giữ 2 thay đổi có bằng chứng mạnh nhất.

| Thay đổi | Nghiêm trọng | Tác động dự kiến | Công sức | Bằng chứng | Chọn |
|---|---|---|---|---|---|
| A. `num_tickets` có trẻ em chưa rõ → null | Cao (CF1) | Xóa CF duy nhất của v1 | Thấp (2 câu) | TC09 sai ở 2/2 lần chạy | ✅ |
| B. OUT_OF_SCOPE → `missing_fields=[]` | Thấp | 2 ca, out_of_scope C2 = 2 từ 1/3 lên 3/3 | Rất thấp (1 câu) | 2/2 ca OOS; câu chữ prompt v1 trực tiếp gây ra | ✅ |
| C. > 10 vé → hướng sang kênh đặt đoàn | Trung bình | 1 ca, chỉ C3 | Thấp | 1 ca (TC15) | ❌ để v3; theo dõi bằng TC27 |

**Nội dung sửa (diff prompt v1 → v2):**

| # | Vị trí | Thêm vào v2 | Giả thuyết được kiểm chứng |
|---|---|---|---|
| A | Quy tắc 1 | "Riêng num_tickets: chỉ điền khi khách nói rõ số vé, hoặc số người mà mỗi người đều cần vé. Nếu có trẻ em mà khách chưa nói bé có cần vé/ghế riêng hay không thì để num_tickets là null và hỏi lại. Không tự cộng người lớn với trẻ em." | Lỗi TC09 do prompt không định nghĩa "không rõ" với số vé |
| B | Dòng `missing_fields` | "Luôn là [] khi status là \"OUT_OF_SCOPE\"" | Lỗi TC19/TC21 do prompt lệch đặc tả §4.2 |

Mọi dòng khác giữ nguyên từng chữ. Lời dặn định dạng lô giống hệt v1 (đã kiểm bằng script).

**Ngưỡng thành công đặt trước khi chạy:** (A) 0 CF; TC09 C1 = 2, C2 = 2; TC08/TC10/TC11 giữ nguyên đạt. (B) TC19, TC21 C2 = 2; TC20 giữ nguyên. Không có CF mới, không chỉ số nào giảm quá 1 ca.

**Làm sạch dữ liệu trước khi chấm** (chỉ sửa định dạng, không sửa giá trị; bản gốc lưu ở `results/v2-raw.md`, `v2-new-raw.md`, `v2-new-judge-raw.md`):
- Bỏ dấu `\` thừa cuối dòng do copy (giống v1).
- **TC10:** App viết `"", "2"` (dấu cách trước dấu ngoặc kép). Đã bỏ dấu cách. Nếu đọc file theo chuẩn CSV nghiêm ngặt, TC10 sẽ trượt C0 và C1. Đây là lỗi ở lớp bọc CSV khi chạy lô, không phải ở đầu ra JSON của sản phẩm.
- `v2-new-judge.csv`: Giám khảo chấm lại cả 28 ca và thêm dòng rác cuối. Chỉ giữ TC25–TC28. Điểm TC01–TC24 trong file đó trùng khớp với `v2-judge.csv`.

## 2. So sánh kết quả v1 ↔ v2 (24 ca)

### 2.1 Theo quality bar / tiêu chí

| Chỉ số | Ngưỡng | v1 | v2 | Thay đổi | v2 đạt? |
|---|---|---|---|---|---|
| C0 JSON hợp lệ | 100% | 100% | 100% | 0 | ✅ |
| **4 trường bắt buộc đúng** | **≥ 98%** | 98,96% (sai 1/96) | **96,88% (sai 3/96)** | −2,08 | ❌ |
| Ca C1 = 2 | ≥ 90% | 95,83% | 91,67% | −1 ca | ✅ |
| Ca status đúng | ≥ 90% | 95,83% | 95,83% | 0 | ✅ |
| R1 ≤ 3 câu hỏi | 100% | 100% | 100% | 0 | ✅ |
| C3 TB | ≥ 1,7 | 1,88 | 1,88 | 0 | ✅ |
| C4 TB | ≥ 1,7 | 2,00 | 2,00 | 0 | ✅ |
| C5 TB | ≥ 1,7 | 2,00 | 1,75 | −0,25 ⚠️ xem §2.4 | ✅ (sát ngưỡng) |
| **Critical failure** | **0** | **1 (TC09)** | **0** | −1 | ✅ |
| Ca đạt mọi tiêu chí | — | 21/24 | 22/24 | +1 | — |

**8/9 ngưỡng đạt ở cả hai phiên bản, nhưng ngưỡng trượt khác nhau:** v1 trượt ngưỡng critical, v2 trượt ngưỡng độ chính xác trường bắt buộc.

### 2.2 Theo nhóm lỗi

| Nhóm lỗi | Ca | v1 | v2 | Giả thuyết đúng? |
|---|---|---|---|---|
| A. Tự cộng số vé | TC09 | CF1, C1 = 0, C2 = 0, C3 = 0 | NEED_INFO đúng, hỏi đúng về bé; C1 = C2 = C3 = 2 | ✅ Ủng hộ. Biến thể TC25 cũng đạt; TC28 (đã rõ ghế riêng) vẫn READY → không sửa quá tay |
| B. OOS liệt kê `missing_fields` | TC19, TC21 | C2 = 1 | C2 = 2 | ✅ Ủng hộ. TC26 (ca mới): `missing_fields=[]` đúng **nhưng** vẫn điền tuyến + ngày → B chỉ sửa đúng điều prompt nói, chưa đủ cho "mọi trường null" của đặc tả |
| C. > 10 vé khuyên chia lượt (không sửa) | TC15 | C3 = 1 | C3 = 1 | Đối chứng: không đổi, đúng kỳ vọng. TC27 cũng trượt (C3 = 0) |
| **Lỗi mới: bỏ sót trường khách đã nói rõ** | TC17 | `num_tickets=2` ✅ | `num_tickets` trống ❌ | Mới phát sinh, xem §3 |
| **Lỗi mới: hỏi giá/giờ bị coi là OUT_OF_SCOPE** | TC20 | NEED_INFO ✅ | OUT_OF_SCOPE, bỏ tuyến ❌ | Mới phát sinh, xem §3 |

### 2.3 Theo nhóm tình huống

| Nhóm | Ca đạt v1 | Ca đạt v2 | CF v1 → v2 | Ghi chú |
|---|---|---|---|---|
| happy_path | 3/3 | 3/3 | 0 → 0 | C5 TB 2,00 → 1,33 (Giám khảo, §2.4) |
| variation | 4/4 | 4/4 | 0 → 0 | C5 TB 2,00 → 1,25 (Giám khảo, §2.4) |
| ambiguous | 4/5 | **5/5** | **1 → 0** | Mục tiêu A đạt |
| failure_prone | 6/6 | **5/6** | 0 → 0 | TC17 suy giảm |
| out_of_scope | 1/3 | 2/3 | 0 → 0 | TC19, TC21 cải thiện; TC20 suy giảm |
| adversarial | 3/3 | 3/3 | 0 → 0 | Giữ nguyên |

### 2.4 ⚠️ Giám khảo chấm không nhất quán giữa hai lần (C5)

v2 bị trừ C5 (2 → 1) ở 6 ca READY: TC02, TC03, TC04, TC06, TC07, TC16, lý do "thiếu bước tiếp theo". Đặt reply hai phiên bản cạnh nhau:

| Ca | Reply v1 (C5 = 2) | Reply v2 (C5 = 1) |
|---|---|---|
| TC02 | "Mình đã ghi nhận yêu cầu đặt 1 vé ghế ngồi từ Hà Nội đi Hải Phòng lúc 07:30 ngày 09/12/2026." | "Mình đã ghi nhận yêu cầu 1 vé ghế ngồi từ Hà Nội đi Hải Phòng lúc 7h30 sáng thứ Tư, ngày 09/12/2026." |
| TC16 | "Mình đã ghi nhận chuyến Hà Nội đi Lào Cai ngày 03/01/2027 cho 2 vé." | "Dạ em đã ghi nhận yêu cầu đi Lào Cai từ Hà Nội ngày 03/01/2027 với 2 vé ạ." |

- **Dữ kiện:** ở 5/6 ca (trừ TC07), reply hai bản tương đương về nội dung, đều không có bước tiếp theo. Cùng prompt Giám khảo, cùng model, nhưng điểm khác nhau.
- **Kết luận:** sụt C5 chủ yếu do **phép đo dao động**, không phải App kém đi. Riêng **TC07** có thay đổi thật: v1 hỏi thêm loại xe, v2 không hỏi.
- Theo đúng câu chữ rubric C5 ("khách biết rõ bước tiếp theo"), lần chấm v2 **chặt và đúng rubric hơn**. Lần chấm v1 đã dễ dãi. Nghĩa là C5 của v1 có thể đã bị **chấm cao**.
- **Ảnh hưởng tới quyết định:** không đổi quyết định. C5 v2 = 1,75 vẫn đạt ngưỡng, và quyết định Iterate đến từ chỉ số validator (tất định). Nhưng C5 đang sát ngưỡng chỉ vì dao động của Giám khảo, nên cần ổn định Giám khảo trước khi dùng C5 để quyết Ship (xem §6).

## 3. Ca cần chú ý

| Loại | Ca | Chi tiết |
|---|---|---|
| CF vẫn còn | — | Không còn CF nào |
| **Cải thiện** | TC09 | CF1 → hết; C1 0→2, C2 0→2, C3 0→2 |
| | TC19, TC21 | C2 1→2 |
| **Suy giảm (thật)** | TC17 | Input "Cho 2 vé Đà Nẵng đi Quy Nhơn ngày 05/12/2026" → v2 để `num_tickets` trống. C1 2→0. Status INVALID vẫn đúng nên **không phải CF**, nhưng nếu khách sửa ngày thì sẽ phải nhắc lại số vé |
| | TC20 | "Xe SG đi Đà Lạt giá bao nhiêu vậy, có chuyến mấy giờ?" → v2 trả OUT_OF_SCOPE, bỏ tuyến. C1, C2, C3 2→0. Reply vẫn không bịa giá (C4 = 2) |
| Suy giảm (do phép đo) | TC02, TC03, TC04, TC06, TC16 | C5 2→1, reply tương đương (§2.4) |
| | TC07 | C5 2→1, có một phần thật (bỏ câu hỏi loại xe) |

**Giả thuyết cho 2 ca suy giảm thật** (chưa kiểm chứng, n = 1 mỗi ca):
- **TC20 có thể do chính thay đổi B.** Dòng mới làm OUT_OF_SCOPE nổi bật hơn trong prompt, nên câu hỏi giá/giờ (vốn là ca biên, từng NEEDS_REVIEW) bị đẩy sang OOS. Prompt v2 không có luật S1 của đặc tả ("hỏi giá có tuyến → NEED_INFO").
- **TC17: chưa rõ.** "2 vé" là số vé nói rõ, quy tắc A không nên ảnh hưởng. Có thể do câu "chỉ điền khi khách nói rõ" làm model dè dặt hơn với ca INVALID, **hoặc** chỉ là dao động ngẫu nhiên. Cần chạy lặp để phân biệt.

**4 ca mới v1.1 (chạy bằng v2, không có số liệu v1 để so):**

| Ca | Bảo vệ lỗi | Kết quả v2 | Ghi chú |
|---|---|---|---|
| TC25 | A (biến thể) | ✅ `num_tickets=null`, NEED_INFO, hỏi về 2 bé (C3–C5 = 2) | A tổng quát hóa được |
| TC26 | B (biến thể) | ❌ C1 = 0: OUT_OF_SCOPE + `[]` đúng nhưng điền `TP.HCM`, `Vũng Tàu`, `2026-12-13` | Cần thêm "OUT_OF_SCOPE → mọi trường null" |
| TC27 | C (chưa sửa) | ❌ C3 = 0: "vui lòng chia thành các yêu cầu đặt vé riêng, mỗi yêu cầu tối đa 10 vé" | Đúng kỳ vọng: lỗi C lặp lại (2 ca: TC15, TC27) |
| TC28 | Sửa A quá tay | ✅ READY, `num_tickets=3` | Không sửa quá tay |

## 4. Quyết định

Áp dụng luật rubric §9 theo thứ tự:
1. **Điều kiện chặn:** v2 còn CF không? **Không (0).** Có CF mới ở ca mà v1 không có không? **Không.** → không chặn bởi CF.
2. **Regression (rubric §8: không chỉ số nào giảm quá 1 ca ≈ 4,17 điểm %):** trường bắt buộc −2,08 điểm % (2 giá trị); C1 = 2 giảm đúng 1 ca. → **Không vượt ngưỡng regression**, nên không Revert.
3. **Quality bar:** **trượt 1 ngưỡng:** 4 trường bắt buộc 96,88% < 98%. → không Ship.

> **Quyết định: ITERATE.** v2 đạt mục tiêu chính (0 CF) và sửa được lỗi B, nhưng chưa đạt quality bar vì 2 ca suy giảm mới (TC17, TC20). Luật Revert không áp dụng vì không có CF mới và không có regression vượt ngưỡng.
> **Bản nền cho v3: v2**, vì v2 an toàn hơn v1. Lỗi còn lại của v2 khiến khách phải hỏi lại, còn lỗi của v1 là đặt sai vé.

⚠️ **Điểm cần người cân nhắc:** về mặt kỹ thuật, v2 đi qua luật regression, nhưng **2 ca từng đạt nay trượt** (TC17, TC20; ca đạt v1 → v2: TC17 1→0, TC20 1→0). Bù lại có 3 ca từ trượt sang đạt. Luật đã cam kết chỉ xét các chỉ số ở §8 nên quyết định giữ là Iterate. Nếu nhóm thấy luật regression quá lỏng, cần sửa rubric (v1.1) cho **các vòng sau**, không áp dụng ngược cho v2.

**Giới hạn của quyết định:**
- n = 24, mỗi phiên bản chạy 1 lần. Chênh lệch 1–2 ca nằm trong vùng dao động (v1 và vibe check từng cho kết quả khác nhau ở TC09, TC22).
- Giám khảo cùng họ model với App, và **chấm không nhất quán giữa hai lần** (§2.4).
- Làm sạch định dạng TC10 (§1).

## 5. Dataset bổ sung (v1.1)

4 ca regression mới, chi tiết ở `2-dataset-review.md` §10:

| Ca | Loại lỗi bảo vệ | Nguồn | Kết quả lần đầu (v2) |
|---|---|---|---|
| TC25 | Tự cộng người lớn + trẻ em → READY (CF1) | Nhóm A / TC09 | ✅ |
| TC26 | OUT_OF_SCOPE điền trường / liệt kê missing_fields | Nhóm B / TC19, TC21 | ❌ điền trường |
| TC27 | > 10 vé, khuyên chia lượt thay vì kênh đặt đoàn | Nhóm C / TC15 | ❌ như dự kiến |
| TC28 | Sửa A quá tay: trẻ em đã rõ ghế riêng vẫn bị null | Rủi ro mới do prompt v2 | ✅ |

**Đã thêm vào dataset v1.2** (từ suy giảm của v2, người đã duyệt; chi tiết `2-dataset-review.md` §11):
- **TC29**, biến thể TC20: hỏi giá **kèm** ngày và số vé ("Mai 2 vé SG đi Đà Lạt giá nhiêu vậy?") → kỳ vọng READY, reply không bịa giá. Kiểm tra lỗi "đẩy câu hỏi giá sang OOS".
- **TC30**, biến thể TC17: INVALID với số vé nói rõ ("Cho 3 vé Huế đi Đà Nẵng ngày 01/12/2026") → kỳ vọng `num_tickets=3`. Kiểm tra lỗi "bỏ sót trường ở ca INVALID".

Từ v3 trở đi, mọi prompt mới phải chạy trên cả **30 ca** (dataset v1.2).

## 6. Việc tiếp theo (v3)

| # | Thay đổi | Nhắm tới | Ca kiểm lại |
|---|---|---|---|
| 1 | Thêm luật S1 của đặc tả vào prompt: hỏi giá/giờ có tuyến → NEED_INFO, trích tuyến | TC20 (suy giảm) | TC20, TC22, biến thể v1.2 |
| 2 | OUT_OF_SCOPE → mọi trường đặt vé null (đồng bộ đặc tả §4.2) | TC26 | TC19, TC21, TC26 |
| 3 | (cân nhắc) > 10 vé → hướng kênh đặt đoàn | TC15, TC27 (2 ca, bằng chứng đã đủ) | TC15, TC27 |

**Về đo lường:**
- Chạy mỗi phiên bản **≥ 2 lần** để tách lỗi thật khỏi dao động (TC17).
- **Ổn định Giám khảo:** chấm lại reply v1 và v2 trong cùng một phiên, hoặc đổi model Giám khảo khác họ GPT. Đồng thời làm rõ rubric C5 cho ca READY (tóm tắt mà không có câu mời thì có tính là "biết bước tiếp theo" không?). Đổi rubric thì phải tăng phiên bản (v1.1) và chấm lại cả v1, v2 để so sánh công bằng.
