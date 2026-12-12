# Phân công nhóm — Day 26

## CVAT local — Phase 2 đã nhập

- [P2-Khoa — Task 64 / Job 83](http://localhost:8080/tasks/64/jobs/83): 14 Track, gid1–14, phần việc frame 0–3; từ frame 4 các Track ở Outside. Task giữ 25 frame dữ liệu gốc.
- [P2-Nhom — Task 65 / Job 84](http://localhost:8080/tasks/65/jobs/84): 20 Track, gid1–20, toàn chuỗi frame 0–24.
- Cả hai job giao cho tài khoản nguyenkhoa. Đã đối chiếu lớp/gid/keyframe/tọa độ/Occluded/Outside với JSON repo; chunk LiDAR tải được, mỗi frame có một ảnh camera liên quan.
- Kiểm chéo độc lập của Toàn đã được ghi tại `KIEM_CHEO.md`, commit `1d99ec8`: phần Khoa và bản ghép nhóm đạt 0 lỗi cứng/0 lỗi ghép; giữ các ghi chú kỹ thuật trong biên bản.

## CVAT local — Phase 1

- Task: [D26-NhomTop1IT-P1 — ID 62](http://localhost:8080/tasks/62).
- Cùng tài khoản `nguyenkhoa`; thành viên làm theo Job ID dưới đây.
- Các khoảng frame gồm cả hai đầu, giữ frame gối để kiểm chéo.

| Thành viên | Job ID | Frame | Mở job |
|---|---|---|---|
| Nguyễn Đăng Khoa | 77 | 0–3 | [Job 77](http://localhost:8080/tasks/62/jobs/77) |
| Phạm Văn Hùng | 78 | 3–7 | [Job 78](http://localhost:8080/tasks/62/jobs/78) |
| Lê Đức Lượng | 79 | 7–11 | [Job 79](http://localhost:8080/tasks/62/jobs/79) |
| Bùi Văn Thắng | 80 | 11–16 | [Job 80](http://localhost:8080/tasks/62/jobs/80) |
| Trịnh Xuân Toàn | 81 | 16–24 | [Job 81](http://localhost:8080/tasks/62/jobs/81) |

Tại lần kiểm tra API khi khởi tạo: task có 25 frame 3D, 5 lớp; cả 5 job còn trống, dữ liệu chunk tải được. Đây là thông tin lúc khởi tạo; tiến độ hiện vật mới nhất nằm ở bảng bên dưới. Task này dùng cho Phase 1; Phase 2 được tạo từ kết quả Phase 1 theo hướng dẫn đề.

`localhost` trỏ đến máy đang chạy CVAT. Muốn thành viên truy cập từ máy khác cần cấu hình địa chỉ mạng của máy chủ.

- Tên nhóm: NhomTop1IT
- Lớp / Level: K5-L23
- Repo công khai: https://github.com/NguyenKhoa1290/K5-L23-Day26-NhomTop1IT-Sequence-Tracking-ID
- Phân công dự kiến theo nhóm 5 người trong [PHOI_HOP.md](PHOI_HOP.md). STT tương ứng tên tệp JSON.

| STT | Thành viên | MSSV | Frame | Vai trò | Kiểm chéo phần của |
|---|---|---|---|---|---|
| 1 | [Nguyễn Đăng Khoa](report/team/2A202603168_NguyenDangKhoa.md) | 2A202603168 | 0–3 | Trưởng nhóm; quản lý repo, ghép bài và tổng hợp báo cáo | Phạm Văn Hùng |
| 2 | [Phạm Văn Hùng](report/team/2A202603161_PhamVanHung.md) | 2A202603161 | 3–7 | Giữ guideline và sổ quyết định | Lê Đức Lượng |
| 3 | [Lê Đức Lượng](report/team/2A202603137_LeDucLuong.md) | 2A202603137 | 7–11 | Quản lý sổ ID và theo dõi bàn giao gid | Bùi Văn Thắng |
| 4 | [Bùi Văn Thắng](report/team/2A202603150_BuiVanThang.md) | 2A202603150 | 11–16 | QC, ghi biên bản kiểm chéo và theo dõi sửa lỗi | Trịnh Xuân Toàn |
| 5 | [Trịnh Xuân Toàn](report/team/2A202603121_TrinhXuanToan.md) | 2A202603121 | 16–24 | Kiểm tra hướng và kích thước, đặc biệt tại frame gối | Nguyễn Đăng Khoa |

Các khúc tính cả hai đầu, gối nhau tại frame 3, 7, 11 và 16. Hai người liền kề đối chiếu và bàn giao ID ở frame gối. Mỗi người tự sửa phần của mình sau kiểm chéo.

## Tiến độ theo hiện vật trong repo — 2026-12-12 19:33 (GMT+7)

Phase 1 đã chốt tại commit `00aeab5` (`tools/kiem_tra.py --phase 1 --so-nguoi 5` báo **ĐẠT: 0 lỗi, 0 cảnh báo**; không chỉnh sửa `nop_bai/p1/` nữa). Nhóm đang hoàn thiện Phase 2 (Tracking).

| Thành viên | Phase 1 đã xuất | Bản gốc Phase 1 | Phase 2 đã xuất |
|---|---|---|---|
| Nguyễn Đăng Khoa | [1.json](nop_bai/p1/1.json): 56 Shape (commit 0e90ee8), frame 0–3 | [goc/1.json](nop_bai/p1/goc/1.json): 56 Shape (commit 15cd7f0) | [1.json](nop_bai/p2/1.json) + [goc/1.json](nop_bai/p2/goc/1.json): 14 Track f0–3, gid1–14; AI hỗ trợ theo yêu cầu, Toàn đã kiểm chéo tại 1d99ec8 |
| Phạm Văn Hùng | [2.json](nop_bai/p1/2.json): 84 Shape (commit 87cea60), frame 3–7 | [goc/2.json](nop_bai/p1/goc/2.json): 63 Shape (commit 3778a4e) | [2.json](nop_bai/p2/2.json) & [goc/2.json](nop_bai/p2/goc/2.json): 17 Track f3–7 (`gid 1–17`, commit `f2afee1`) |
| Lê Đức Lượng | [3.json](nop_bai/p1/3.json): 63 Shape (commit 0de2dd5), frame 7–11 | [goc/3.json](nop_bai/p1/goc/3.json), trùng SHA256 (`5eaccd3d...`) | [3.json](nop_bai/p2/3.json) & [goc/3.json](nop_bai/p2/goc/3.json): 14 Track + 3 Shape 1-frame f7–11 (`17` `gid` kế thừa `1–17`, trùng SHA256 `46875e3e...`, `0` lỗi gối f7/f11) |
| Bùi Văn Thắng | [4.json](nop_bai/p1/4.json): 50 Shape (commit c0ef91c), frame 11–16 | [goc/4.json](nop_bai/p1/goc/4.json), trùng SHA256 (`fb9bec5c...`) | [4.json](nop_bai/p2/4.json) & [goc/4.json](nop_bai/p2/goc/4.json): 11 Track + 4 Shape 1-frame f11–16 (`15` `gid` từ `1–17`, không cấp ID mới, trùng SHA256 `3cb25248...`) |
| Trịnh Xuân Toàn | [5.json](nop_bai/p1/5.json): 77 Shape (commit c632c2f), frame 16–24 | [goc/5.json](nop_bai/p1/goc/5.json), trùng SHA256 (`a3f5132f...`) | [5.json](nop_bai/p2/5.json) & [goc/5.json](nop_bai/p2/goc/5.json): 12 Track + 2 Shape 1-frame f16–24 (`14` `gid`: 11 kế thừa + cấp mới `18–20`, trùng SHA256 `2e4ebc75...`, `0` lỗi gối f16 với `4.json`) |

- Minh chứng phần Hùng: commit 3778a4e; số Shape theo frame 3/4/5/6/7 lần lượt là 13/12/13/13/12; không có Track trong tệp này.
- Đã có [nop_bai/p1/nhom.json](nop_bai/p1/nhom.json) (`282` Shape, commit `00aeab5`), [khac_biet_p1.csv](khac_biet_p1.csv) (`51` dòng bất đồng frame gối, commit `74d2288`), `QUYET_DINH.md` (`4/4` đã chốt), `KIEM_CHEO.md` (`37` dòng, gồm kiểm chéo Phase 2 đạt `0` lỗi cho `4.json` và `5.json`), và `SO_ID.csv` (`20` dòng `gid 1–20`: Khoa `1–14`, Hùng `15–17`, Toàn `18–20`, đã đối soát khớp 100% với `2/3/4/5.json`).
- Hiện vật Phase 2 đã có [nop_bai/p2/2.json](nop_bai/p2/2.json) + `goc/2.json` (Hùng), [nop_bai/p2/3.json](nop_bai/p2/3.json) + `goc/3.json` (Lượng), [nop_bai/p2/4.json](nop_bai/p2/4.json) + `goc/4.json` (Thắng) và [nop_bai/p2/5.json](nop_bai/p2/5.json) + `goc/5.json` (Toàn); đã bổ sung [1.json](nop_bai/p2/1.json) + [goc/1.json](nop_bai/p2/goc/1.json) của Khoa và [nhom.json](nop_bai/p2/nhom.json) (20 Track/25 frame, 0 bất đồng, kiểm tra Phase 2 đạt 0 lỗi/0 cảnh báo). Toàn đã kiểm chéo độc lập phần Khoa và bản ghép tại commit 1d99ec8.
- Bùi Văn Thắng tự báo đã gán nhầm frame 16 trong Job 81 của Toàn. Frame 16 là frame gối; phần được giao của Thắng nằm trong Job 80 (11–16).
- Kiểm tra trực tiếp giao diện CVAT lúc 2026-12-12 10:51 (GMT+7) qua địa chỉ người dùng cung cấp: Job 80 có 6 frame (11–16), Overview thống kê tổng 0 cuboid; frame 16 của Job 81 hiển thị 53 Cuboid Shape. Chưa xác nhận chất lượng nhãn hoặc tác giả từng khối vì dùng chung tài khoản.
- Cập nhật 2026-12-12 11:25 (GMT+7), AI hỗ trợ theo yêu cầu người dùng sau khi RULES.md bỏ mục giới hạn AI: đã thêm 119 cuboid mô hình vào Job 80, frame 11–16; đây là bản dự thảo.
- Sau đối chiếu camera/PCD, đã chuẩn bị bản chỉnh 68 Shape (13/13/12/10/10/10 theo frame 11–16), mỗi khối có ít nhất 28 điểm theo phép đếm hình học. Chưa xác minh đầy đủ ba hình chiếu trong CVAT; các kích thước/khối ước lượng được đánh dấu uncertain.
- Người dùng xác nhận nhóm xếp xe buýt lớn vào Van. Bản chỉnh đã áp dụng quy ước này; bỏ khối phía sau/ngoài ảnh và xe đạp không người, sửa lớp/hướng và bổ sung vật thiếu theo quan sát.
- Bản chỉnh chưa import được do công cụ Chrome thiếu quyền đọc tệp cục bộ; chưa có nop_bai/p1/4.json hoặc goc/4.json. Hiện vật chờ nhập: job80_reviewed.zip và job80_reviewed_annotations.json trong thư mục Downloads của người dùng, không commit ZIP vào repo.
- Việc tiếp theo: nhập bản chỉnh vào Job 80, xác minh kết quả và ba hình chiếu, rồi xuất/lưu bản gốc trước kiểm chéo. Giữ nguyên Job 81 và phối hợp Toàn ở frame gối 16; chưa đánh dấu Phase 1 hoàn tất.
- Cập nhật 2026-12-12 11:32 (GMT+7), Trịnh Xuân Toàn đã rà tệp backup Task 62 lúc `11:08` (lưu ngoài repo): Job 81 hiện có `236` Shape (`54/33/34/21/19/21/17/18/19` theo frame `16–24`; `152 manual`, `74 auto`, `10 semi-auto`) nhưng còn chồng lặp nặng ở frame `16–18`, `53` khối `x < 0`, `15` khối `> 40 m`, `4` khối `< 10` điểm và lỗi hướng Cyclist/Car nên chưa xuất `nop_bai/p1/5.json` và `goc/5.json`.
- Đã hoàn thành vòng 1 kiểm chéo phần Nguyễn Đăng Khoa (Job 77, frame `0–3`) và rà hướng/kích thước 4 frame gối (`3, 7, 11, 16`) dựa trên backup `11:08` và `nop_bai/p1/2.json`, ghi đầy đủ vào `KIEM_CHEO.md`.

Cập nhật trực tiếp trên CVAT lúc 2026-12-12 11:46 (GMT+7):

- Job 80 đã lưu 47 Shape sau khi bỏ 72 khối không phù hợp từ bản dự đoán 119. Số khối theo frame 11/12/13/14/15/16: 9/10/9/8/7/4.
- Đã sửa 11 nhãn xe sang Van và 2 nhãn Cyclist sai sang Car. Tổng theo lớp sau sửa: 25 Pedestrian, 11 Van, 8 Car, 3 Cyclist.
- Chưa hoàn tất: bản đã rà 68 khối có thêm 21 khối nhưng chưa nhập được; công cụ upload Chrome vẫn thiếu quyền đọc tệp. Chưa xác minh đầy đủ ba hình chiếu hoặc tạo bản gốc cá nhân; giữ nguyên Job 81.
- Cập nhật 2026-12-12 12:20 (GMT+7): Job 81 của Trịnh Xuân Toàn đã được chỉnh trực tiếp trên CVAT (`12:14`) thành `77` Shape (`8/10/11/8/8/9/8/8/7`, `77/77 manual`, `0` Track, `gid` trống), xử lý đủ 5 mục QC trong `KIEM_CHEO.md`; đã xuất `nop_bai/p1/5.json` và `nop_bai/p1/goc/5.json` trùng SHA256 (`a3f5132f...`). `tools/kiem_tra.py --phase 1 --so-nguoi 5` còn `3 lỗi` (chỉ thiếu `3.json`, `goc/3.json` của Lượng và bản ghép `nhom.json`), `0 cảnh báo`.
## Việc chung

1. Cả nhóm gán độc lập frame 0 và 12, so sánh và ghi quyết định vào `QUYET_DINH.md`.
2. Phase 1: mỗi người gán cuboid cho khúc của mình, xuất `nop_bai/p1/<STT>.json` và lưu bản gốc trước kiểm chéo vào `nop_bai/p1/goc/<STT>.json`.
3. Kiểm chéo theo bảng, ghi lỗi vào `KIEM_CHEO.md`; trưởng nhóm ghép, xử lý bất đồng và push commit `Phase 1` trước phút 130. Không sửa `nop_bai/p1/` sau mốc này.
4. Phase 2: nối Track và gán `gid`; người 1 cấp ID trước, người sau nhận ID tại frame gối rồi cấp ID mới, ghi vào `SO_ID.csv`. Mỗi người lưu bản làm việc và bản gốc tương ứng trong `nop_bai/p2/` và `nop_bai/p2/goc/`.
5. Mỗi người tự ghi đóng góp thực tế vào báo cáo cá nhân; trưởng nhóm tổng hợp báo cáo chung. Mỗi người tự nộp link repo công khai trên LMS.

## Mốc thực hiện

| Phút | Công việc |
|---|---|
| 0–20 | Chuẩn bị CVAT, repo, phân công và bộ sổ |
| 20–40 | Hiệu chỉnh frame 0 và 12 |
| 40–110 | Gán cuboid và lưu bản gốc |
| 110–130 | Kiểm chéo, ghép, kiểm tra và push Phase 1 |
| 130–140 | Nghỉ |
| 140–200 | Tracking, bàn giao ID, lưu bản gốc |
| 200–225 | Ghép, kiểm tra và sửa lỗi Phase 2 |
| 225–240 | Hoàn thiện báo cáo, push và nộp LMS |

Lệnh tự kiểm tra cho nhóm 5 người:

```powershell
python tools/kiem_tra.py --phase 1 --so-nguoi 5
python tools/kiem_tra.py --phase 2 --so-nguoi 5
```

Chi tiết tại [CHECKPOINTS.md](CHECKPOINTS.md), [SUBMISSION.md](SUBMISSION.md), [RULES.md](RULES.md).

Cập nhật 2026-12-12 11:55 (GMT+7): Thắng báo hoàn tất Shape; đã xuất bản hiện tại của Job 80 và lưu 4.json/goc/4.json (50 cuboid, 0 Track, gid trống). Đây là bản trước kiểm chéo; chưa xác nhận chất lượng, chưa ghép hoặc chốt mốc Phase 1 toàn nhóm.
