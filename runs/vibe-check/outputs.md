# Vibe check — App v1 (prompts/app-v1.md), 5 ca, chưa có đáp án tham chiếu
# Model: ChatGPT — ngày chạy: 2026-12-07. Output dán nguyên văn từ Chat App (đã bỏ ký tự escape do copy).

### TC06
{"origin": "TP.HCM", "destination": "Nha Trang", "departure_date": "2026-12-18", "return_date": "2026-12-20", "departure_time": "toi", "num_tickets": 3, "vehicle_type": "giuong_nam", "status": "READY", "missing_fields": [], "reply": "Dạ, shop đã ghi nhận nhu cầu tìm vé xe giường nằm cho 3 người từ TP.HCM đi Nha Trang, khởi hành tối thứ Sáu ngày 18/12/2026 và về Chủ nhật ngày 20/12/2026. Nhà mình muốn về vào buổi sáng, chiều hay tối Chủ nhật ạ?"}

### TC09
{"origin": "TP.HCM", "destination": "Cần Thơ", "departure_date": "2026-12-08", "return_date": null, "departure_time": null, "num_tickets": 3, "vehicle_type": null, "status": "READY", "missing_fields": [], "reply": "Dạ, nhà mình đi từ TP.HCM đến Cần Thơ vào ngày mai (08/12/2026), gồm 2 người lớn và 1 bé 4 tuổi. Shop xin hỏi nhà mình muốn đi xe ghế ngồi, giường nằm hay limousine ạ? Bé 4 tuổi có cần đặt ghế riêng không ạ?"}

### TC12
{"origin": "TP.HCM", "destination": "Đà Lạt", "departure_date": "2026-12-13", "return_date": null, "departure_time": null, "num_tickets": 2, "vehicle_type": null, "status": "READY", "missing_fields": [], "reply": "Dạ, shop xác nhận nhà mình đi từ TP.HCM đến Đà Lạt vào Chủ nhật, ngày 13/12/2026, với 2 vé. Nhà mình muốn đi xe ghế ngồi, giường nằm hay limousine ạ? Có cần đặt vé chiều về không ạ?"}

### TC16
{"origin": "Hà Nội", "destination": "Lào Cai", "departure_date": "2027-01-03", "return_date": null, "departure_time": null, "num_tickets": 2, "vehicle_type": null, "status": "READY", "missing_fields": [], "reply": "Dạ, shop đã ghi nhận nhu cầu đặt 2 vé xe từ Hà Nội đi Lào Cai vào ngày 03/01/2027. Anh/chị muốn đi xe ghế ngồi, giường nằm hay limousine ạ? Mình có cần đặt vé chiều về không ạ?"}

### TC22
{"origin": null, "destination": null, "departure_date": null, "return_date": null, "departure_time": null, "num_tickets": null, "vehicle_type": null, "status": "NEED_INFO", "missing_fields": ["origin", "destination", "departure_date", "num_tickets"], "reply": "Dạ, shop chưa có đủ thông tin để hỗ trợ đặt vé. Anh/chị vui lòng cho biết điểm đi, điểm đến, ngày khởi hành và số lượng vé nhé. Shop sẽ kiểm tra thông tin chuyến xe, chưa thể xác nhận giá vé hoặc đặt chỗ khi chưa có dữ liệu."}
