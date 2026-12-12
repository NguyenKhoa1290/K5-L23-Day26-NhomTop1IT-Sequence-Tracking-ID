# Báo cáo cá nhân — Bùi Văn Thắng — 2A202603150

> Khuôn báo cáo; thành viên tự điền kết quả thực tế, không xem phần phân công là việc đã hoàn thành.

## 1. Thông tin

- CVAT Phase 1: [Task 62 / Job 80](http://localhost:8080/tasks/62/jobs/80); tài khoản dùng chung theo phân công.
- Họ tên: Bùi Văn Thắng
- MSSV: 2A202603150
- Email: [Tự điền nếu cần]
- STT / tệp JSON: 4 / `4.json`
- Frame phụ trách: 11–16 (tính cả frame gối)
- Vai trò: QC, ghi biên bản kiểm chéo và theo dõi sửa lỗi
- Kiểm chéo phần của: Trịnh Xuân Toàn

## 2. Công việc được giao

- Gán độc lập frame 0 và 12 cùng nhóm để hiệu chỉnh.
- Phase 1: gán cuboid trên khúc phụ trách; lưu bản gốc trước kiểm chéo.
- Kiểm chéo theo phân công, tự sửa phần của mình; đối chiếu với người liền kề tại frame gối.
- Phase 2: nối Track, nhận / bàn giao `gid`, lưu bản gốc trước kiểm chéo.
- Thực hiện vai trò bổ sung nêu trên và tự nộp link repo trên LMS.

## 3. Công việc thực tế

- Hiệu chỉnh frame 0 và 12, đóng góp vào quyết định chung: Xác nhận quy ước nhóm xếp xe buýt lớn vào lớp `Van` (ghi nhận tại `QUYET_DINH.md #1`); áp dụng các quyết định chung `#1–#4` trong quá trình kiểm chéo.
- Phase 1: Tự hoàn tất bản Shape trên CVAT Job 80 (frame `11–16`), sau đó xuất (AI hỗ trợ chuyển định dạng từ Datumaro 3D sang `annotations.json` giữ nguyên hình học/thuộc tính) và bảo quản thành `nop_bai/p1/4.json` cùng bản gốc `nop_bai/p1/goc/4.json` (trùng SHA256 `fb9bec5c...`, `50` Shape: `9/10/10/9/7/5` theo frame `11–16`; `8 Car`, `11 Van`, `28 Pedestrian`, `3 Cyclist`; `0` Track, `gid` trống). Bản hiện tại còn các điểm lệch ở frame gối `11` và `16` chờ xử lý trên `4.json` (giữ nguyên `goc/4.json`).
- Kiểm chéo, lỗi phát hiện và sửa:
  - Hoàn thành kiểm chéo chính thức phần Trịnh Xuân Toàn (Job 81, frame `16–24`, bản `12:03` gồm `80` Shape; AI hỗ trợ chạy kiểm tra hình học PCD theo `x_ego` và đối chiếu ảnh camera) và ghi 5 nhóm lỗi vào `KIEM_CHEO.md`: `13` khối ngoài ảnh camera + `1` cặp trùng ở f17, xe buýt `Van` ngược hướng `180°` và quá ngắn, 2 xe đỗ trái Opel Corsa (ngược `180°`, thiếu f19) & Mercedes SLK (thiếu f21, quá lớn), xe VW T4 sai lớp `Car→Van` + thiếu `truncated=có`, và nhóm Pedestrian (`1` khối lơ lửng `+0,96 m` f20, hướng 3 người phải nhảy loạn, 2 người trái nhỏ/ngược hướng).
  - Hậu kiểm độc lập bản `nop_bai/p1/5.json` (`77/77 manual`, `12:20`) của Toàn và xác nhận đạt cả 5/5 mục QC (`0` lỗi ngoài ảnh/`<10` điểm/`>40 m`/hướng/lớp).
  - Đối chiếu 2 frame gối `11` (`3.json` ↔ `4.json`) và `16` (`4.json` ↔ `5.json`), đồng thời chạy thử `tools/ghep.py` ngoài repo trên đủ 5 tệp (`282` khối, `0` lỗi khác lớp, `51` dòng bất đồng frame gối) để nhóm xử lý trước khi chốt `nop_bai/p1/nhom.json`.
- Phase 2, bàn giao `gid` và xử lý ca khó: [Chưa thực hiện — chờ chốt Phase 1 và tạo task P2]
- Vai trò bổ sung / đóng góp khác: Thực hiện vai trò QC (ghi biên bản `KIEM_CHEO.md`, theo dõi sửa lỗi của Toàn, tổng hợp sai lệch 4 frame gối toàn nhóm và cập nhật bảng tiến độ `TEAM.md`).

## 4. Minh chứng

Điền thời điểm, commit, dòng sổ hoặc kết quả liên quan sau khi có dữ liệu.

- Bản gốc: `nop_bai/p1/goc/4.json` (`50` Shape, SHA256 `fb9bec5c26ae48d8b63bf3b7ad733243965d92b12e0d486679330f36d2684d4c`, commit `c0ef91c`); `nop_bai/p2/goc/4.json` [Chưa có].
- Bản sau kiểm chéo: `nop_bai/p1/4.json` (hiện trùng bản gốc, chờ chỉnh frame gối `11/16`); `nop_bai/p2/4.json` [Chưa có].
- Mục liên quan trong `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`: `QUYET_DINH.md #1`; `KIEM_CHEO.md` các dòng QC `Thắng → Toàn`, frame gối `11`, `16` và tổng hợp chạy thử `ghep.py` (commit `7ebfa96` và commit hậu kiểm `12:26`); `SO_ID.csv` [Chưa phát sinh ở Phase 1].
- Minh chứng khác: Chạy `tools/kiem_tra.py --phase 1 --so-nguoi 5` xác nhận đủ `5/5` tệp cá nhân và bản gốc (chỉ còn thiếu `nop_bai/p1/nhom.json`).

## 5. Tự đánh giá và bài học

- Kết quả, khó khăn, cách xử lý: Gặp lỗi upload tus qua tunnel (`HEAD` trỏ `localhost:8080`) nên chuyển sang chỉnh trực tiếp trên CVAT và xuất qua Datumaro 3D (tắt Save images) để giữ nguyên hình học; xử lý lỗi mã hóa cp1252 trên PowerShell bằng `PYTHONIOENCODING=utf-8`; phát hiện hệ tọa độ PCD là tọa độ thế giới (`x_ego` dịch chuyển theo frame) để không bắt nhầm lỗi `>40 m` hay bỏ sót vật ngoài FOV camera khi QC.
- Bài học và đề xuất cải thiện: Luôn đối chiếu trực tiếp ảnh camera kèm PCD theo vị trí `x_ego` từng frame và thống nhất sớm frame gối trước khi ghép `nhom_p1.json` (vì `ghep.py` lấy frame gối theo người đứng trước).
- Tình trạng tự nộp LMS: [Chưa nộp — chờ hoàn tất Phase 2 và báo cáo cuối]
