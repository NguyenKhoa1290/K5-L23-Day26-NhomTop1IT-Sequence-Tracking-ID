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

- Hiệu chỉnh frame 0 và 12, đóng góp vào quyết định chung: Áp dụng đủ 4 quy ước chung của nhóm tại `QUYET_DINH.md #1–#4` (xếp xe buýt và xe VW T4 ngược chiều vào lớp `Van`, xóa vật `x < 0` ngoài ảnh camera, vẽ khối người đi bộ ôm sát đám điểm) vào Job 79 (frame `7–11`) và trong quá trình kiểm chéo.
- Phase 1: người dùng xác nhận hoàn tất gán thủ công Job 79 (frame 7–11) trên Task 62; bản xuất Backup Task ngày 12/12/2026 (`12:17 GMT+7`) có 63 Cuboid Shape (`frame 7: 14`, `frame 8: 13`, `frame 9: 12`, `frame 10: 12`, `frame 11: 12`; gồm 39 `Pedestrian`, 10 `Van`, 9 `Car`, 5 `Cyclist`), 0 Track, `gid` trống, không có khối `x < 0`, đạt kiểm tra giá trị hữu hạn và kích thước dương. Đã tách đúng Job 79 ra `nop_bai/p1/3.json` và lưu bản gốc nguyên vẹn `nop_bai/p1/goc/3.json` (trùng SHA256 `5eaccd3d...`); chưa chốt hoàn tất Phase 1 toàn nhóm và còn đối chiếu/sửa các sai lệch frame gối 7 và 11 theo `KIEM_CHEO.md`.
- Kiểm chéo, lỗi phát hiện và sửa:
  - Đã kiểm chéo phần Phase 1 của Bùi Văn Thắng (`nop_bai/p1/4.json`, Job 80, frame 11–16, 50 Shape) đối chiếu PCD + 6 ảnh camera `frame_11..16.jpg` và 2 frame gối 11 (`3.json`), 16 (`5.json`), ghi 5 dòng chi tiết vào `KIEM_CHEO.md`: (1) 4 `Pedestrian` ngoài ảnh camera / sau xe cần xóa (`f13 (-8,48; 23,24)`, `f14 (16,43; -6,11)`, `f16 (23,58; -8,57) & (16,32; -7,83)`); (2) thiếu khối thấy rõ trên ảnh (5 vật ở f16 gồm xe buýt `Van`, `Car (23,4; 6,5)`, 2 `Ped` trái, 1 `Ped` phải; thiếu 1 `Ped` trái và 1 `Ped` phải suốt f11–15; thiếu `Car (15,7; 6,0)` f11); (3) lỗi hướng đảo `180°` (`Car (15,7; 6,0)` f12–13; `Ped (15,7; -5,1)` và `Ped (23,7; 8,0)` f11) và nhảy loạn (`Ped (22,6→23,6; -9,1..-8,6)` f11–16; `Ped (30,3; -3,25)` f16); (4) kích thước xe buýt `Van` co dần `9,70 → 6,54 m` (f11–15); (5) `50/50` khối chưa gán `truncated`/`occlusion`.
  - Phía khúc 3 (`3.json`, `0de2dd5`) đã khớp 100% lớp ở cả frame gối 7 và 11 (đã đổi VW xanh sang `Van`, đã xóa hết `x < 0`). Nhóm đã chốt commit `Phase 1` (`00aeab5`, `nop_bai/p1/nhom.json`, `ĐẠT Phase 1: 0 lỗi, 0 cảnh báo`), nên giữ nguyên thư mục `nop_bai/p1/` theo `RULES.md` và chuyển việc xử lý các mục góp ý còn lại (trùng đúp `Ped (22,5; -9,0)` f11, bổ sung vật thiếu, thống nhất kích thước) sang Phase 2 (`P2`).
  - **Phase 2:** Kiểm chéo chính thức `nop_bai/p2/4.json` của Bùi Văn Thắng (`4c285c5`, `11` Track + `4` Shape 1-frame `f11–16`, `15` `gid`): xác nhận đạt `0` lỗi thiếu/trùng/nhiều lớp `gid`, `0` khối `x < 0` (đã loại rác `f13` & bản trùng `f11`), nội suy `occluded` mượt (`max_dyaw ≤ 2,3°`), đạt `0` lỗi ghép `--track` tại cả hai đầu gối `f11` (`3.json` ↔ `4.json`) và `f16` (`4.json` ↔ `5.json`), ghi nhận thêm các biến thiên hướng/KT kế thừa từ `nhom_p1.json` vào `KIEM_CHEO.md`.
- Phase 2, bàn giao `gid` và xử lý ca khó:
  - Do CVAT devtunnel chung đã đóng, đã dựng bản Phase 2 khúc `f7–11` trực tiếp từ `nop_bai/p1/nhom.json` đúng schema CVAT (kèm gói `P2-Luong_backup.zip` ngoài repo, `testzip=None`), lưu thành `nop_bai/p2/3.json` và bản gốc `nop_bai/p2/goc/3.json` (trùng SHA256 `46875e3e...`).
  - Gồm **`14` Cuboid Track** (`gid = 1, 2, 3, 4, 5, 7, 9, 10, 11, 12, 13, 14, 16, 17`; đặt `occluded=true` nội suy góc ngắn nhất cho `gid=11` ở `f8–9`; đặt `outside=true` tại frame ngay sau frame cuối `f9/f10/f11/f12`) + **`3` Cuboid Shape 1-frame** tại `f7` (`gid = 6, 8, 15`), xóa 1 khối trùng đúp `Ped (22,50; -9,03)` ở `f11`.
  - Kế thừa trọn bộ `17` `gid` (`1–17`) từ `nop_bai/p2/2.json`, không phát sinh ID mới. Kiểm tra ghép `tools/ghep.py --track` trên chuỗi 4 người `2.json + 3.json + 4.json + 5.json` (`f3–24`) tạo đủ `20` Track, **`0` lỗi** tại cả 3 frame gối `7`, `11` và `16`.
- Vai trò bổ sung / đóng góp khác: Quản lý sổ `SO_ID.csv` và theo dõi bàn giao `gid` — đối soát tự động toàn bộ `20` dòng (`gid 1–20`) với `nop_bai/p2/{2,3,4,5}.json`, phát hiện và sửa `gid=4` có `frame_cuoi` thực tế là `8` (trước đó ghi `7`), bổ sung ghi chú khúc `P2-Luong` cho `gid 1–17` để khớp 100% lớp và khoảng frame.

## 4. Minh chứng

Điền thời điểm, commit, dòng sổ hoặc kết quả liên quan sau khi có dữ liệu.

- Bản gốc: `nop_bai/p1/goc/3.json` (`63` Shape, SHA256 `5eaccd3d9bcac60969b2c1d6209e1ddbd88ce8e0e7f0d90f2e50a5d372f8b4ab`, commit `0de2dd5`); `nop_bai/p2/goc/3.json` (`14` Track + `3` Shape 1-frame `f7–11`, SHA256 `46875e3e56b9f307d4701c64f355ec9bc91661b874080c50e071e17bc985794d`, 12/12/2026).
- Bản sau kiểm chéo: `nop_bai/p1/3.json` (khóa sau commit `Phase 1` `00aeab5`); `nop_bai/p2/3.json` (hiện trùng `goc/3.json`, đạt `0` lỗi ghép `--track` ở cả frame gối `7` và `11`).
- Mục liên quan trong `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`: `QUYET_DINH.md` `#1–#4`; `KIEM_CHEO.md` 5 dòng kiểm chéo Phase 1 (`963770a`) + 1 dòng kiểm chéo Phase 2 `Lê Đức Lượng → Bùi Văn Thắng`; `SO_ID.csv` đối soát đủ `20/20` dòng (cập nhật `gid=4` `frame_cuoi=8` và phạm vi `P2-Luong` cho `gid 1–17`).
- Minh chứng khác: `tools/kiem_tra.py --phase 1 --so-nguoi 5` đạt **`0 lỗi, 0 cảnh báo`**; `tools/kiem_tra.py --phase 2 --so-nguoi 5` xác nhận `nop_bai/p2/3.json`, `goc/3.json`, `SO_ID.csv` và báo cáo cá nhân đạt `0` lỗi (chỉ còn `3` lỗi thiếu `p2/1.json`, `goc/1.json` của Khoa và `p2/nhom.json`); ghép thử `2/3/4/5.json` (`f3–24`) ra `20` Track, `0` lỗi.

## 5. Tự đánh giá và bài học

- Kết quả, khó khăn, cách xử lý: Hoàn thành đầy đủ Phase 1 (`63` Shape `manual`), kiểm chéo Phase 1 & 2 cho khúc của Thắng, Phase 2 (`14` Track + `3` Shape, `0` lỗi ở cả hai đầu gối `7` và `11`) và đối soát `SO_ID.csv`. Khó khăn gặp phải là tách đúng phần tử job từ Backup Task chung 5 job (vì `tools/ghep.py` đọc `data[0]`), xử lý xung đột `AItalk.md`/`KIEM_CHEO.md` khi nhiều thành viên push song song, và CVAT devtunnel đóng vào cuối buổi — đã giải quyết bằng kiểm chứng trực tiếp trên PCD/ảnh gốc, rebase sạch và kiểm chéo tự động qua `tools/ghep.py` & `tools/kiem_tra.py`.
- Bài học và đề xuất cải thiện: Nên khóa quy ước kích thước/lớp và kiểm tra trùng đúp ngay trước khi chốt `nhom_p1.json` để giảm biến thiên ở Phase 2; luôn nội suy góc theo đường ngắn nhất (`remainder(..., 2π)`) cho frame `occluded` và đối soát `SO_ID.csv` theo chuỗi thực tế từng thành viên.
- Tình trạng tự nộp LMS: Chưa nộp (sẽ mở kiểm tra repo public ẩn danh và tự nộp link lên LMS trước 23h59 ngày 12/12/2026 ngay khi Khoa nộp `p2/1.json`, trưởng nhóm ghép `nop_bai/p2/nhom.json` và `tools/kiem_tra.py --phase 2 --so-nguoi 5` đạt `0 lỗi`).
