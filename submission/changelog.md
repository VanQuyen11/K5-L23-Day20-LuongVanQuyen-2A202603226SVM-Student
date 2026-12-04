# Nhật ký chỉnh bản nháp guideline

| Rule ID | Thay đổi | CR | Căn cứ và phạm vi | Trạng thái |
|---|---|---|---|---|
| R-LBX-4 | Làm rõ drivable dùng mask tô bằng brush, kiểm từng frame | CR-LBX-01 | Yêu cầu trực tiếp của người dùng; 1 lớp trên 9 clip; giữ 4 lớp khác trong guideline | Đã được người dùng yêu cầu áp dụng trên CVAT; chưa có Coach duyệt ngoại lệ schema bài nộp |
| R-LBX-6 | Thêm điều kiện mặt trước biển hướng về xe quay video và phục vụ chiều xe đang đi; ca không rõ chuyển review | CR-LBX-02 | Yêu cầu trực tiếp của người dùng; thêm 1 quy tắc cho traffic_sign | Đã sửa bản nháp; chưa sửa annotation CVAT; chưa có Coach duyệt |
| R-LBX-4 | Thay mask Shape bằng polygon Track có tô màu; chuyển từ bản đang lưu trên CVAT để giữ phần đã sửa | CR-LBX-03 | Người dùng đã đồng ý; 1 lớp trên 9 clip; thay thế CR-LBX-01 | Người dùng duyệt chuyển đổi; nhóm cần review ID và thuộc tính; chưa có Coach duyệt |
| R-LBX-7 | Giới hạn 3–40 đỉnh cho mỗi polygon của mọi lớp; giữ ID và thuộc tính khi giảm điểm | CR-LBX-04 | Yêu cầu trực tiếp của người dùng; áp dụng cả Shape và keyframe Track trên 9 clip | Người dùng yêu cầu áp dụng; nhóm cần review độ lệch biên; chưa có Coach duyệt |

Đây là nhật ký bản nháp, không phải bằng chứng CR đã được Coach duyệt. Chưa có kết quả IAA/QC để kết luận thay đổi cải thiện chất lượng.
