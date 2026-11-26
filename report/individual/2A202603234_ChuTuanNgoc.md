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
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Có, trong phạm vi 3 frame. Khi bỏ ra từng frame và tune trên 2 frame còn lại, cả ba lần đều chọn lại `score_thr=0.5`, và trên frame bị bỏ ra nó cho đúng chi phí thấp nhất có thể (4,2 / 2,3 / 2,3). Cả ba frame đều giảm (5,8→4,2; 4,0→2,3; 4,1→2,3), không frame nào tệ đi. Tôi chọn vì đây là cấu hình rẻ nhất trên tổng và trên từng frame. Hai điểm cần dè dặt: 0,5 là giá trị lớn nhất của lưới nên ngưỡng tối ưu có thể còn cao hơn mà sweep chưa thử; và ở 0,5 thì `min_points` 0/5/10 cho cùng kết quả, nên tham số này chưa được kiểm chứng. Trên tập B (12 frame mới), chi phí trung bình là 36,6/12 ≈ 3,05 mỗi frame, cùng mức với tập A (8,8/3 ≈ 2,9), nên cấu hình không bị overfit rõ rệt.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_234/compare/s05f06.jpg)

- `scripts/pp_compare.py` báo giảm 37% công sửa trên tập A (13,9 → 8,8; từng frame: s02f20 5,8 → 4,2; s04f54 4,0 → 2,3; s05f06 4,1 → 2,3).
Chọn ảnh `s05f06` vì đây là frame giảm nhiều nhất (4,1 → 2,3).

| | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Tập A, gốc | 38 | 2 | 1 | 13,9 |
| Tập A, `score_thr=0.5` | 6 | 7 | 0 | 8,8 |
| s05f06, gốc → tuned | 12 → 1 | 0 → 2 | 1 → 0 | 4,1 → 2,3 |

- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: dự đoán nêu ba lý do: hộp thừa, vật bị sót và hộp sai hướng. Đối chiếu với bảng trên:
  - Hộp thừa giảm mạnh (xóa 38 → 6).
  - Số vật bị sót tăng (thêm 2 → 7).
  - Hộp sai hướng không ảnh hưởng chi phí, vì công thức so hướng theo modulo 180°.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_234/frames_B.txt --config d14_234/best_config.json --gt d14_234/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 27 | 17 | 23 | 36,6 |

(12 frame: nhãn 143 hộp, dự đoán 153 hộp, khớp 126.)

- Loại box tốn công sửa nhất ở tập B: **Car** về tổng chi phí (14,8 điểm: xóa 11, thêm 4, sửa 15), nhưng tính trên mỗi hộp thì **Cyclist** đắt nhất (12,2 điểm dù ít hộp hơn nhiều: xóa 14, thêm 4, sửa 8). Hộp Cyclist thừa chủ yếu là hàng cây, bụi, cột hoặc xe đạp dựng không người mà model gọi là Cyclist (14 trên tổng 27 hộp phải xóa). Toàn bộ 23 hộp phải sửa đều do kích thước (cao 16 lần, rộng 12, dài 8), không có hộp nào sai lớp, lệch tâm hay sai trục: model KITTI cho hộp xe thấp và hẹp hơn nhãn VF (nhãn VF tính cả gương, đáy sát mặt đường). Phần thêm (17 hộp, 1 điểm mỗi hộp) gồm cả 3 Bus và 3 Truck mà model không có lớp tương ứng, cộng 4 Cyclist và 3 Pedestrian bị sót. Frame tốn nhất là s01f24 (9,1 điểm): ngã tư đông xe máy, người đi bộ và một xe buýt phía sau bị sót.

## 5. Giới hạn

- **Chỉ 3 frame để tune.** Leave-one-out ổn định, nhưng 3 frame quá ít để tin chắc. Ngoài ra 0,5 là giá trị lớn nhất của lưới `score_thr` nên ngưỡng tốt nhất có thể còn cao hơn mà sweep chưa thử, và ở 0,5 thì `min_points` 0/5/10 không khác nhau nên tham số này chưa được kiểm chứng.
- **Model KITTI không có Truck/Bus và yếu với người, xe hai bánh.** Ở tập B, 3 Bus và 3 Truck phải thêm tay. Truck/Bus chỉ có được nhờ luật kích thước (`truck_l_min`, `bus_l_min`), không phải do model nhận ra. Model còn gọi hàng cây, cột là Cyclist (14 trên 27 hộp phải xóa).
- **Chi phí là công thức, chưa phải thời gian sửa thật.** Trọng số 0,3/1,0/0,5 là giả định. Công thức so hướng theo modulo 180° nên hộp ngược đầu xe không bị tính, dù trên CVAT vẫn phải xoay lại. Một hộp lệch nhiều và một hộp lệch vừa quá ngưỡng 0,2 m cũng tính như nhau (0,5).
- **Nhãn tham chiếu phụ thuộc người sửa.** `ref_A`/`ref_B` là nhãn của chính tôi (tập B có công cụ AI hỗ trợ, xem mục 6), không phải nhãn chuẩn. Ví dụ, việc tôi nới hộp để bao gương và đặt đáy sát đường làm tăng số hộp "sửa kích thước" (23 hộp ở tập B), nên chi phí phản ánh cả cách tôi gán nhãn chứ không chỉ chất lượng model.
- **Chỉ chấm trong 50 m.** Vật ở xa hơn (ví dụ Bus và Car ở khoảng 58 m tại s01f09) không ảnh hưởng chi phí, dù vẫn có thể cần nhãn trong dữ liệu thật.

## 6. Công cụ tự động và AI

- Nhãn tập B (task `D14-234-B`) được sửa với sự hỗ trợ của một công cụ AI ngoài pre-label của lab: lấy point cloud qua API CVAT, tách cụm điểm, đối chiếu 7 camera, rồi giữ/chỉnh/xoá/thêm hộp (Shape). Nhật ký các thay đổi: [`d14_234/nhat_ky_sua_B.md`](../../d14_234/nhat_ky_sua_B.md).
- Người kiểm: tôi đã kiểm lại nhãn tập B trên CVAT sau khi công cụ AI sửa.
- Tóm tắt thay đổi trên tập B (151 → 145 hộp, theo nhật ký):
  - **Xoá 21 hộp thừa.** Phần lớn là hộp nằm trên hàng cây hoặc bụi, hàng rào, cột: các "Cyclist" ở dải cây (s02f45, s03f24, s03f56, s05f48) và hộp dính vào bồn cây giữa đường. Hai hộp ở s01f24 là hộp lơ lửng và một hộp có 12 điểm.
  - **Thêm 15 vật bị sót:**
    - 3 xe buýt: s01f24 phía sau, s02f10 bên trái phía sau, s03f56 phía sau.
    - 2 xe tải: s01f24 phía trước ~35 m, s05f14 phía sau ~34 m.
    - 3 xe con: van sát bên phải ở s05f48, van trắng ở s01f49, một xe ở s03f24.
    - 7 người và xe hai bánh: xe máy và người ở góc ngã tư s01f24, các xe đạp ở s01f49, s03f56, và một người đi bộ ở s02f10.
  - **Chỉnh 126 hộp còn lại:**
    - Đáy đặt sát mặt đường. Nếu mặt đường đo quanh hộp lệch quá 0,3 m so với đáy cũ (thường do bụi cây che) thì giữ đáy cũ của mô hình.
    - Hộp nới ra cho bao hết điểm của xe, kể cả gương; xe con rộng tối đa 2,15 m.
    - Mô hình đặt ngược đầu 11 xe; đã đảo lại.
    - Hộp ở s01f09 đổi lớp thành Truck, vì camera thấy xe tải trắng sau hàng cây.
- Claude Code: hỗ trợ cài môi trường, chạy các lệnh `scripts/*.py`, giải thích tham số và guideline, điền các bảng số do script in ra (mục 2, 3, 4), commit/push. Dự đoán 5b và kết luận đối chiếu mục 3 do tôi đưa ý, Claude Code chỉ trình bày vào mẫu.
