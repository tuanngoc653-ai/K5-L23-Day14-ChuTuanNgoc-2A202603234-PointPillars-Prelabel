# Báo cáo Day 14 — Chu Tuan Ngoc — 2A202603234

- Mã học viên dùng với `--student`: `234`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): box đặt sai hướng, có vật bị vẽ sót và có box thừa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 38 | 2 | 1 | 13,9 |
| `best_config.json` | 6 | 7 | 0 | 8,8 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.5 (`min_points` giữ 0; ở `score_thr=0.5` mọi giá trị `min_points` 0/5/10 đều cho chi phí 8,8).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```text
  s02f20: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.2 (tốt nhất có thể 4.2)
  s04f54: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.3 (tốt nhất có thể 2.3)
  s05f06: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.3 (tốt nhất có thể 2.3)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_234/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm 37% công sửa trên tập A (13,9 → 8,8; từng frame: s02f20 5,8 → 4,2; s04f54 4,0 → 2,3; s05f06 4,1 → 2,3).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_234/frames_B.txt --config d14_234/best_config.json --gt d14_234/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 27 | 17 | 23 | 36,6 |

(12 frame: nhãn 143 hộp, dự đoán 153 hộp, khớp 126.)

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...

## 6. Công cụ tự động và AI

- Nhãn tập B (task `D14-234-B`) được sửa với sự hỗ trợ của một công cụ AI ngoài pre-label của lab: lấy point cloud qua API CVAT, tách cụm điểm, đối chiếu 7 camera, rồi giữ/chỉnh/xoá/thêm hộp (Shape). Nhật ký các thay đổi: [`d14_234/nhat_ky_sua_B.md`](../../d14_234/nhat_ky_sua_B.md).
- Người kiểm: TODO: ghi rõ bạn đã tự kiểm những frame nào trên CVAT và đã sửa thêm gì; nếu tập A cũng dùng công cụ này thì ghi luôn.
- Claude Code: hỗ trợ cài môi trường, chạy các lệnh `scripts/*.py`, giải thích tham số và guideline, điền các bảng số do script in ra (mục 2, 3, 4), commit/push. Dự đoán 5b do tôi đưa ý, Claude Code chỉ trình bày.
