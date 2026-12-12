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
  - Phase 2: Hoàn tất kiểm chéo chính thức `nop_bai/p2/5.json` (`e7c7547`) của Trịnh Xuân Toàn (`12` Track + `2` Shape 1-frame, `14` `gid` gồm `18–20` mới, `76` lượt hiện) và chạy thử `tools/ghep.py --track` trên 4 tệp `2/3/4/5.json` → xác nhận **đạt `0` lỗi** qua cả 3 frame gối `7`, `11`, `16` (đã ghi vào `KIEM_CHEO.md`). Bản `nop_bai/p2/4.json` của Thắng cũng đã được Lượng kiểm chéo đạt `0` lỗi (`6b76fae`).
- Phase 2, bàn giao `gid` và xử lý ca khó:
  - Do máy chủ CVAT devtunnel tạm đóng, đã triển khai trực tiếp từ đầu vào chính thức `nop_bai/p1/nhom.json`, `nop_bai/p2/2.json` và `SO_ID.csv` (`gid 1–17`), đối chiếu quỹ đạo 10 frame trên PCD gốc (`f7→f17`) và dựng đúng schema CVAT (`nop_bai/p2/4.json`, `nop_bai/p2/goc/4.json` trùng SHA256 `3cb25248...`, kèm gói `D:\Downloads\P2-Thang_backup.zip` ngoài repo để kiểm tra trực quan khi CVAT mở lại).
  - Gồm **`11` Cuboid Track** (`gid = 1, 2, 3, 5, 7, 9, 10, 11, 12, 16, 17`; đặt `occluded=true` nội suy góc ngắn nhất cho `gid=16` f14 và `gid=17` f12–13; đặt `outside=true` sau frame cuối) + **`4` Cuboid Shape 1-frame** (`gid = 6` f16, `13` f14, `14` f11, `15` f14).
  - Xử lý ca khó & bàn giao ID: chứng minh bằng quỹ đạo PCD liên tục `f7→f16` rằng `f16 Ped (16,32; -7,83)` khớp **`gid=6`** (sai số `0,08 m`), `f14 Ped (16,43; -6,11)` là **`gid=13`**, `f14 Car (32,02; 6,61)` là **`gid=15`** (Mercedes SLK); loại 1 bản trùng đúp f11 `(22,50; -9,03)` và 1 khối rác `x<0` f13 `(-8,48; 23,24)` theo biên bản kiểm chéo của Lượng. Khúc `11–16` kế thừa trọn bộ `15` `gid` trong `1–17`, **không phát sinh ID mới**, đã cập nhật `frame_cuoi` vào `SO_ID.csv` để Toàn nối tiếp cấp `gid 18–20` và kiểm qua `tools/ghep.py` đạt `0` lỗi thiếu/trùng/nhiều lớp `gid`.
- Vai trò bổ sung / đóng góp khác: Thực hiện vai trò QC (ghi biên bản `KIEM_CHEO.md`, theo dõi & hậu kiểm sửa lỗi của Toàn, tổng hợp sai lệch 4 frame gối toàn nhóm, cập nhật bảng tiến độ `TEAM.md` và cập nhật `SO_ID.csv` khúc `11–16`).

## 4. Minh chứng

Điền thời điểm, commit, dòng sổ hoặc kết quả liên quan sau khi có dữ liệu.

- Bản gốc: `nop_bai/p1/goc/4.json` (`50` Shape, SHA256 `fb9bec5c26ae48d8b63bf3b7ad733243965d92b12e0d486679330f36d2684d4c`, commit `c0ef91c`); `nop_bai/p2/goc/4.json` (`11` Track + `4` Shape 1-frame f11–16, SHA256 `3cb25248f6625f3f30aa3b445002fa6db7a05f225d622207f7102631db33f056`, 12/12/2026).
- Bản sau kiểm chéo: `nop_bai/p1/4.json` (khóa sau commit `Phase 1` `00aeab5`); `nop_bai/p2/4.json` (đã được Lượng kiểm chéo đạt `0` lỗi gối `f11/f16` tại `6b76fae`, trùng `goc/4.json`).
- Mục liên quan trong `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`: `QUYET_DINH.md #1`; `KIEM_CHEO.md` các dòng QC `Thắng → Toàn` (Phase 1: `7ebfa96`, `e755a37`; Phase 2: xác nhận `p2/5.json` đạt `0` lỗi), frame gối `11`, `16` và tổng hợp chạy thử `ghep.py`; `SO_ID.csv` cập nhật `frame_cuoi` và ghi chú đối chiếu PCD cho `15` `gid` thuộc khúc `11–16`.
- Minh chứng khác: `tools/kiem_tra.py --phase 1 --so-nguoi 5` đạt **`0 lỗi, 0 cảnh báo`**; `tools/kiem_tra.py --phase 2 --so-nguoi 5` còn `3` lỗi (chỉ thiếu `nop_bai/p2/1.json`, `goc/1.json` của Khoa và `nop_bai/p2/nhom.json`); ghép thử `ghep.py --track` 4 tệp `2/3/4/5.json` đạt `20` Track, `0` lỗi gối `7/11/16`; gói `D:\Downloads\P2-Thang_backup.zip` (`testzip=None`, ngoài repo).

## 5. Tự đánh giá và bài học

- Kết quả, khó khăn, cách xử lý: Gặp lỗi upload tus qua tunnel (`HEAD` trỏ `localhost:8080`) ở Phase 1 nên chuyển sang chỉnh trực tiếp trên CVAT và xuất qua Datumaro 3D; xử lý lỗi mã hóa cp1252 trên PowerShell bằng `PYTHONIOENCODING=utf-8`; phát hiện hệ tọa độ PCD là tọa độ thế giới (`x_ego` dịch chuyển theo frame) để không bắt nhầm lỗi `>40 m` hay bỏ sót vật ngoài FOV camera khi QC. Sang Phase 2 khi CVAT devtunnel tạm đóng, đã đối chiếu trực tiếp quỹ đạo PCD liên tục 10 frame (`f7→f17`) để xác nhận chính xác `gid=6/13/15` và xuất đúng schema CVAT (`nop_bai/p2/4.json` + `goc/4.json` + gói backup ZIP ngoài repo).
- Bài học và đề xuất cải thiện: Luôn đối chiếu trực tiếp ảnh camera kèm PCD theo vị trí `x_ego` từng frame, thống nhất sớm frame gối trước khi ghép `nhom_p1.json`, và nội suy góc xoay theo đường ngắn nhất (`remainder(..., 2π)`) cho các frame `occluded=true` để tránh lỗi quay ngược `180°`.
- Tình trạng tự nộp LMS: Chưa nộp (sẽ mở kiểm tra repo public ẩn danh và tự nộp link trên LMS trước 23h59 hôm nay ngay khi nhóm ghép xong `nop_bai/p2/nhom.json` và đạt `tools/kiem_tra.py --phase 2 --so-nguoi 5`: `0 lỗi`).
