# Guideline v0 — LBX — Road v2.0

**BẢN NHÁP để nhóm review, chưa phải guideline đã duyệt.** Phiên: `b89154a4`. Phạm vi: overlap `clip_086` và 6 clip riêng trong `session.md`; 2 clip stretch là tùy chọn. Mỗi clip có 50 frame, 5 fps, rộng 1280 px. Nhóm cần xác nhận video tải lại từ nguồn có được Coach chấp nhận và đáp ứng yêu cầu làm mờ trước khi dùng cho bài nộp.

## 1. Phạm vi đề xuất: 5 lớp

| Lớp | Hình học và thuộc tính bắt buộc | Cách gán |
|---|---|---|
| `lane` | Polyline; `position`: L1/R1/L2/R2/other; `style`: solid/dashed; `color`: white/yellow/other; `kind`: single/double | Theo tâm vạch sơn nhìn thấy; L1/R1 gần làn xe đang chạy, L2/R2 xa hơn. Không dùng biên vùng đường để suy ra vạch. |
| `road_curb` | Polyline; không có thuộc tính | Theo ranh giới bó vỉa và mặt đường nhìn thấy; không gán mép xe hoặc bóng đổ. |
| `drivable` | Polygon **Track** có tô màu trên CVAT; `area_type`: direct/alternative | Tạo Track cho vùng mặt đường nhìn thấy có thể chạy; chỉnh biên bằng các đỉnh polygon. Giữ ID khi cùng vùng còn liên tục qua các frame, đặt outside khi vùng biến mất. Giữ phần người gán đã sửa; chia thành nhiều polygon nếu cần để không tô kín lỗ hoặc vật che. direct là vùng đang đi, alternative là vùng có thể chuyển sang. Kiểm từng frame, không suy rộng xuyên vật che. |
| `traffic_light` | Rectangle; `color`: red/yellow/green/off/unknown; `type`: vehicle/pedestrian/beacon | Ôm cụm đèn tín hiệu, không gồm cột. Đọc màu đang sáng; không rõ dùng unknown, không mặc định red hoặc off. |
| `traffic_sign` | Rectangle; `group`: prohibitory/mandatory/warning/information/supplementary/other | Chỉ gán biển có mặt chứa nội dung hướng về phía xe quay video, phục vụ hướng lưu thông của xe (R-LBX-6). Rectangle ôm mặt biển, không gồm cột; không gán mặt lưng biển hoặc bảng quảng cáo. Chọn nhóm theo nội dung quan sát được. |

Lý do đề xuất: cả 5 lớp có đầu ra từ bộ pre-label chuyên biệt hiện tại; đây chỉ là bằng chứng model có dự đoán, không xác nhận nhãn đúng. Nhóm phải kiểm tra sự hiện diện trong clip rồi chốt cùng phạm vi cho cả 2 vòng. `crosswalk`, `stop_line`, `road_arrow`, `road_text` nằm ngoài phạm vi bản nháp này; chưa yêu cầu xóa nhãn hiện có. Không gán xe hoặc người.

## 2. Bảy quy tắc video — bản nháp v0 cập nhật

1. **[R-LBX-1] ID ổn định:** Khi cùng một đối tượng còn được nhận diện qua các frame, giữ 1 track ID; không tạo track mới chỉ vì model ngắt đoạn. Kiểm tất cả 50 frame, không đổi ID giữa 2 đối tượng.
2. **[R-LBX-2] Bị che:** Khi còn thấy một phần đối tượng, chỉnh hình học theo phần nhìn thấy và bật occluded; khi không thấy hoàn toàn, đặt outside tại frame đầu tiên không thấy. Không để hình nội suy chạy xuyên khoảng vắng; chỉ nối lại ID nếu xác nhận cùng đối tượng.
3. **[R-LBX-3] Kết thúc track:** Khi đối tượng rời hình hoặc không còn hiện diện, đặt outside ở frame đầu tiên vắng mặt; không kéo nhãn đến frame 49 theo mặc định. Track còn nhìn thấy ở frame 49 được kết thúc ở frame đó.
4. **[R-LBX-4] Bắt đầu track:** Khi xuất hiện đối tượng mới, bắt đầu tại frame đầu tiên nhìn thấy và tạo ID riêng. Kiểm đủ lớp, kiểu hình học và thuộc tính trong bảng; chỉnh keyframe khi nội suy lệch. Mục tiêu kiểm chéo polyline là độ lệch trung bình ≤5 px; ngưỡng ghép của script ≤20 px không đồng nghĩa chất lượng đạt.
5. **[R-LBX-5] Màu đèn:** Khi trạng thái đèn thay đổi, đặt keyframe và cập nhật color tại đúng frame đầu tiên thấy trạng thái mới. Kiểm từng frame quanh chuyển màu; không tự sửa một trạng thái ngắn chỉ vì script báo flicker. Giá trị mặc định và confidence của model không thay thế quan sát.
6. **[R-LBX-6] Hướng mặt biển:** Chỉ gán `traffic_sign` khi mặt có ký hiệu/chữ quay về phía xe đang tiến tới, tức mặt biển đối diện hướng chuyển động của xe quay video và hướng dẫn cho chiều xe đang đi. Không gán mặt lưng biển, biển quay sang hướng đường khác hoặc biển phục vụ chiều xe đối diện. Biển nhìn xiên vẫn được gán nếu xác định được mặt trước và hướng áp dụng; không yêu cầu mặt biển vuông góc tuyệt đối với camera. Nếu chỉ thấy cạnh biển hoặc chưa xác định được hướng áp dụng, ghi ca cần review và không tự suy đoán. Quy tắc được thêm theo CR-LBX-02.
7. **[R-LBX-7] Tối đa 40 đỉnh polygon:** Mỗi polygon của `drivable` và mọi lớp polygon khác có từ 3 đến 40 đỉnh, không tính lặp điểm đầu để đóng hình. Quy định áp dụng cả Shape và các keyframe trong Track. Ưu tiên đỉnh tại góc và chỗ đổi hướng biên; không thêm đủ 40 điểm nếu ít hơn đã mô tả được vùng. Khi giảm điểm, lấy bản đang lưu trên CVAT có phần người gán đã sửa; giữ ID, frame và thuộc tính. Giảm đỉnh có thể làm biên lệch nhẹ nên phải kiểm vùng tô, phần lõm và vật che sau xử lý. Giới hạn này không đổi kiểu hình học của các lớp rectangle hoặc polyline. Quy tắc được thêm theo CR-LBX-04.

## 3. Kiểm thử và ca chưa rõ

**Cập nhật bản nháp theo CR-LBX-03, thay thế CR-LBX-01, liên quan R-LBX-4:** `drivable` dùng polygon Track trên cả 9 clip, phù hợp kiểu polygon của Road v2.0. CVAT local không hỗ trợ mask brush dạng Track. Khi chuyển đổi, lấy mask đã lưu trên CVAT gồm các chỉnh sửa thủ công; không dùng lại pre-label cũ. Giữ vùng được tô và các lỗ bằng nhiều polygon khi cần; kiểm hình học từng frame sau chuyển đổi. Mỗi frame quan sát có keyframe để tránh nội suy làm thay đổi phần đã sửa. Màu phủ và độ trong suốt chỉ là hiển thị; tăng Shape opacity trong Appearance nếu vùng tô quá nhạt. Model không xác nhận `area_type`; annotator vẫn phải kiểm tra thuộc tính và ID. 4 lớp còn lại giữ kiểu hình học trong bảng.

Trước khi chốt, nhóm gán thử 3 frame và ghi ít nhất 3 ca thật vào `edge_cases.csv`, kèm clip/frame, Rule ID và lý do. Chưa điền ví dụ dương/âm vì chưa có ví dụ được nhóm xác nhận. Các vấn đề cần thử: vạch mờ, che khuất toàn phần, đèn không rõ màu và ranh giới direct/alternative.

2–3 annotator gán overlap trên task riêng, giữ XML v0 độc lập trước khi trao đổi. Pre-label và track tự động phải review; không dùng chúng làm team-gold hoặc kết quả IAA. Mọi sửa quy tắc sau khi chốt v0 phải qua CR, giữ nguyên Rule ID và ghi changelog. Nguồn: `svmlab/taxonomy.py`, `README.md`, `lab/AGENTS.md`, `SUBMISSION.md` của repo. Khi hoàn thiện, rút gọn và xuất `guideline_v0.pdf` tối đa 1 trang theo mẫu nộp.
