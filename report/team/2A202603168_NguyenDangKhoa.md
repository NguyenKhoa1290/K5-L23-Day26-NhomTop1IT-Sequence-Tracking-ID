# Báo cáo cá nhân — Nguyễn Đăng Khoa — 2A202603168

> Báo cáo theo hiện vật và biên bản đã ghi nhận; trạng thái LMS giữ theo xác nhận của từng thành viên.

## 1. Thông tin

- CVAT Phase 2: [P2-Khoa — Task 64 / Job 83](http://localhost:8080/tasks/64/jobs/83); bản ghép [P2-Nhom — Task 65 / Job 84](http://localhost:8080/tasks/65/jobs/84).
- CVAT Phase 1: [Task 62 / Job 77](http://localhost:8080/tasks/62/jobs/77); tài khoản dùng chung theo phân công.
- Họ tên: Nguyễn Đăng Khoa
- MSSV: 2A202603168
- STT / tệp JSON: 1 / `1.json`
- Frame phụ trách: 0–3 (tính cả frame gối)
- Vai trò: Trưởng nhóm; quản lý repo, ghép bài và tổng hợp báo cáo
- Kiểm chéo phần của: Phạm Văn Hùng

## 2. Công việc được giao

- Gán độc lập frame 0 và 12 cùng nhóm để hiệu chỉnh.
- Phase 1: gán cuboid trên khúc phụ trách; lưu bản gốc trước kiểm chéo.
- Kiểm chéo theo phân công, tự sửa phần của mình; đối chiếu với người liền kề tại frame gối.
- Phase 2: nối Track, nhận / bàn giao `gid`, lưu bản gốc trước kiểm chéo.
- Thực hiện vai trò bổ sung nêu trên và tự nộp link repo trên LMS.

## 3. Công việc thực tế

- Hiệu chỉnh frame 0 và 12: chưa có minh chứng gán độc lập hoặc số liệu so sánh của Khoa; không xác nhận đã hoàn thành bước này. Quy ước áp dụng theo QUYET_DINH #1–#4 và kiểm chéo frame gối.
- Phase 1: người dùng xác nhận hoàn tất Job 77; API ghi nhận 56 Cuboid Shape, mỗi frame 0–3 có 14 khối. Đã xuất `nop_bai/p1/1.json` và lưu bản gốc tại `nop_bai/p1/goc/1.json` trước đợt kiểm chéo tiếp theo. Kiểm tra cấu trúc đạt; chưa kết luận chất lượng hình học hoặc hoàn tất Phase 1 toàn nhóm.
- Kiểm chéo: đã nhận xét phần Phase 1 của Phạm Văn Hùng (Job 78, frame 3–7) là tốt; ghi nhận tại `KIEM_CHEO.md`. Nhận xét này không thay thế việc xử lý các bất đồng frame gối đang ghi trong biên bản.
- Phase 2: theo yêu cầu Khoa, AI hỗ trợ nối 56 Shape thành 14 Track f0–3, gid 1–14; xuất `nop_bai/p2/1.json` và lưu bản gốc cùng nội dung. Ghép đủ 5 phần thành 20 Track trên 25 frame, 0 dòng bất đồng; `kiem_tra.py --phase 2 --so-nguoi 5` đạt 0 lỗi, 0 cảnh báo. Toàn chưa kiểm chéo độc lập phần mới này.
- Trưởng nhóm: quản lý ánh xạ STT/Job trong TEAM.md, ghép và push Phase 1 (00aeab5), Phase 2 (6bf8654), điều phối bảng gid và hoàn thiện hồ sơ bằng AI theo yêu cầu; nhập P2-Khoa Task64 và P2-Nhom Task65, xác minh dữ liệu qua API.

## 4. Minh chứng

Xuất lại Job 77 theo yêu cầu cập nhật lớp: bản làm việc `nop_bai/p1/1.json` có 56 Shape (8 Van, 8 Car, 36 Pedestrian, 4 Cyclist); bản gốc `goc/1.json` giữ nguyên. Phase 1 sau đó đã ghép tại commit `00aeab5`.

Minh chứng đối chiếu: các tệp, commit và sổ liên quan dưới đây.

- Bản gốc: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`.
- Bản sau kiểm chéo: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`.
- Sổ liên quan: QUYET_DINH #1/#3 (Van), SO_ID gid1–14 người cấp1; KIEM_CHEO dòng Khoa → Hùng và Toàn → Khoa/P2-nhóm (1d99ec8).
- Minh chứng khác: Task64/Job83 (14 Track), Task65/Job84 (20 Track), CSV ghép P2 có 0 bất đồng, kết quả kiểm định cuối trong báo cáo nhóm.

## 5. Tự đánh giá và bài học

- Kết quả kỹ thuật: P1 có 56 Shape, P2 có 14 Track; sửa lớp Van qua xuất lại, bảo quản bản gốc. Docker/Redis/vector từng gián đoạn; sau khôi phục đã nhập và đối chiếu API đúng JSON. P1 còn sai lệch gối được lưu trong CSV, không coi 0 lỗi cấu trúc là xác nhận khít hình học.
- Đề xuất từ kết quả thực tế: lưu minh chứng hiệu chỉnh ngay đầu buổi; kiểm frame gối trước chốt P1; phân biệt CVAT Track ID với gid; nội suy góc theo cung ngắn; không suy diễn hoàn thành LMS từ việc push Git.
- Tình trạng tự nộp LMS: chưa có xác nhận của Khoa; cần tự nộp link repo bằng tài khoản cá nhân.

## Bàn giao gid tại frame 3

Cấp gid 1–14 theo 14 Shape của Khoa ở frame 3; đối chiếu đúng lớp và tọa độ với Track đã gộp của Hùng, không suy đoán từ khoảng cách gần nhất. Sổ chính: `SO_ID.csv`; người cấp STT 1.

| gid | Track ID trong Task 63 / Job 82 | Lớp | Tọa độ x/y/z frame 3 (m) |
|---|---|---|---|
| 1 | 184 | Pedestrian | 12.912/-5.026/-0.796 |
| 2 | 185 | Car | 15.523/6.069/-1.022 |
| 3 | 186 | Pedestrian | 34.920/-3.797/-0.602 |
| 4 | 187 | Pedestrian | 12.912/-6.803/-0.730 |
| 5 | 188 | Van | 38.441/3.363/-0.842 |
| 6 | 189 | Pedestrian | 12.299/-8.243/-0.792 |
| 7 | 190 | Cyclist | 26.692/4.178/-0.919 |
| 8 | 191 | Pedestrian | 12.853/-7.501/-0.745 |
| 9 | 192 | Pedestrian | 35.126/-5.309/-0.781 |
| 10 | 193 | Car | 23.731/6.153/-0.874 |
| 11 | 194 | Pedestrian | 20.429/-9.213/-0.698 |
| 12 | 195 | Van | 29.723/0.312/-0.303 |
| 13 | 196 | Pedestrian | 12.733/-6.050/-0.768 |
| 14 | 197 | Pedestrian | 35.126/-4.693/-0.831 |

Hùng điền gid tương ứng cho các Track trên; Track ID nội bộ CVAT không phải gid. Vật mới sau bàn giao cấp từ 15, ghi sổ để người tiếp theo nhận. frame_dau/frame_cuoi hiện ghi phạm vi keyframe nhìn thấy đã xác minh trên Track của Hùng (bắt đầu frame 3); chưa xác nhận liên kết frame 0–2 của Khoa hoặc sau frame 7. Chưa thay đổi nhãn/Track trên CVAT.

## Chi tiết hoàn thiện Phase 2 bằng AI theo yêu cầu Khoa

- Neo gid theo 14 vật đã bàn giao ở f3; ghép lùi từng cặp frame cùng lớp bằng tối ưu tổng khoảng cách tâm XY, mỗi frame 14 vật, mỗi vật được dùng đúng một lần.
- Chuẩn kích thước theo f3 và nội suy hướng theo cung ngắn từ f0 đến f3, tránh góc 360° gây quay vòng. Giữ tâm gán sẵn, riêng gid3/14 ở f2 có 0/3 điểm LiDAR trong khối gốc được nội suy tâm từ f1/f3 và đặt Occluded; đặt Outside tại f4 để bản cá nhân không kéo dài ngoài khúc.
- Bản gốc `p2/goc/1.json` là bản đầu tiên AI tạo theo ủy quyền, trước kiểm chéo độc lập, không phải bản xuất thủ công từ CVAT. Tệp `p2/1.json` trùng SHA256 `9f589a01cd18dacddf23c6204d565f2922b9c387fde473962b9b7e652122c74e`.
- Sổ `SO_ID.csv` cập nhật frame_dau=0 cho gid1–14; giữ nguyên người cấp và frame cuối từ các khúc sau. Đối soát 20/20 gid đúng lớp/phạm vi, không trùng gid trong cùng frame.
- Hai backup ngoài repo: `C:/Users/Khoa/Downloads/D26-P2-Khoa.zip` và `C:/Users/Khoa/Downloads/D26-P2-Nhom.zip`. Ban đầu CVAT từ chối kết nối; sau khi Docker mở lại đã nhập lên Task 64 (Khoa), Task 65 (nhóm) và đối chiếu API thành công. Kết quả kiểm tra tự động không thay thế kiểm chéo hình học/ID độc lập.

Cập nhật: Toàn đã kiểm chéo độc lập phần Khoa và bản ghép nhóm tại `KIEM_CHEO.md` (commit `1d99ec8`), đạt 0 lỗi cứng và 0 lỗi ghép cả 4 frame gối. Task64/Job83 và Task65/Job84 đã được xác minh nhập CVAT thành công.
