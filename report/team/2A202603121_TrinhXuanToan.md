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
  - Tiếp nhận 5 mục QC của Bùi Văn Thắng trên Job 81 (`12:03`) và đã xử lý toàn bộ trong bản `77` khối (`c632c2f`); QC hậu kiểm lúc `12:26` (`e755a37`) xác nhận `nop_bai/p1/5.json` đạt `5/5` mục (`0` lỗi ngoài ảnh/`< 10` điểm/`> 40 m`/hướng/lớp; lưu ý VW f22 `zbot = +0,41 m` khớp mặt đường thực `+0,44 m`). Ở Phase 2, QC Thắng xác nhận `nop_bai/p2/5.json` đạt **`0` lỗi** (`1dfea45`, không cần sửa).
  - Kiểm chéo độc lập Phase 2 phần Nguyễn Đăng Khoa (`nop_bai/p2/1.json`, `6bf8654`): xác nhận `goc/1.json` trùng byte-for-byte (`9f589a01...`), đủ `14` Track `f0–3` (`gid 1–14`, `0` Shape sót, `outside=true` f4, `occluded=true` f2 cho `gid=3/14`), nội bộ `f0–3` ổn định **`0,0%`** KT / `max_dyaw ≤ 10,0°`, khớp **`0` lỗi** tại frame gối `f3` với `2.json`, ghi nhận hoàn tất vào `KIEM_CHEO.md`.
- Phase 2, bàn giao `gid` và xử lý ca khó:
  - Đã hoàn tất và xuất `nop_bai/p2/5.json` cùng bản gốc bất biến `nop_bai/p2/goc/5.json` (trùng SHA256 `2e4ebc7553bd0bb4575779c177acaef9f369daa656afb725186951461d59d29c`, `128.529` byte; bản backup CVAT tương ứng `D:\P2-Toan_final.zip` lưu ngoài repo, `testzip=None`) trên cơ sở `nop_bai/p1/nhom.json` (`282` Shape), giữ nguyên `208` Shape ở `f0–15` và dựng đủ **`12` Cuboid Track + `2` Cuboid Shape 1-frame tại `f16`** cho khúc `f16–24` (`14` `gid` duy nhất).
  - Nhận đủ **`11` `gid` kế thừa** từ `SO_ID.csv` và `nop_bai/p2/4.json` (`4c285c5`): `gid=12` (xe buýt `f17–24`), `5` (VW T4 `f16–22`, `O` f23), `10` (Mercedes A-Class `f17–19`, `O` f20), `15` (Mercedes SLK `f21–24`, nối tiếp từ f4–7 và f14 sau khi bị VW T4 che ở f15–20), `3/14/9` (3 người đi bộ phải `f16–24` / `f17–24`), `16/17` (2 người đi bộ trái `f17–18`, `O` f19) và 2 Shape 1-frame tại f16: `gid=6` `(16,32; -7,83)` & `gid=11` `(23,58; -8,57)`.
  - Cấp mới **`3` `gid` (`18, 19, 20`)** vào `SO_ID.csv` và cập nhật `frame_cuoi` đến `f24`: `gid=18` (`Car`, Opel Corsa đen đỗ trái xa `f18–24`), `gid=19` (`Pedestrian`, người đi bộ xa sau trạm buýt phía bắc `f17–24`, xử lý **`Occluded=true` tại `f19`** do bị che khuất) và `gid=20` (`Pedestrian`, người đi bộ xa phía nam `f17–23`, xử lý **`Occluded=true` tại `f22`** và **`Outside=true` tại `f24`**).
  - Kiểm chứng ghép `ghep.so_sanh --track` giữa `nop_bai/p2/4.json` (Thắng) và `nop_bai/p2/5.json` (Toàn) tại frame gối `16` đạt **`0` bất đồng** (`5/5` vật khớp tuyệt đối lớp, KT, hướng, `gid`); ghép nối `f11–24` tạo đủ `18` Track (`0` lỗi). Nội bộ `f17–24` của `5.json`: `5/5` Track xe lệch KT `0%`, hướng `0°–2,6°`; `7/7` Track người đi bộ lệch hướng `0°`.
- Vai trò bổ sung / đóng góp khác:
  - Phase 1: Rà hướng và kích thước toàn bộ `51` dòng bất đồng trong `khac_biet_p1.csv` trên đủ 5 tệp đã nộp (`1.json–5.json`, ghép `282` khối, `0` lỗi khác lớp): `8` lệch hướng `> 15°` (f3: `4`, f7: `0`, f11: `2`, f16: `2`), `27` lệch kích thước `> 15%` (f3: `10`, f7: `8`, f11: `8`, f16: `1`) và `16` thiếu/thừa vật; đối chiếu số điểm PCD từng cặp và đề xuất mốc chuẩn cụ thể (chiều dài xe buýt `7,6–8,0 m`, Cyclist `~1,9–2,0 m`, Car `(24,5; 6,1)` `~3,9 m`, VW T4 `W ~2,02 m`, hướng Pedestrian `0°`/`±180°`) trong `KIEM_CHEO.md`.
  - Phase 2: Kiểm tra ổn định kích thước & hướng trên đầy đủ cả 5 tệp (`nop_bai/p2/1.json`–`5.json`), đối chiếu `nop_bai/p2/nhom.json` và `khac_biet_p2.csv`: xác nhận bản ghép nhóm có đủ **`20` Track (`gid 1–20`) trên 25 frame (`0–24`)**, **`0` dòng bất đồng** qua đủ 4 frame gối (`3, 7, 11, 16`), khớp **`20/20`** với `SO_ID.csv` và `tools/kiem_tra.py --phase 2 --so-nguoi 5` đạt **`ĐẠT Phase 2: 0 lỗi, 0 cảnh báo`** (các ghi nhận kỹ thuật về nội suy góc `gid=11` f4 và bước chuyển kế thừa `nhom_p1.json` đã lưu đầy đủ trong `KIEM_CHEO.md`).

## 4. Minh chứng

Điền thời điểm, commit, dòng sổ hoặc kết quả liên quan sau khi có dữ liệu.

- Bản gốc: `nop_bai/p1/goc/5.json` (`77` Shape, SHA256 `a3f5132f7998f92384a317367a90cfe1a39c0bdf803f6e121d7f599d087d91d7`, commit `c632c2f`, 12/12/2026); `nop_bai/p2/goc/5.json` (`12` Track + `2` Shape 1-frame f16, `14` `gid`, SHA256 `2e4ebc7553bd0bb4575779c177acaef9f369daa656afb725186951461d59d29c`, commit `e7c7547`, 12/12/2026).
- Bản sau kiểm chéo: `nop_bai/p1/5.json` (`77` Shape, commit `c632c2f`, QC Thắng xác nhận đạt `5/5` mục tại commit `e755a37`); `nop_bai/p2/5.json` (commit `e7c7547`, trùng SHA256 bản gốc `2e4ebc75...`, **QC Thắng xác nhận đạt kiểm chéo Phase 2 `0` lỗi tại commit `1dfea45`, không cần sửa**).
- Mục liên quan trong `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`: 11 dòng kiểm chéo/rà hướng-kích thước do Toàn lập (7 dòng Phase 1 theo `khac_biet_p1.csv` 5/5 tệp + 4 dòng Phase 2 rà đủ `p2/1..5.json`, `nhom.json` & 4 gối `3/7/11/16`) và 6 dòng QC của Thắng (5 dòng Phase 1 + 1 dòng Phase 2 `1dfea45`) đều đã xác nhận đạt trong `KIEM_CHEO.md`; `QUYET_DINH.md` đã áp dụng đủ 4 mục; `SO_ID.csv` đã hoàn tất đủ `20` dòng (`gid 1–20`, Toàn cấp mới `18–20` và cập nhật `frame_cuoi` đến `f24`, khớp `20/20` với `nop_bai/p2/nhom.json`).
- Minh chứng khác: Đối chiếu trực tiếp trên PCD gốc (`cvat/d26_nhom_backup.zip`), 9 ảnh camera `frame 16–24`, các bản backup lưu ngoài repo (`task62_p1_clean81.zip`, `D:\nhom_p1_toan.zip`, `D:\P2-Toan_final.zip`, `testzip=None`), kiểm ghép độc lập `ghep.ghep --track` đủ `1..5.json` khớp 100% `nop_bai/p2/nhom.json` (`20` Track, `khac_biet_p2.csv`: `0` dòng), `tools/kiem_tra.py --phase 1 --so-nguoi 5` (**`ĐẠT Phase 1: 0 lỗi, 0 cảnh báo`**) và `tools/kiem_tra.py --phase 2 --so-nguoi 5` (**`ĐẠT Phase 2: 0 lỗi, 0 cảnh báo`**).

## 5. Tự đánh giá và bài học

- Kết quả, khó khăn, cách xử lý:
  - Hoàn thành trọn vẹn 100% vai trò ở cả Phase 1 và Phase 2 cho khúc `16–24`: Phase 1 chốt Job 81 **`77` Cuboid Shape `manual`** (`c632c2f`, QC đạt `5/5` tại `e755a37`, commit `Phase 1` `00aeab5`); Phase 2 xuất `nop_bai/p2/5.json` + `goc/5.json` (`12` Track + `2` Shape 1-frame f16, cấp mới `gid 18–20` vào `SO_ID.csv`, QC Thắng duyệt `0` lỗi tại `1dfea45`); hoàn thành kiểm chéo độc lập cả 2 phase phần Khoa (`p1/1.json`, `p2/1.json`), rà đủ `51` dòng `khac_biet_p1.csv` và xác minh bản ghép `nop_bai/p2/nhom.json` đạt `20` Track, `khac_biet_p2.csv` `0` dòng, `kiem_tra.py --phase 2 --so-nguoi 5` đạt **`0 lỗi, 0 cảnh báo`**.
  - Khó khăn thực tế: dữ liệu PCD dùng **tọa độ thế giới** (xe ghi hình tiến `x_ego ≈ +9,9 → +16,9 m` và cao độ mặt đường tăng theo frame) nên nếu lọc `40 m` theo gốc `(0, 0)` hoặc cố định `z_bot` sẽ bỏ sót vật xa và đặt lệch đáy; nhóm dùng chung tài khoản/task CVAT dẫn tới nhầm frame gối `16` lúc đầu và tệp backup gộp 5 job cần tách riêng đúng Job 81; CVAT devtunnel gián đoạn ở Phase 2. Đã khắc phục bằng cách tính trực tiếp `(x_ego, y_ego)` và mặt đường từng frame từ PCD, đối chiếu ảnh camera `f16–24` cho từng vật xa/mờ, và xuất trực tiếp đúng schema CVAT (`p2/2.json`, `p2/4.json`) kèm kiểm chứng `ghep.so_sanh --track` đạt `0` lỗi.
- Bài học và đề xuất cải thiện:
  - Cần kiểm tra hệ tọa độ point cloud (tọa độ thế giới hay tọa độ gắn xe) và cao độ mặt đường theo từng frame ngay từ bước hiệu chỉnh trước khi gán hàng loạt.
  - Cần thống nhất sớm khung kích thước tham chiếu cho vật lớn (xe buýt `7,6–8,0 m`, VW T4 `W ~2,02 m`, Cyclist `~1,9–2,0 m`) và chuẩn hóa góc `yaw` về `[-180°, 180°]` (tránh góc `> 360°` gây quay ngược `180°` khi CVAT nội suy frame `Occluded` như ca `gid=11` ở f4).
  - Trong phối hợp nhóm 5 người trên cùng repo, luôn lưu bản `goc/` bất biến trước khi sửa kiểm chéo và đồng bộ `SO_ID.csv` tuần tự 1→5 để tránh lệch/trùng `gid` ở frame gối.
- Tình trạng tự nộp LMS: Chưa nộp (sẽ mở kiểm tra link repo công khai trong cửa sổ ẩn danh và tự nộp trên LMS bằng tài khoản cá nhân ngay sau khi nhóm hoàn tất Phase 2 và đạt `tools/kiem_tra.py --phase 2 --so-nguoi 5`: `0 lỗi`).
