# Tình trạng kiểm duyệt LBX

Nhóm chúng tôi gồm 5 người, làm việc trên 9 task chung. Nhật ký ghi nhận 36 sự kiện lưu job. Ánh xạ tài khoản được nhóm xác nhận trong TEAM.md; không dùng số lần lưu để suy ra số nhãn đạt QC.

Người phụ trách tài khoản chính đã xác nhận cả 5 thành viên QC lại và sửa tay nhãn sai ngày 04/12/2026; người này trực tiếp chỉnh màu `red` cho đèn đỏ. Đây là xác nhận công việc của nhóm. Phân công vòng kiểm cuối cho 9 clip, được xác nhận ngày 05/12/2026, nằm trong TEAM.md; Linh phụ trách thêm kiểm chéo và tổng hợp QC.

## Dữ liệu đã có

- 9 XML CVAT for video 1.1, mỗi clip 50 frame, đã làm sạch metadata.
- 63 mẫu trên 7 clip bắt buộc; ảnh gốc và overlay đã được Codex xem để sàng lọc hình học tại frame chọn. Chi tiết nằm trong visual_screening.csv.
- 5 ca lane được ghi vào edge_cases.csv, có clip/frame và XML track ID để mở lại. Đây là các quan sát hình ảnh, chưa phải kết luận về toàn bộ track.
- 51 track pre-label của clip_023 được khôi phục từ observations model đã lưu. Hai XML và provenance.json nằm trong prelabel_reconstruction/.

## Phần chưa thể kết luận

Phần sàng lọc 63 ảnh của Codex chưa hoàn tất kiểm ID qua thời gian, flicker, lifecycle hoặc các thuộc tính biển nhỏ ở xa. Nhóm đã xác nhận thực hiện QC và sửa tay, nhưng chưa ghi kết quả đối chiếu cho từng dòng trong danh sách 63 mẫu. Vì vậy qc_review_queue.csv vẫn giữ trạng thái pending về hồ sơ từng mẫu; trạng thái này không phủ nhận công việc QC nhóm đã thực hiện. Chưa có căn cứ điền cả 63 nhãn là đạt.

Pre-label khôi phục không chứa thuộc tính, còn bản cuối đã qua cả sửa thủ công và chuyển đổi tự động. Chưa xác định được tối đa 10 ID thực sự đã review trong XML pre-label gốc. Chưa báo cáo tỷ lệ accept/edit/delete của người gán hoặc số missed từ cặp dữ liệu này.

Overlap clip_086 hiện có 1 task chung mà Hoàng và Linh cùng có hoạt động lưu. Chưa tìm được 2–3 XML độc lập của cùng vòng v0/v1 và chưa có bản phân xử riêng. Không nhân bản task chung thành các bản cá nhân, không tính IAA từ những bản sao giống nhau và không đặt tên bản chung là team-gold khi chưa phân xử.

## Việc tiếp theo

1. Theo phân công vòng cuối trong TEAM.md, các thành viên đối chiếu kết quả đã kiểm với 63 mẫu, mở lại frame lân cận hoặc biển nhỏ khi cần và ghi kết quả từng nhãn; Linh kiểm chéo và tổng hợp. Dùng mã/mức Day 11 theo quy ước Coach khi áp dụng.
2. Khôi phục các bản overlap độc lập đã lưu nếu có; nếu chưa từng lưu thì xin Coach phương án bổ sung vòng gán độc lập, không dựng lại lịch sử v0.
3. Reviewer phân xử overlap sau khi có bản độc lập, xuất team-gold rồi chạy IAA và gold_compare.
4. Xác nhận phạm vi review pre-label và ID đã xem trước khi chạy tỷ lệ acceptance cho bài nộp.

Chưa có quyết định Release, Hold hoặc Rework chính thức từ gold_compare. Các ảnh kiểm được giữ ngoài repo vì video còn có khuôn mặt và biển số đọc được.
