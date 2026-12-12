# Báo cáo cá nhân — Phạm Văn Hùng — 2A202603161

> Khuôn báo cáo; thành viên tự điền kết quả thực tế, không xem phần phân công là việc đã hoàn thành.

## 1. Thông tin

- CVAT Phase 1: [Task 62 / Job 78](http://localhost:8080/tasks/62/jobs/78); tài khoản dùng chung theo phân công.
- Họ tên: Phạm Văn Hùng
- MSSV: 2A202603161
- Email: hungpham10122004@gmail.com
- STT / tệp JSON: 2 / `2.json`
- Frame phụ trách: 3–7 (tính cả frame gối)
- Vai trò: Giữ guideline và sổ quyết định
- Kiểm chéo phần của: Lê Đức Lượng

## 2. Công việc được giao

- Gán độc lập frame 0 và 12 cùng nhóm để hiệu chỉnh.
- Phase 1: gán cuboid trên khúc phụ trách; lưu bản gốc trước kiểm chéo.
- Kiểm chéo theo phân công, tự sửa phần của mình; đối chiếu với người liền kề tại frame gối.
- Phase 2: nối Track, nhận / bàn giao `gid`, lưu bản gốc trước kiểm chéo.
- Thực hiện vai trò bổ sung nêu trên và tự nộp link repo trên LMS.

## 3. Công việc thực tế

- Hiệu chỉnh frame 0 và 12, đóng góp vào quyết định chung: [Chưa điền]
- Phase 1:
  - Gán cuboid chế độ Shape cho frame 3–7 trên job 78 (task 62); bản gốc có 63 khối (3 Car, 1 Van, 7–8 Pedestrian, 1 Cyclist mỗi frame), đủ thuộc tính `occlusion`, `truncated`, `uncertain`, để trống `gid`.
  - Tự rà lại sau khi nộp bản gốc: chỉnh kích thước khối ôm sát đám điểm (trước đó Car/Van/Cyclist còn dùng đúng kích thước tham khảo) và bổ sung người đi bộ; bản sau rà có 69 khối (13–14 khối mỗi frame).
  - Phát hiện tệp backup task chung chứa 5 job, trong khi `tools/ghep.py` chỉ đọc phần tử đầu; tách đúng phần job 78 và báo nhóm để mỗi người tách đúng job của mình.
- Kiểm chéo, lỗi phát hiện và sửa:
  - Frame gối 3 (với Nguyễn Đăng Khoa), theo backup 10:55: 21 chỗ lệch. Phía khúc 1 chưa có người đi bộ ở nhóm x ≈ 13, y từ −5 đến −8; có Car/Cyclist xa hơn 40 m; vật tại (38,3; 3,4) khác lớp Car / Van. Đã báo Khoa.
  - Frame gối 7 (với Lê Đức Lượng): 21 chỗ lệch, gồm 6 người đi bộ có x âm (nghi nằm sau xe, không thấy trong ảnh camera), vật chỉ một bên gán và 9 khối lệch kích thước quá 15%. Đã báo Lượng.
  - Kiểm chéo toàn bộ job 79: [Chưa điền — chờ Lượng gán xong frame 8–11].
- Phase 2, bàn giao `gid` và xử lý ca khó: [Chưa điền]
- Vai trò bổ sung / đóng góp khác:
  - Đưa 3 sổ `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` từ `mau/` ra thư mục gốc.
  - Nêu hai ca cần nhóm chốt trong `QUYET_DINH.md`: lớp của vật tại (38,3; 3,4) và việc gán vật nằm sau xe. [Điền kết quả chốt]

## 4. Minh chứng

- Bản gốc: `nop_bai/p1/goc/2.json` (commit `3778a4e`, 10:32 ngày 12/12/2026), `nop_bai/p2/goc/2.json` [Chưa có].
- Bản sau rà soát: `nop_bai/p1/2.json` (commit `bb1b32d`, 11:02), `nop_bai/p2/2.json` [Chưa có].
- Bộ sổ: commit `4427eba`. Mục liên quan trong `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`: [Chưa điền].
- Minh chứng khác: [Chưa điền].

## 5. Tự đánh giá và bài học

- Kết quả, khó khăn, cách xử lý: [Chưa điền]
- Bài học và đề xuất cải thiện: [Chưa điền]
- Tình trạng tự nộp LMS: [Chưa điền]
