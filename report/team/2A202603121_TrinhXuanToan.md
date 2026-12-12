# Báo cáo cá nhân — Trịnh Xuân Toàn — 2A202603121

> Khuôn báo cáo; thành viên tự điền kết quả thực tế, không xem phần phân công là việc đã hoàn thành.

## 1. Thông tin

- CVAT Phase 1: [Task 62 / Job 81](http://localhost:8080/tasks/62/jobs/81); tài khoản dùng chung theo phân công.
- Họ tên: Trịnh Xuân Toàn
- MSSV: 2A202603121
- Email: [không công khai]
- STT / tệp JSON: 5 / `5.json`
- Frame phụ trách: 16–24 (tính cả frame gối)
- Vai trò: Kiểm tra hướng và kích thước, đặc biệt tại frame gối
- Kiểm chéo phần của: Nguyễn Đăng Khoa

## 2. Công việc được giao

- Gán độc lập frame 0 và 12 cùng nhóm để hiệu chỉnh.
- Phase 1: gán cuboid trên khúc phụ trách; lưu bản gốc trước kiểm chéo.
- Kiểm chéo theo phân công, tự sửa phần của mình; đối chiếu với người liền kề tại frame gối.
- Phase 2: nối Track, nhận / bàn giao `gid`, lưu bản gốc trước kiểm chéo.
- Thực hiện vai trò bổ sung nêu trên và tự nộp link repo trên LMS.

## 3. Công việc thực tế

- Hiệu chỉnh frame 0 và 12, đóng góp vào quyết định chung: Không gán độc lập frame 0 và 12 vì nhóm tạo chung Task 62 và chia 5 job theo khúc ngay từ đầu (Job 81 chỉ gồm frame `16–24`). Đã tham gia thống nhất và áp dụng đủ `4/4` quyết định trong `QUYET_DINH.md`, đồng thời đối chiếu ảnh camera `frame 16–22` xác nhận xe ngược chiều là Volkswagen Transporter T4 (`Van`, khớp `#3`) và kiểm chứng khung kích thước/hướng trên cả 4 frame gối `3, 7, 11, 16`.
- Phase 1:
  - Gán cuboid trên Job 81 (Task 62, frame `16–24`), qua các vòng rà soát đối chiếu trực tiếp với PCD gốc (`cvat/d26_nhom_backup.zip`, quỹ đạo `x_ego ≈ +9,9 → +16,9 m`) và toàn bộ 9 ảnh camera `frame 16–24`: từ `236` khối (`11:08`) → `89` khối (`11:47`) → `80` khối (`12:03`) → bản chốt **`77` Cuboid Shape** (`8/10/11/8/8/9/8/8/7`; `16 Van`, `15 Car`, `46 Pedestrian`; `77/77 manual`; `0` Track; `gid` trống).
  - Đã xuất đúng riêng phần Job 81 từ bản Backup Task `task62_p1_clean81.zip` (`12:18`, ngoài repo) vào `nop_bai/p1/5.json` và bản gốc y hệt `nop_bai/p1/goc/5.json` (trùng SHA256 `a3f5132f7998f92384a317367a90cfe1a39c0bdf803f6e121d7f599d087d91d7`), đạt `0` khối `< 10` điểm LiDAR (tối thiểu 16 điểm), `0` khối `> 40 m` thực, đáy chạm mặt đường, đúng đủ 4 quy ước trong `QUYET_DINH.md` và xử lý xong toàn bộ 5 nhóm lỗi QC của Bùi Văn Thắng.
- Kiểm chéo, lỗi phát hiện và sửa:
  - Kiểm chéo phần Nguyễn Đăng Khoa qua 3 mốc (`Job 77 11:08` 85 khối → `15cd7f0` 56 khối → `0e90ee8` cập nhật `Van`): xác nhận Khoa đã xóa hết `43` khối `x < 0`, bổ sung xe buýt `Van` (`0–3`), đổi VW T4 sang `Van` (`0` lỗi lớp ở frame gối 3); còn tồn xe VW vượt `40 m` thực ở f0–2, 2 Pedestrian `< 10` điểm ở f2, thiếu 3 vật ở f3 (`32–35` điểm), `4` lệch hướng và `10` lệch kích thước `> 15%` tại frame gối 3. Đã cập nhật đầy đủ vào `KIEM_CHEO.md`.
  - Tiếp nhận 5 mục QC của Bùi Văn Thắng trên Job 81 (`12:03`) và đã xử lý toàn bộ trong bản `77` khối (`c632c2f`); QC hậu kiểm lúc `12:26` (`e755a37`) xác nhận `nop_bai/p1/5.json` đạt `5/5` mục (`0` lỗi ngoài ảnh/`< 10` điểm/`> 40 m`/hướng/lớp; lưu ý VW f22 `zbot = +0,41 m` khớp mặt đường thực `+0,44 m`).
- Phase 2, bàn giao `gid` và xử lý ca khó: Đang thực hiện (chưa xuất `nop_bai/p2/5.json` và `goc/5.json`). Đã tạo lại `D:\nhom_p1_toan.zip` (khớp tuyệt đối `nop_bai/p1/nhom.json`, `282` Shape) và chuẩn bị gói gộp `D:\P2-Toan_tracks_cho_gid.zip` (ngoài repo, schema khớp tuyệt đối `nop_bai/p2/2.json`) gồm `12` Cuboid Track (`T01–T12`, xử lý `occluded=true` cho 2 người đi bộ xa bị khuất ở f19/f22 và `outside=true` cho 5 vật rời cảnh ở f19/20/23/24) + `2` Cuboid Shape 1-frame tại f16 (`(16,32;-7,83)` và `(23,58;-8,57)`). Đã điền sẵn **`10/14` `gid` đã chốt** trong `SO_ID.csv`: `7` ID từ Khoa (`2cb431e`: `gid=12` xe buýt, `5` VW T4, `10` Mercedes A-Class, `3/14/9` 3 người đi bộ phải, `11` Ped f16 `(23,58;-8,57)`) và `3` ID từ Hùng (`f2afee1`: `gid=15` Mercedes SLK, `16` Ped trái ngoài, `17` Ped trái trong). Còn chờ Lượng/Thắng chốt `SO_ID.csv` cho `1` vật f16 `(16,32;-7,83)` (có thể là `gid=8` hoặc ID mới) và xác nhận số ID tiếp theo để Toàn cấp `3` `gid` mới (Opel Corsa f18–24 và 2 Ped xa f17–24/f17–23), kiểm tra trên CVAT và xuất `nop_bai/p2/5.json` + `goc/5.json`.
- Vai trò bổ sung / đóng góp khác:
  - Phase 1: Rà hướng và kích thước toàn bộ `51` dòng bất đồng trong `khac_biet_p1.csv` trên đủ 5 tệp đã nộp (`1.json–5.json`, ghép `282` khối, `0` lỗi khác lớp): `8` lệch hướng `> 15°` (f3: `4`, f7: `0`, f11: `2`, f16: `2`), `27` lệch kích thước `> 15%` (f3: `10`, f7: `8`, f11: `8`, f16: `1`) và `16` thiếu/thừa vật; đối chiếu số điểm PCD từng cặp và đề xuất mốc chuẩn cụ thể (chiều dài xe buýt `7,6–8,0 m`, Cyclist `~1,9–2,0 m`, Car `(24,5; 6,1)` `~3,9 m`, VW T4 `W ~2,02 m`, hướng Pedestrian `0°`/`±180°`) trong `KIEM_CHEO.md`.
  - Phase 2 (đợt đầu): Kiểm tra ổn định kích thước & hướng trên `nop_bai/p2/2.json` của Hùng (`17` Track `gid 1–17`, commit `f2afee1`), ghi nhận nội bộ `f4–7` của Car/Van/Cyclist ổn định nhưng phát hiện lỗi nội suy góc `2π` khiến `gid=11` quay ngược `185°` tại `f4` (`occluded=true`) cùng các bước nhảy gối `f3→f4` (`gid=3/9/14` lệch `161°–168°`, xe buýt `gid=12` nhảy chiều dài `+27%`, Cyclist `gid=7` nhảy rộng `+30%`), đã ghi rõ vào `KIEM_CHEO.md` để xử lý khi ghép Phase 2.

## 4. Minh chứng

Điền thời điểm, commit, dòng sổ hoặc kết quả liên quan sau khi có dữ liệu.

- Bản gốc: `nop_bai/p1/goc/5.json` (`77` Shape, SHA256 `a3f5132f7998f92384a317367a90cfe1a39c0bdf803f6e121d7f599d087d91d7`, commit `c632c2f`, 12/12/2026), `nop_bai/p2/goc/5.json` [Chưa có].
- Bản sau kiểm chéo: `nop_bai/p1/5.json` (`77` Shape, commit `c632c2f`, QC xác nhận đạt 5/5 mục tại commit `e755a37`), `nop_bai/p2/5.json` [Chưa có].
- Mục liên quan trong `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`: 8 dòng kiểm chéo/rà hướng-kích thước do Toàn lập (7 dòng Phase 1 theo `khac_biet_p1.csv` 5/5 tệp + 1 dòng Phase 2 rà ổn định `nop_bai/p2/2.json`) và 5 dòng QC của Thắng đã xác nhận đạt trong `KIEM_CHEO.md`; `QUYET_DINH.md` đã áp dụng đủ 4 mục; `SO_ID.csv` đã đối chiếu `gid 1–17` của Khoa (`2cb431e`) & Hùng (`f2afee1`, khớp `10/14` vật khúc f16–24), chờ Lượng/Thắng chốt tiếp để Toàn bổ sung 3 vật mới.
- Minh chứng khác: Đối chiếu trực tiếp trên PCD gốc (`cvat/d26_nhom_backup.zip`), 9 ảnh camera `frame 16–24`, bản backup `task62_p1_clean81.zip` (ngoài repo), `D:\nhom_p1_toan.zip` & `D:\P2-Toan_tracks_cho_gid.zip` (ngoài repo, `testzip=None`), kết quả ghép `nop_bai/p1/nhom.json` (`282` khối, `0` lỗi khác lớp, `51` dòng bất đồng trong `khac_biet_p1.csv`) và `tools/kiem_tra.py --phase 1 --so-nguoi 5` đạt **`ĐẠT Phase 1: 0 lỗi, 0 cảnh báo`** (sau commit `00aeab5`).

## 5. Tự đánh giá và bài học

- Kết quả, khó khăn, cách xử lý:
  - Hoàn thành trọn vẹn Phase 1 khúc `16–24`: tinh gọn Job 81 từ bản nháp chồng lặp (`236` khối) về bản chuẩn **`77` Cuboid Shape `manual`** (`c632c2f`), xử lý đủ `5/5` nhóm lỗi QC của Bùi Văn Thắng (`e755a37`) và góp phần chốt commit `Phase 1` (`00aeab5`, `0 lỗi, 0 cảnh báo`); hoàn thành kiểm chéo Phase 1 phần Khoa, rà đủ `51` dòng `khac_biet_p1.csv` và kiểm ổn định Track Phase 2 trên `nop_bai/p2/2.json`.
  - Khó khăn thực tế: dữ liệu PCD dùng **tọa độ thế giới** (xe ghi hình tiến `x_ego ≈ +9,9 → +16,9 m` và cao độ mặt đường tăng theo frame) nên nếu lọc `40 m` theo gốc `(0, 0)` hoặc cố định `z_bot` sẽ bỏ sót vật xa và đặt lệch đáy; nhóm dùng chung tài khoản/task CVAT dẫn tới nhầm frame gối `16` lúc đầu và tệp backup gộp 5 job cần tách riêng đúng Job 81; CVAT devtunnel đôi lúc gián đoạn. Đã khắc phục bằng cách tính trực tiếp `(x_ego, y_ego)` và mặt đường từng frame từ PCD, đối chiếu ảnh camera `f16–24` cho từng vật xa/mờ, và chuẩn bị sẵn gói gộp `12` Track + `2` Shape 1-frame f16 (`10/14` `gid` đã khớp `SO_ID.csv`) để sẵn sàng chốt ngay khi nhóm bàn giao đủ ID.
- Bài học và đề xuất cải thiện:
  - Cần kiểm tra hệ tọa độ point cloud (tọa độ thế giới hay tọa độ gắn xe) và cao độ mặt đường theo từng frame ngay từ bước hiệu chỉnh trước khi gán hàng loạt.
  - Cần thống nhất sớm khung kích thước tham chiếu cho vật lớn (xe buýt `7,6–8,0 m`, VW T4 `W ~2,02 m`, Cyclist `~1,9–2,0 m`) và chuẩn hóa góc `yaw` về `[-180°, 180°]` (tránh góc `> 360°` gây quay ngược `180°` khi CVAT nội suy frame `Occluded` như ca `gid=11` ở f4).
  - Trong phối hợp nhóm 5 người trên cùng repo, luôn lưu bản `goc/` bất biến trước khi sửa kiểm chéo và đồng bộ `SO_ID.csv` tuần tự 1→5 để tránh lệch/trùng `gid` ở frame gối.
- Tình trạng tự nộp LMS: Chưa nộp (sẽ mở kiểm tra link repo công khai trong cửa sổ ẩn danh và tự nộp trên LMS bằng tài khoản cá nhân ngay sau khi nhóm hoàn tất Phase 2 và đạt `tools/kiem_tra.py --phase 2 --so-nguoi 5`: `0 lỗi`).
