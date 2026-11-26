# Báo cáo Day 14 — Nguyễn Đình Phú — 2A202603333

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202603333`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: **`score_thr` tăng từ 0.1 lên khoảng 0.4** (khoảng tốt 0.3–0.5), đặt `thr_cyc` cao hơn `thr_car`. `min_points` gần như không đổi; `passes=1` làm chi phí tăng.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): **Box thừa nhiều hơn hẳn box sót.** Cấu hình gốc có 102 box dự đoán so với 47 vật thật (xóa 62, thêm 7, sửa 2, chi phí 26.6). Riêng phần xóa đã khoảng 70% chi phí. Box thừa chủ yếu là:
  - hàng rào, bụi cây, dải phân cách;
  - Cyclist giả (s02f51 có 16 Cyclist nhưng không có xe đạp nào);
  - box trên chính xe thu dữ liệu.

  Phần lớn box thừa có score 0.24–0.45, còn xe thật gần thường trên 0.6, nên nâng ngưỡng sẽ bỏ được rác mà mất ít xe thật. Không nên đặt quá cao (≥ 0.6) vì sẽ mất các xe xa hoặc bị che (score khoảng 0.4–0.5). Mỗi box "thêm" (1.0) đắt gấp 3 lần một box "xóa" (0.3), nên đường chi phí sẽ có dạng chữ U.

  `min_points` ít tác dụng vì box rác vẫn có hàng chục điểm. Lỗi Truck/Bus không sửa được bằng ngưỡng score.

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| ------------------ | --: | ---: | --: | ------: |
| Gốc                |  62 |    7 |   2 |    26.6 |
| `best_config.json` |  12 |   11 |   2 |    15.6 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.4, `min_points` 0 → 10 (sweep 5 mức `score_thr` × 3 mức `min_points`).
- Kết quả leave-one-out:
  ```
  s02f51: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 7.2 (tốt nhất có thể 1.9)
  s04f56: cấu hình chọn {'score_thr': '0.4', 'min_points': '10'} → 3.3 (tốt nhất có thể 3.3)
  s05f25: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 12.0 (tốt nhất có thể 7.4)
  ```
- Cấu hình có ổn định trên từng frame không? **Chưa ổn định.** Mỗi lượt leave-one-out chọn một ngưỡng khác nhau (0.3 / 0.4 / 0.5), và chỉ s04f56 đạt mức oracle. Ngưỡng tốt nhất phụ thuộc từng frame: s02f51 nhiều Cyclist giả nên cần ngưỡng cao, còn s05f25 nhiều xe xa score thấp nên ngưỡng cao làm mất xe (s05f25 tốt hơn ở ngưỡng gốc). Tôi vẫn chọn 0.4 vì đó là đáy chữ U trên tổng 3 frame, nằm giữa các lựa chọn leave-one-out, và giảm chi phí mạnh ở 2/3 frame. Với chỉ 3 frame, kết quả này có nguy cơ overfit; tập B sẽ kiểm tra lại. `min_points=10` chỉ giảm thêm 0.6 (bớt 2 box xóa), nên đóng góp chính là `score_thr`.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603333/compare/s02f51.jpg)

| Frame    |      Gốc |    Tuned |
| -------- | -------: | -------: |
| s02f51   |     12.3 |      2.4 |
| s04f56   |      6.6 |      3.3 |
| s05f25   |      7.7 |      9.9 |
| **Tổng** | **26.6** | **15.6** |

- `scripts/pp_compare.py` báo **giảm 41%** công sửa trên tập A (26.6 → 15.6).
- Dự đoán ở mục 1 đúng hay sai? **Phần lớn đúng.** Tôi dự đoán `score_thr` khoảng 0.4 và sweep chọn đúng 0.4. Số xóa giảm từ 62 xuống 12 (−15.0 điểm), đổi lại thêm tăng từ 7 lên 11 (+4.0 điểm), sửa giữ nguyên 2. Đường chi phí có dạng chữ U như dự đoán: 26.6 (0.1) → 19.2 (0.3) → 16.2 (0.4) → 17.2 (0.5). Ở 0.5, xóa chỉ còn 4 nhưng thêm lên 16, vì mỗi xe thật bị mất tốn 1.0 so với 0.3 cho một box rác. Dự đoán `min_points` ít tác dụng cũng đúng (chỉ chênh 0.3–1.2 điểm ở mỗi ngưỡng). Điểm lệch: s05f25 lại **tệ hơn** sau tune (7.7 → 9.9). Ngưỡng 0.4 bỏ mất 4 vật thật score thấp (xe xa phía trên, vật nhỏ bên phải; thêm từ 4 lên 8). Box trên xe thu dữ liệu ở tâm vẫn còn vì có score cao, và 4 Truck/3 Bus vẫn bị sót ở cả hai cấu hình như đã dự đoán.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603333/frames_B.txt --config d14_2A202603333/best_config.json --gt d14_2A202603333/ref_B.json` (12 frame, `ref_B.json` có 156 hộp; 155 hộp trong phạm vi 50 m):

| Cấu hình              | Dự đoán | Xóa | Thêm | Sửa |  Chi phí |
| --------------------- | ------: | --: | ---: | --: | -------: |
| Gốc (`score_thr=0.1`) |     347 | 216 |   24 |   8 |     92.8 |
| `best_config.json`    |     195 |  70 |   30 |   6 | **54.0** |

- Cấu hình đã tune vẫn giảm khoảng **42%** công sửa trên tập B (92.8 → 54.0), gần với mức giảm 41% ở tập A. Cấu hình chọn trên 3 frame không bị overfit nặng.
- Loại box tốn công sửa nhất ở tập B: **box bị sót (thêm, 30 × 1.0 = 30.0 điểm, khoảng 56% chi phí)**. Khi tune, xóa đã giảm mạnh, nên giờ phần thêm chiếm nhiều nhất. Theo lớp (ước tính bằng BEV IoU ≥ 0.3 với `pred_B.json`):
  - Cyclist sót 11 và Pedestrian sót 9: người đi xe máy hoặc đi bộ ở xa có score dưới 0.4 nên bị ngưỡng lọc mất.
  - Bus sót 6 và Truck sót 1: mô hình KITTI không có hai lớp này. Xe buýt sát bên xe thu dữ liệu chỉ thành vài box Car ngắn hoặc không có box.

  Phần xóa còn 70 box (21.0 điểm), gồm:
  - 9 box trên chính xe thu dữ liệu (có ở 9/12 frame);
  - Cyclist giả ở hàng rào, bụi cây, thân cây. Riêng s03f25 và s03f41 chỉ còn 4–5 vật thật nhưng mỗi frame có 12–13 box dự đoán.

## 5. Giới hạn

- **Chỉ tune trên 3 frame.** Leave-one-out cho thấy ngưỡng tốt nhất đổi theo frame (0.3 / 0.4 / 0.5). Tập B giảm tương đương tập A, nhưng 12 frame vẫn là mẫu nhỏ.
- **Mô hình KITTI không có Truck/Bus.** Lớp này luôn phải thêm tay. Ngưỡng score không sửa được; cần mô hình huấn luyện có Truck/Bus hoặc luật hậu xử lý gộp box.
- **Box trên xe thu dữ liệu** xuất hiện lặp lại ở hầu hết frame. Có thể bỏ bằng một luật đơn giản (xóa box có tâm cách LiDAR < 2.5 m); hiện chưa có trong `Config`.
- **Chi phí là công thức** (0.3/1.0/0.5), chưa phải thời gian sửa thật. Ví dụ vẽ một Bus 12 m tốn công hơn nhiều so với thêm một người đi bộ, nhưng cả hai đều tính 1.0.
- **Nhãn tham chiếu không hoàn hảo.** Vật ở xa trên 40 m có quá ít điểm LiDAR nên khó quyết định có hay không. Các box thêm tay được đặt theo tâm đám điểm và kích thước chuẩn trong GUIDELINE, có thể lệch vài chục cm.
