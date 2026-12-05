# Phân tích lỗi sau kiểm duyệt — LBX

Nhóm chúng tôi gồm 5 thành viên, đã kiểm lại và sửa tay trên 9 task. Theo xác nhận của nhóm, 3 nhóm lỗi cần tập trung là màu đèn, nhận diện biển báo và độ phủ vùng đường. Các nhận xét dưới đây phân biệt xác nhận của nhóm với kết quả đọc XML hoặc quan sát ảnh; chưa dùng để tính số lỗi QC.

## 1. Đèn đỏ bị gán sai màu — R-LBX-5

**Người phụ trách tài khoản chính:** Tôi đã kiểm phần màu đèn và sửa các đèn đỏ về `traffic_light.color=red`. Trong phiên làm việc trước, tôi yêu cầu cập nhật toàn bộ traffic_light ở clip_354. Lần cập nhật đó được đọc lại xác nhận trên 30 track và 104 shape hiển thị. Đây là số lượng của lần cập nhật, không phải số lỗi màu được xác nhận độc lập.

Tôi kiểm màu đang sáng theo từng frame; khi chuyển trạng thái, thuộc tính phải đổi tại frame quan sát được. Tôi không dùng giá trị mặc định của model làm căn cứ. Clip_354 là clip stretch nên không đưa các nhãn này vào cỡ mẫu QC của 7 clip bắt buộc.

## 2. Biển báo bị nhận nhầm — R-LBX-6

Nhóm chúng tôi đã gặp nhầm lẫn ở lớp traffic_sign và sửa tay trong vòng kiểm. Khi kiểm lại, chúng tôi phân biệt mặt biển giao thông với bảng cửa hàng, cờ và vật trang trí; chỉ giữ mặt biển hướng về xe và phục vụ chiều lưu thông của xe. Thuộc tính group cần được kiểm từ nội dung biển.

Hai vị trí Codex đã đánh dấu để đối chiếu là clip_174/frame 6/XML track 7 (box bao bảng chữ đỏ vàng) và clip_406/frame 7/XML track 10 (box gần cờ và cây). Đây là vị trí cần phóng to xác nhận, không tự động kết luận cả 2 là lỗi. Các ghi chú gốc nằm trong visual_screening.csv của bộ QA.

## 3. Vùng drivable chưa tô hết — R-LBX-4 và R-LBX-7

Nhóm chúng tôi xác nhận có vùng đường chưa được tô đủ và đã bổ sung bằng thao tác gán tay. Khi kiểm cuối, chúng tôi xem tổng vùng của tất cả polygon drivable cùng frame để tránh nhầm một mảnh polygon nhỏ với toàn bộ vùng đường. Phần xe hoặc vật che phải được chừa ra; không tô xuyên vật che để tăng diện tích.

Drivable hiện dùng polygon Track, mỗi polygon tối đa 40 đỉnh. Lần chuyển mask sang polygon đã kiểm 450 frame với 0 pixel thay đổi ở bước chuyển đổi. Bước giảm đỉnh sau đó có độ lệch biên lớn nhất 5,18 px trên các polygon được xử lý, vì vậy nhóm cần đối chiếu lại các biên đã giản lược. Hai phép kiểm này đánh giá chuyển đổi dữ liệu, không chứng minh độ phủ nhãn đúng với cảnh thực tế.

## Cách ghi kết quả cuối

Mỗi kết quả QC cần clip, frame và track ID của XML cuối, kèm mã lỗi, mức độ và Rule ID nếu có lỗi. Bản ghi lỗi đã sửa cần phân biệt với lỗi còn tồn tại ở bản cuối. 63 mẫu đã chuẩn bị là danh sách để đối chiếu; chưa có bảng kết quả từng nhãn đủ để tính tỷ lệ lỗi. Chưa có các bản overlap độc lập để gọi 3 nhóm lỗi trên là bất đồng IAA hoặc báo F1/kappa/alpha.
