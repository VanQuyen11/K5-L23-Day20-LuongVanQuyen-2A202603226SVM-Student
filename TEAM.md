# Nhóm Day 20

- Level học: chờ nhóm xác nhận L2 hoặc L3.
- Hình thức: nhóm 5 người.
- Mã nhóm: LBX. Phiên: D20-AI20k; session tag: b89154a4.
- Ánh xạ thành viên và tài khoản CVAT được nhóm xác nhận trong trao đổi; tài khoản GitHub của từng người chưa được cung cấp.

| Thành viên / bí danh | Tài khoản CVAT | Clip có hoạt động lưu | Số sự kiện lưu |
|---|---|---|---|
| Người phụ trách tài khoản chính | tuankkffdnc | clip_174; clip_354 | 10 |
| Lương Văn Quyến | lbx_annotator1 | clip_089; clip_152; clip_226; clip_406 | 18 |
| Phạm Việt Hoàng | lbx_annotator2 | clip_086 | 2 |
| Nguyễn Hoàng Thành | lbx_annotator3 | clip_023; clip_083 | 3 |
| Nguyễn Thảo Linh | lbx_annotator4 | clip_086 | 3 |

Nhóm chúng tôi đã kiểm duyệt và gán lại trên 9 task dùng chung. Nhật ký CVAT ghi nhận 36 sự kiện `save:job` của 5 tài khoản. Số sự kiện lưu không phải số nhãn đã kiểm; nhật ký này cũng không tạo ra các bản gán độc lập v0/v1. Bằng chứng tổng hợp nằm ở `submission/qa/20261204_173718/contributor_activity.csv`.

Codex hỗ trợ pre-label, chuyển đổi hình học, xuất nhãn, chạy kiểm tự động và sàng lọc hình ảnh. Các ghi chú trong `visual_screening.csv` do Codex thực hiện, chưa thay thế kết quả kiểm track theo thời gian hoặc xác nhận của reviewer nhóm.

## Xác nhận công việc ngày 04/12/2026

Theo xác nhận của người phụ trách tài khoản chính, cả 5 thành viên đã QC lại phần clip được phụ trách và sửa tay các nhãn nhầm lẫn hoặc sai trong ngày 04/12/2026. Người phụ trách tài khoản chính trực tiếp kiểm và chỉnh thuộc tính `traffic_light.color` thành `red` đối với đèn đỏ. Xác nhận này ghi nhận công việc thực tế của nhóm; số nhãn đạt/lỗi và tỷ lệ QC sẽ lấy từ phiếu ghi từng nhãn, không suy ra từ 36 sự kiện lưu.

## Phân công vòng kiểm cuối

Bảng dưới được nhóm xác nhận ngày 05/12/2026. Đây là phân công vòng kiểm cuối, không thay đổi bảng lịch sử hoạt động ở trên. 9 clip được chia cho 5 người: 4 người phụ trách 2 clip và 1 người phụ trách 1 clip cùng nhiệm vụ tổng hợp.

| Thành viên / bí danh | Clip kiểm cuối | Nhiệm vụ bổ sung |
|---|---|---|
| Người phụ trách tài khoản chính | clip_174; clip_354 | Điều phối; đối chiếu thuộc tính màu đèn |
| Lương Văn Quyến | clip_089; clip_152 | Ghi kết quả kiểm theo clip/frame/track ID |
| Phạm Việt Hoàng | clip_086; clip_226 | Ghi kết quả kiểm theo clip/frame/track ID |
| Nguyễn Hoàng Thành | clip_023; clip_083 | Ghi kết quả kiểm theo clip/frame/track ID |
| Nguyễn Thảo Linh | clip_406 | Kiểm chéo và tổng hợp phiếu QC của nhóm |

## Phần việc theo lời từng thành viên

- **Tài khoản chính:** Tôi phụ trách điều phối nhóm. Ngày 04/12, tôi kiểm và sửa nhãn, trong đó có việc chọn `red` cho đèn đỏ. Nhật ký có hoạt động lưu của tôi ở clip_174 và clip_354; tôi tiếp tục phụ trách hai clip này trong vòng kiểm cuối.
- **Lương Văn Quyến:** Tôi tham gia QC và sửa tay nhãn sai. Nhật ký ghi nhận tôi lưu clip_089, clip_152, clip_226 và clip_406. Trong vòng kiểm cuối, tôi phụ trách clip_089 và clip_152, ghi kết quả theo frame và track ID.
- **Phạm Việt Hoàng:** Tôi tham gia QC và sửa lại clip_086 trên task chung. Trong vòng kiểm cuối, tôi phụ trách clip_086 và clip_226, đối chiếu nhãn với guideline và ghi các ca cần xử lý.
- **Nguyễn Hoàng Thành:** Tôi tham gia QC và chỉnh sửa clip_023 và clip_083. Tôi tiếp tục kiểm hai clip này trong vòng cuối và ghi kết quả để nhóm tổng hợp.
- **Nguyễn Thảo Linh:** Tôi tham gia QC và chỉnh sửa clip_086 trên task chung. Trong vòng kiểm cuối, tôi phụ trách clip_406, đồng thời kiểm chéo và tổng hợp phiếu QC của nhóm.

Các đoạn trên được biên soạn từ xác nhận của nhóm và nhật ký tài khoản. Phần phân công vòng cuối là nhiệm vụ đã giao, chưa phải xác nhận mọi đầu ra của vòng này đã hoàn thành.

Nếu lớp yêu cầu đối chiếu MSSV, điền thông tin đó qua kênh nộp của lớp.
