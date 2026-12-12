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

- Đã có đủ hiện vật P1/P2 và các bản gốc; P1 chốt 00aeab5 (282 Shape), P2 chốt 6bf8654 (20 Track). Kiểm chéo độc lập phần Khoa/bản nhóm: 1d99ec8, KIEM_CHEO.md.
- Kiểm định cấu trúc hai phase đạt 0 lỗi/0 cảnh báo; P2 ghép 0 bất đồng. P1 còn 51 dòng bất đồng tại mốc chốt; các hạn chế nội bộ ghi trong KIEM_CHEO.md, không chỉnh sửa P1 sau chốt.
- Repo đã xác minh public/fork qua GitHub API không đăng nhập. Mốc commit không tự xác nhận mốc phút 130 hoặc deadline LMS.
- LMS theo báo cáo cá nhân: Hùng ghi đã nộp; Khoa chưa xác nhận; Lượng/Thắng/Toàn ghi chưa nộp. Cần từng người xác nhận sau khi tự nộp.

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
