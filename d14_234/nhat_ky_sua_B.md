# Nhật ký sửa tập B (task 29) — bản nháp do AI tạo, cần người kiểm

Cách làm: lấy point cloud qua API CVAT, tách cụm điểm, đối chiếu 7 camera; hộp pre-label được giữ, chỉnh đáy theo mặt đường, nới kích thước cho bao điểm (gồm gương), đảo hướng khi ngược đầu xe; xoá hộp không có vật; thêm vật bị sót bằng Shape.

| Frame | Trước | Sau | Xoá (m#) | Đảo hướng (m#) | Đổi lớp | Thêm |
|---|---|---|---|---|---|---|
| s01f09 | 14 | 14 | - | 7, 11 | m9->Truck | - |
| s01f24 | 21 | 25 | 14, 18 | - | - | Bus, Truck, Cyclist, Cyclist, Pedestrian, Pedestrian |
| s01f49 | 14 | 16 | - | 10 | - | Car, Cyclist |
| s02f10 | 16 | 18 | - | 11 | - | Bus, Pedestrian |
| s02f26 | 9 | 8 | 9 | 8 | - | - |
| s02f45 | 10 | 6 | 6, 7, 8, 10 | - | - | - |
| s03f24 | 8 | 5 | 4, 5, 7, 8 | 2 | - | Car |
| s03f41 | 6 | 5 | 4 | 5, 6 | - | - |
| s03f56 | 10 | 9 | 6, 8, 10 | 9 | - | Cyclist, Bus |
| s05f14 | 18 | 17 | 16, 17 | 7 | - | Truck |
| s05f31 | 17 | 17 | - | 6, 13 | - | - |
| s05f48 | 8 | 5 | 3, 4, 5, 6 | - | - | Car |

Tổng: xoá 21, thêm 15, chỉnh 126 (giữ nguyên 4). 151 -> 145 hộp.