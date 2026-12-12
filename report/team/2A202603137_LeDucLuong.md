# Báo cáo cá nhân — Lê Đức Lượng — 2A202603137

> Khuôn báo cáo; thành viên tự điền kết quả thực tế, không xem phần phân công là việc đã hoàn thành.

## 1. Thông tin

- CVAT Phase 1: [Task 62 / Job 79](http://localhost:8080/tasks/62/jobs/79); tài khoản dùng chung theo phân công.
- Họ tên: Lê Đức Lượng
- MSSV: 2A202603137
- Email: [Tự điền nếu cần]
- STT / tệp JSON: 3 / `3.json`
- Frame phụ trách: 7–11 (tính cả frame gối)
- Vai trò: Quản lý sổ ID và theo dõi bàn giao gid
- Kiểm chéo phần của: Bùi Văn Thắng

## 2. Công việc được giao

- Gán độc lập frame 0 và 12 cùng nhóm để hiệu chỉnh.
- Phase 1: gán cuboid trên khúc phụ trách; lưu bản gốc trước kiểm chéo.
- Kiểm chéo theo phân công, tự sửa phần của mình; đối chiếu với người liền kề tại frame gối.
- Phase 2: nối Track, nhận / bàn giao `gid`, lưu bản gốc trước kiểm chéo.
- Thực hiện vai trò bổ sung nêu trên và tự nộp link repo trên LMS.

## 3. Công việc thực tế

- Hiệu chỉnh frame 0 và 12, đóng góp vào quyết định chung: [Chưa điền]
- Phase 1: người dùng xác nhận hoàn tất gán thủ công Job 79 (frame 7–11) trên Task 62; bản xuất Backup Task ngày 12/12/2026 (`12:17 GMT+7`) có 63 Cuboid Shape (`frame 7: 14`, `frame 8: 13`, `frame 9: 12`, `frame 10: 12`, `frame 11: 12`; gồm 39 `Pedestrian`, 10 `Van`, 9 `Car`, 5 `Cyclist`), 0 Track, `gid` trống, không có khối `x < 0`, đạt kiểm tra giá trị hữu hạn và kích thước dương. Đã tách đúng Job 79 ra `nop_bai/p1/3.json` và lưu bản gốc nguyên vẹn `nop_bai/p1/goc/3.json` (trùng SHA256 `5eaccd3d...`); chưa chốt hoàn tất Phase 1 toàn nhóm và còn đối chiếu/sửa các sai lệch frame gối 7 và 11 theo `KIEM_CHEO.md`.
- Kiểm chéo, lỗi phát hiện và sửa:
  - Đã kiểm chéo phần Phase 1 của Bùi Văn Thắng (`nop_bai/p1/4.json`, Job 80, frame 11–16, 50 Shape) đối chiếu PCD + 6 ảnh camera `frame_11..16.jpg` và 2 frame gối 11 (`3.json`), 16 (`5.json`), ghi 5 dòng chi tiết vào `KIEM_CHEO.md`: (1) 4 `Pedestrian` ngoài ảnh camera / sau xe cần xóa (`f13 (-8,48; 23,24)`, `f14 (16,43; -6,11)`, `f16 (23,58; -8,57) & (16,32; -7,83)`); (2) thiếu khối thấy rõ trên ảnh (5 vật ở f16 gồm xe buýt `Van`, `Car (23,4; 6,5)`, 2 `Ped` trái, 1 `Ped` phải; thiếu 1 `Ped` trái và 1 `Ped` phải suốt f11–15; thiếu `Car (15,7; 6,0)` f11); (3) lỗi hướng đảo `180°` (`Car (15,7; 6,0)` f12–13; `Ped (15,7; -5,1)` và `Ped (23,7; 8,0)` f11) và nhảy loạn (`Ped (22,6→23,6; -9,1..-8,6)` f11–16; `Ped (30,3; -3,25)` f16); (4) kích thước xe buýt `Van` co dần `9,70 → 6,54 m` (f11–15); (5) `50/50` khối chưa gán `truncated`/`occlusion`.
  - Phía khúc 3 (`3.json`, `0de2dd5`) đã khớp 100% lớp ở cả frame gối 7 và 11 (đã đổi VW xanh sang `Van`, đã xóa hết `x < 0`). Nhóm đã chốt commit `Phase 1` (`00aeab5`, `nop_bai/p1/nhom.json`, `ĐẠT Phase 1: 0 lỗi, 0 cảnh báo`), nên giữ nguyên thư mục `nop_bai/p1/` theo `RULES.md` và chuyển việc xử lý các mục góp ý còn lại (trùng đúp `Ped (22,5; -9,0)` f11, bổ sung vật thiếu, thống nhất kích thước) sang Phase 2 (`P2`).
- Phase 2, bàn giao `gid` và xử lý ca khó: [Chưa điền]
- Vai trò bổ sung / đóng góp khác: [Chưa điền]

## 4. Minh chứng

Điền thời điểm, commit, dòng sổ hoặc kết quả liên quan sau khi có dữ liệu.

- Bản gốc: `nop_bai/p1/goc/3.json` (63 Shape, SHA256 `5eaccd3d9bcac60969b2c1d6209e1ddbd88ce8e0e7f0d90f2e50a5d372f8b4ab`, xuất từ Backup Task 62 lúc 12:17 GMT+7 ngày 12/12/2026); `nop_bai/p2/goc/3.json` [Chưa có].
- Bản sau kiểm chéo: `nop_bai/p1/3.json` (hiện khớp bản gốc trước đợt sửa kiểm chéo tiếp theo); `nop_bai/p2/3.json` [Chưa có].
- Mục liên quan trong `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`: 5 dòng kiểm chéo `Lê Đức Lượng → Bùi Văn Thắng` trong `KIEM_CHEO.md` (frame 11–16, `4.json`); áp dụng `QUYET_DINH.md` #1–#4.
- Minh chứng khác: [Chưa điền].

## 5. Tự đánh giá và bài học

- Kết quả, khó khăn, cách xử lý: [Chưa điền]
- Bài học và đề xuất cải thiện: [Chưa điền]
- Tình trạng tự nộp LMS: [Chưa điền]
