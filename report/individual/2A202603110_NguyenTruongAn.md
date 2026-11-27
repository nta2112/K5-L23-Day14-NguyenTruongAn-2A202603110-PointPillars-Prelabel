# Báo cáo Day 14 — Nguyễn Trường An — 2A202603110

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: 110
- `seed_tag` trong `frames_A.txt`: 393590736f

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): ngưỡng độ tin cậy càng cao thì box xuất hiện càng ít, box lỗi sẽ giảm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 24 | 3 | 2 | 11.2 |
| `best_config.json` | 24 | 3 | 2 | 11.2 |

- Tham số đã đổi trong `best_config.json`: ko đổi
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): 
  s02f31: cấu hình chọn {'score_thr': '0.1', 'min_points': '0'} → 4.1 (tốt nhất có thể 3.8)
  s03f52: cấu hình chọn {'score_thr': '0.1', 'min_points': '0'} → 4.8 (tốt nhất có thể 4.5)
  s04f30: cấu hình chọn {'score_thr': '0.1', 'min_points': '5'} → 4.3 (tốt nhất có thể 2.3)
- Cấu hình có ổn định trên từng frame, chênh lệch thấp. Tôi vẫn giữ vì tổng chi phí thấp nhất và gần tối ưu trên cả 3 frame

## 3. Trước/sau (bước 8)

![so sánh](../../d14_110/compare/s02f31.jpg)

- `scripts/pp_compare.py` báo giảm 0% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: về chiều tác động: nghĩ rằng tăng score_thr sẽ giảm box lỗi, thực tế tăng  score_thr chỉ giảm ít box cần xóa (24 → 11 ở mức 0.4) nhưng số box bị sót tăng mạnh (3 → 27).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_110/frames_B.txt --config d14_110/best_config.json --gt d14_110/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 180 | 9 | 38 | 82.0 |

- Loại box tốn công sửa nhất ở tập B: Cyclist. Model nhầm cây thành cyclist hoặc ở các vùng cực nhỏ, mờ vẫn đánh cyclist.

## 5. Giới hạn

- Chỉ tune trên 3 frame: nếu bớt đi một frame, cấu hình được chọn có thể đổi hẳn. 3 frame là quá ít để kết luận chắc chắn về tham số tối ưu.

- model học trên KITTI nên không học các lớp như Truck/Bus những vật này phải tự thêm tay. Ngoài ra nó hay nhầm các vật nhỏ trên dữ liệu VF, đặc biệt là xe máy/người đi bộ: nhiều box phải xóa hoặc vẽ lạ hoàn toàn.