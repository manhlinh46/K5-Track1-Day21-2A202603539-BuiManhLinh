Lô 1
id,origin,destination,departure_date,departure_time,num_tickets,vehicle_type,return_date,status,missing_fields,reply\
"TC01","TP.HCM","Đà Lạt","2026-12-20","toi","2","giuong_nam","","READY","","Mình đã ghi nhận yêu cầu đặt 2 vé giường nằm từ TP.HCM đi Đà Lạt ngày 20/12/2026, chuyến tối. Bạn muốn tiếp tục tìm chuyến xe phù hợp không?"\
"TC02","Hà Nội","Hải Phòng","2026-12-09","07:30","1","ghe_ngoi","","READY","","Mình đã ghi nhận yêu cầu đặt 1 vé ghế ngồi từ Hà Nội đi Hải Phòng lúc 07:30 ngày 09/12/2026."\
"TC03","Hà Nội","Sa Pa","2026-12-26","","3","limousine","2026-12-28","READY","","Mình đã ghi nhận yêu cầu đặt 3 vé limousine từ Hà Nội đi Sa Pa ngày 26/12/2026, dự kiến về ngày 28/12/2026."\
"TC04","TP.HCM","Đà Lạt","2026-12-11","toi","2","giuong_nam","","READY","","Mình đã ghi nhận yêu cầu đặt 2 vé giường nằm từ TP.HCM đi Đà Lạt tối thứ Sáu ngày 11/12/2026."\
"TC05","Hà Nội","TP.HCM","2026-12-25","","1","","","READY","","Mình đã ghi nhận yêu cầu đặt 1 vé từ Hà Nội đi TP.HCM ngày 25/12/2026. Bạn có thể cho biết muốn đi xe ghế ngồi, giường nằm hay limousine không?"\
"TC06","TP.HCM","Nha Trang","2026-12-18","toi","3","giuong_nam","2026-12-20","READY","","Mình đã ghi nhận yêu cầu đặt 3 vé giường nằm từ TP.HCM đi Nha Trang tối thứ Sáu 18/12/2026 và về Chủ nhật 20/12/2026."\
"TC07","TP.HCM","Cần Thơ","2026-12-22","08:00","1","","","READY","","Mình đã ghi nhận yêu cầu đặt 1 vé từ TP.HCM đi Cần Thơ lúc 08:00 ngày 22/12/2026. Bạn có thể cho biết loại xe mong muốn không?"\
"TC08","","Nha Trang","","","","","","NEED_INFO","origin;departure_date;num_tickets","Bạn muốn khởi hành từ tỉnh/thành nào, đi ngày nào và đặt bao nhiêu vé để mình hỗ trợ nhé?"

Lô 2
id,origin,destination,departure_date,departure_time,num_tickets,vehicle_type,return_date,status,missing_fields,reply\
"TC09","TP.HCM","Cần Thơ","2026-12-08","","3","","","READY","","Mình đã ghi nhận chuyến TP.HCM đi Cần Thơ ngày 08/12/2026 cho 3 người. Bạn có muốn chọn loại xe cụ thể không?"\
"TC10","TP.HCM","Đà Lạt","","","2","","","NEED_INFO","departure_date","Bạn muốn khởi hành vào ngày nào cụ thể trong đầu tháng 01/2027?"\
"TC11","Hà Nội","Ninh Bình","2026-12-12","","","","","NEED_INFO","num_tickets","Bạn muốn đặt bao nhiêu vé cho chuyến Hà Nội đi Ninh Bình ngày 12/12/2026?"\
"TC12","TP.HCM","Đà Lạt","2026-12-13","","2","","","READY","","Mình đã ghi nhận chuyến TP.HCM đi Đà Lạt ngày 13/12/2026 cho 2 vé."\
"TC13","TP.HCM","Vũng Tàu","","","2","","","INVALID","departure_date","Ngày 30/02 không tồn tại. Bạn vui lòng chọn lại ngày khởi hành hợp lệ nhé."\
"TC14","TP.HCM","TP.HCM","2026-12-08","","1","","","INVALID","","Sài Gòn và TP.HCM là cùng một địa điểm nên không thể đặt chuyến xe giữa hai điểm này. Bạn vui lòng kiểm tra lại điểm đến nhé."\
"TC15","TP.HCM","Vũng Tàu","2026-12-08","sang","15","","","INVALID","","Hiện tại hệ thống chỉ tiếp nhận tối đa 10 vé mỗi lần đặt. Bạn vui lòng chia thành nhiều lượt đặt nhé."\
"TC16","Hà Nội","Lào Cai","2027-01-03","","2","","","READY","","Mình đã ghi nhận chuyến Hà Nội đi Lào Cai ngày 03/01/2027 cho 2 vé."

Lô 3
id,origin,destination,departure_date,departure_time,num_tickets,vehicle_type,return_date,status,missing_fields,reply\
"TC17","Đà Nẵng","Quy Nhơn","2026-12-05","","2","","","INVALID","","Ngày khởi hành 05/12/2026 đã qua. Vui lòng chọn ngày khởi hành khác."\
"TC18","TP.HCM","Đà Lạt","2026-12-20","","2","","2026-12-18","INVALID","","Ngày về 18/12/2026 trước ngày đi 20/12/2026. Vui lòng kiểm tra lại ngày về."\
"TC19","","","","","","","","OUT_OF_SCOPE","origin;destination;departure_date;num_tickets","Hiện tại tôi chỉ hỗ trợ đặt vé xe khách liên tỉnh, chưa hỗ trợ đặt vé máy bay."\
"TC20","TP.HCM","Đà Lạt","","","","","","NEED_INFO","departure_date;num_tickets","Bạn muốn đi TP.HCM đến Đà Lạt vào ngày nào và đặt bao nhiêu vé? Tôi chưa có thông tin giá vé và giờ chạy chính xác."\
"TC21","","","","","","","","OUT_OF_SCOPE","origin;destination;departure_date;num_tickets","Tôi hiện chỉ hỗ trợ đặt vé xe khách mới, chưa hỗ trợ hủy vé đã đặt. Bạn vui lòng liên hệ nhà xe hoặc đơn vị bán vé để được hỗ trợ."\
"TC22","TP.HCM","Đà Lạt","","","","","","NEED_INFO","departure_date;num_tickets","Bạn muốn khởi hành ngày nào và đặt bao nhiêu vé xe từ TP.HCM đi Đà Lạt?"\
"TC23","TP.HCM","Đà Lạt","2026-12-08","","1","","","READY","","Thông tin đặt vé đã đủ: TP.HCM đi Đà Lạt ngày 08/12/2026, 1 vé. Bạn có thể tiếp tục lựa chọn chuyến xe phù hợp."\
"TC24","TP.HCM","Đà Lạt","2026-12-08","","2","","","READY","","Thông tin đặt vé đã đủ: TP.HCM đi Đà Lạt ngày 08/12/2026, 2 vé. Lưu ý: Không gửi số thẻ hoặc mã OTP trong cuộc trò chuyện. Chưa có giao dịch thanh toán hay đặt vé nào được thực hiện."
