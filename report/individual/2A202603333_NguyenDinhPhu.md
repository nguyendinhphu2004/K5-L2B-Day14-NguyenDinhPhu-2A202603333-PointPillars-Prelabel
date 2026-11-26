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

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
