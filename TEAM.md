# Phân công nhóm — Day 26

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

- Tên nhóm: [Nhóm tự điền]
- Lớp / Level: [Nhóm tự điền]
- Repo công khai: [Nhóm tự điền URL]
- Phân công dự kiến theo nhóm 5 người trong [PHOI_HOP.md](PHOI_HOP.md). STT tương ứng tên tệp JSON.

| STT | Thành viên | MSSV | Frame | Vai trò | Kiểm chéo phần của |
|---|---|---|---|---|---|
| 1 | [Nguyễn Đăng Khoa](report/team/2A202603168_NguyenDangKhoa.md) | 2A202603168 | 0–3 | Trưởng nhóm; quản lý repo, ghép bài và tổng hợp báo cáo | Phạm Văn Hùng |
| 2 | [Phạm Văn Hùng](report/team/2A202603161_PhamVanHung.md) | 2A202603161 | 3–7 | Giữ guideline và sổ quyết định | Lê Đức Lượng |
| 3 | [Lê Đức Lượng](report/team/2A202603137_LeDucLuong.md) | 2A202603137 | 7–11 | Quản lý sổ ID và theo dõi bàn giao gid | Bùi Văn Thắng |
| 4 | [Bùi Văn Thắng](report/team/2A202603150_BuiVanThang.md) | 2A202603150 | 11–16 | QC, ghi biên bản kiểm chéo và theo dõi sửa lỗi | Trịnh Xuân Toàn |
| 5 | [Trịnh Xuân Toàn](report/team/2A202603121_TrinhXuanToan.md) | 2A202603121 | 16–24 | Kiểm tra hướng và kích thước, đặc biệt tại frame gối | Nguyễn Đăng Khoa |

Các khúc tính cả hai đầu, gối nhau tại frame 3, 7, 11 và 16. Hai người liền kề đối chiếu và bàn giao ID ở frame gối. Mỗi người tự sửa phần của mình sau kiểm chéo.

## Tiến độ theo hiện vật trong repo — 2026-12-12 10:51 (GMT+7)

Bảng này phản ánh tệp đã có trong repo, chưa xác nhận chất lượng nhãn hoặc phần đang làm nhưng chưa xuất từ CVAT.

| Thành viên | Phase 1 đã xuất | Bản gốc Phase 1 | Phase 2 đã xuất |
|---|---|---|---|
| Nguyễn Đăng Khoa | Chưa có 1.json | Chưa có | Chưa có |
| Phạm Văn Hùng | [2.json](nop_bai/p1/2.json): 63 Shape, frame 3–7 | [goc/2.json](nop_bai/p1/goc/2.json), trùng SHA256 với bản làm việc | Chưa có |
| Lê Đức Lượng | Chưa có 3.json | Chưa có | Chưa có |
| Bùi Văn Thắng | Chưa có 4.json | Chưa có | Chưa có |
| Trịnh Xuân Toàn | Chưa có 5.json | Chưa có | Chưa có |

- Minh chứng phần Hùng: commit 3778a4e; số Shape theo frame 3/4/5/6/7 lần lượt là 13/12/13/13/12; không có Track trong tệp này.
- Đã có QUYET_DINH.md, SO_ID.csv, KIEM_CHEO.md ở gốc; hiện chỉ có tiêu đề, chưa có dòng ghi nhận.
- Chưa có bản ghép nop_bai/p1/nhom.json hoặc nop_bai/p2/nhom.json; chưa có minh chứng kiểm chéo trong KIEM_CHEO.md.
- Bùi Văn Thắng tự báo đã gán nhầm frame 16 trong Job 81 của Toàn. Frame 16 là frame gối; phần được giao của Thắng nằm trong Job 80 (11–16).
- Kiểm tra trực tiếp giao diện CVAT lúc 2026-12-12 10:51 (GMT+7) qua địa chỉ người dùng cung cấp: Job 80 có 6 frame (11–16), Overview thống kê tổng 0 cuboid; frame 16 của Job 81 hiển thị 53 Cuboid Shape. Chưa xác nhận chất lượng nhãn hoặc tác giả từng khối vì dùng chung tài khoản.
- Việc tiếp theo của Thắng: tiếp tục đúng Job 80; phối hợp Toàn về nhãn tại frame 16 trong Job 81, giữ nguyên dữ liệu hiện có. Chưa chuyển nhãn giữa hai job hoặc xuất 4.json.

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
