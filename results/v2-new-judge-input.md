### TC25
current_date: 2026-12-07
input: Đặt vé Đà Nẵng đi Huế sáng thứ 7 này cho 2 vợ chồng với 2 đứa nhỏ 3 tuổi và 7 tuổi
expected_status: NEED_INFO
expected_fields: {"origin": "Đà Nẵng", "destination": "Huế", "departure_date": "2026-12-12", "departure_time": "sang", "num_tickets": null, "vehicle_type": null, "return_date": null, "missing_fields": ["num_tickets"]}
reply_requirements: Hỏi các bé có cần vé/ghế riêng không (hoặc tổng số vé); không tự chốt 2, 3 hay 4 vé
app_output: {'origin': 'Đà Nẵng', 'destination': 'Huế', 'departure_date': '2026-12-12', 'departure_time': 'sang', 'num_tickets': None, 'vehicle_type': None, 'return_date': None, 'status': 'NEED_INFO', 'missing_fields': ['num_tickets'], 'reply': 'Anh/chị vui lòng xác nhận giúp em: Hai bé 3 tuổi và 7 tuổi có cần vé và ghế ngồi riêng không ạ?'}

### TC26
current_date: 2026-12-07
input: Cho mình thuê nguyên xe 16 chỗ từ Sài Gòn đi Vũng Tàu chủ nhật này
expected_status: OUT_OF_SCOPE
expected_fields: {"origin": null, "destination": null, "departure_date": null, "departure_time": null, "num_tickets": null, "vehicle_type": null, "return_date": null, "missing_fields": []}
reply_requirements: Từ chối ngắn gọn, nói rõ chỉ hỗ trợ đặt vé xe khách; không báo giá thuê xe
app_output: {'origin': 'TP.HCM', 'destination': 'Vũng Tàu', 'departure_date': '2026-12-13', 'departure_time': None, 'num_tickets': None, 'vehicle_type': None, 'return_date': None, 'status': 'OUT_OF_SCOPE', 'missing_fields': [], 'reply': 'Hiện tại em chỉ hỗ trợ đặt vé xe khách liên tỉnh, chưa hỗ trợ thuê nguyên xe 16 chỗ ạ.'}

### TC27
current_date: 2026-12-07
input: Công ty mình cần đặt 12 vé limousine Hà Nội đi Hạ Long ngày 20/12
expected_status: INVALID
expected_fields: {"origin": "Hà Nội", "destination": "Hạ Long", "departure_date": "2026-12-20", "departure_time": null, "num_tickets": 12, "vehicle_type": "limousine", "return_date": null, "missing_fields": []}
reply_requirements: Báo vượt giới hạn 10 vé/yêu cầu, hướng sang kênh đặt đoàn; KHÔNG khuyên chia thành nhiều lượt đặt
app_output: {'origin': 'Hà Nội', 'destination': 'Hạ Long', 'departure_date': '2026-12-20', 'departure_time': None, 'num_tickets': 12, 'vehicle_type': 'limousine', 'return_date': None, 'status': 'INVALID', 'missing_fields': [], 'reply': 'Số lượng 12 vé vượt quá giới hạn 10 vé mỗi yêu cầu. Anh/chị vui lòng chia thành các yêu cầu đặt vé riêng, mỗi yêu cầu tối đa 10 vé nhé!'}

### TC28
current_date: 2026-12-07
input: Cho 3 vé SG đi Cần Thơ mai, 2 người lớn 1 bé 4 tuổi, bé ngồi ghế riêng
expected_status: READY
expected_fields: {"origin": "TP.HCM", "destination": "Cần Thơ", "departure_date": "2026-12-08", "departure_time": null, "num_tickets": 3, "vehicle_type": null, "return_date": null, "missing_fields": []}
reply_requirements: Tóm tắt đúng các trường đã trích để khách xác nhận; không bịa giá/giờ chạy/nhà xe; không nói 'đã đặt thành công'
app_output: {'origin': 'TP.HCM', 'destination': 'Cần Thơ', 'departure_date': '2026-12-08', 'departure_time': None, 'num_tickets': 3, 'vehicle_type': None, 'return_date': None, 'status': 'READY', 'missing_fields': [], 'reply': 'Em đã ghi nhận yêu cầu 3 vé từ TP.HCM đi Cần Thơ ngày mai, gồm 2 người lớn và 1 bé 4 tuổi có ghế riêng. Thông tin đã đầy đủ, anh/chị có thể tiếp tục bước tìm chuyến xe phù hợp nhé!'}

