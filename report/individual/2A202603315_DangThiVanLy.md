# Báo cáo Day 14 — Đặng Thị Vân Ly — 2A202603315

> Báo cáo cá nhân của Đặng Thị Vân Ly.

- Mã học viên dùng với `--student`: `2A202603315`
- `seed_tag` trong `frames_A.txt`: `5a7fa52eb3`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: **`score_thr`**
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): box thừa nhiều hơn box sót. Lý do: model có 94 box nhưng nhãn tham chiếu chỉ có 37 box; phải xóa 58 box và chỉ thêm 1 box.

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| -------------------- | ---: | ----: | ---: | -------: |
| Gốc                 |   58 |     1 |    1 |     18.9 |
| `best_config.json` |    9 |     8 |    1 |     11.2 |

- Tham số đã đổi trong `best_config.json`: `score_thr` tăng lên `0.5`; `min_points=0`.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  - `s01f15`: cấu hình chọn `score_thr=0.5, min_points=0` → `4.8`; tốt nhất có thể `4.0`.
  - `s03f44`: cấu hình chọn `score_thr=0.4, min_points=0` → `7.2`; tốt nhất có thể `5.1`.
  - `s04f17`: cấu hình chọn `score_thr=0.5, min_points=0` → `1.3`; tốt nhất có thể `0.9`.
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:

  - Cấu hình có cải thiện rõ so với cấu hình gốc, nhưng kết quả leave-one-out cho thấy hiệu quả chưa hoàn toàn ổn định vì tập tune chỉ có 3 frame. Tôi vẫn chọn cấu hình này vì có chi phí tổng thấp nhất trên tập A.

## 3. Trước/sau (bước 8)

![so sánh tập A](../../d14_2A202603315/compare/s01f15.jpg)

- `scripts/pp_compare.py` báo giảm từ `18.9` xuống `11.2` trên 3 frame tập A, tương đương giảm khoảng `40.7%`, làm tròn là `41%`.
- Chi tiết theo frame:

| Frame  | Chi phí gốc | Chi phí sau tune |
| ------ | ------------: | ----------------: |
| s01f15 |           8.4 |               4.8 |
| s03f44 |           9.6 |               5.1 |
| s04f17 |           0.9 |               1.3 |

- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 là đúng vì kết quả sweep cho thấy tham số `score_thr` có ảnh hưởng lớn đến số box cần sửa. Cấu hình được chọn là `score_thr=0.5`, `min_points=0`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603315/frames_B.txt --config d14_2A202603315/best_config.json --gt d14_2A202603315/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| ---: | ----: | ---: | -------: |
|   29 |    10 |    1 |     19.2 |

- Loại box tốn công sửa nhất ở tập B: các box bị bỏ sót hoặc cần thêm thủ công, vì tổng số box thêm là 10; ngoài ra có 29 box thừa cần xóa.

## 5. Giới hạn

- Tập tune chỉ có 3 frame nên cấu hình tốt nhất có thể bị overfit.
- Model được huấn luyện trên KITTI, không phải dữ liệu VF, nên có thể bỏ sót Pedestrian/Cyclist và chưa nhận diện tốt Truck/Bus.
- Công thức chi phí `0.3·xóa + 1.0·thêm + 0.5·sửa` là quy ước của bài lab, không phải thời gian sửa thực tế.
