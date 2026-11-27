# Báo cáo Day 14 — Nguyen The Anh — 2A202603242

- Mã học viên dùng với `--student`: `242`
- `seed_tag` trong `frames_A.txt`: `8ec51b8ee5`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tăng `score_thr` (ví dụ từ 0.1 lên khoảng 0.3 - 0.45) kết hợp tăng `min_points` (từ 0 lên 5).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Nhìn ảnh BEV và trực quan hóa tập A (đặc biệt frame s01f44), số lượng box thừa (false positive) xuất hiện rất nhiều (hơn 30 box thừa, chủ yếu là các box Cyclist và Car ảo ở lề đường, cây cối hoặc vật thể xa có score thấp < 0.4). Việc tăng `score_thr` và yêu cầu `min_points=5` sẽ loại bỏ hầu hết các box rác này, giúp giảm đáng kể thao tác xóa (mỗi box xóa tốn 0.3 điểm chi phí) mà ít làm tăng box sót ở cự ly gần.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 34 | 8 | 10 | 23.2 |
| `best_config.json` | 23 | 10 | 9 | 21.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr` tăng từ 0.1 lên 0.35.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  s01f44: cấu hình chọn {'score_thr': '0.3', 'min_points': '0'} → 15.1 (tốt nhất có thể 14.1)
  s04f46: cấu hình chọn {'score_thr': '0.35', 'min_points': '0'} → 2.1 (tốt nhất có thể 1.8)
  s05f13: cấu hình chọn {'score_thr': '0.35', 'min_points': '0'} → 5.2 (tốt nhất có thể 4.5)
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình khá ổn định trên các frame, cả 3 frame đều có xu hướng tối ưu khi nâng ngưỡng score_thr lên vùng 0.3 - 0.35 để loại bỏ các box rác/thừa. Trên s04f46 và s05f13, cấu hình score_thr=0.35 đều được thuật toán chọn; trên s01f44, thuật toán chọn score_thr=0.3 nhưng cấu hình score_thr=0.35 vẫn đạt chi phí 14.1 (mức tốt nhất có thể). Tôi chọn `best_config.json` với `score_thr=0.35` vì nó đạt tổng chi phí thấp nhất trên toàn bộ 3 frame tập A (21.4 so với 23.2 của gốc) và cắt giảm mạnh nhất số lượng box thừa cần xóa (từ 34 xuống 23, tiết kiệm 11 thao tác xóa).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_242/compare/s01f44.jpg)

- `scripts/pp_compare.py` báo giảm 8% công sửa trên tập A (chi phí từ 23.2 giảm xuống 21.4).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 là ĐÚNG. Việc tăng `score_thr` từ 0.1 lên 0.35 đã trực tiếp giải quyết vấn đề lớn nhất được quan sát trên ảnh BEV tập A là số lượng box thừa quá nhiều: số box cần xóa giảm mạnh từ 34 xuống 23 box (giảm 11 thao tác xóa, đặc biệt là các box Cyclist và Car ảo ở vùng biên cự ly xa hoặc ven đường). Dù số box cần thêm tăng nhẹ từ 8 lên 10 và số box cần sửa giảm từ 10 xuống 9, mức giảm của box thừa áp đảo giúp tổng chi phí sửa nhãn giảm 8%.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_242/frames_B.txt --config d14_242/best_config.json --gt d14_242/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 122 | 14 | 3 | 52.1 |

- Loại box tốn công sửa nhất ở tập B: box thừa chiếm phần lớn công sửa. Trong 12 frame có 122 box cần xóa, tương ứng trọng số 36.6/52.1, cao nhất ở từng frame là s05f01 với 21 box xóa và chi phí 7.8. Sau xóa box thừa, 14 box bị sót tốn 14.0 điểm và 3 box sai cần chỉnh tốn 1.5 điểm.

## 5. Giới hạn

- 3 frame tune là quá ít: Kích thước mẫu tập A chỉ gồm 3 frame nên việc tune siêu tham số rất dễ gặp rủi ro overfit vào ngữ cảnh cụ thể của 3 frame này, cấu hình tối ưu trên tập A chưa chắc đã hoàn toàn tối ưu trên các kịch bản giao thông đa dạng khác (thực tế leave-one-out ở frame s05f13 chi phí đã tăng nhẹ từ 4.5 lên 5.2).
- Giới hạn mô hình KITTI: Model PointPillars gốc được huấn luyện trên KITTI chỉ nhìn 90° phía trước với 3 lớp (Car, Pedestrian, Cyclist) và LiDAR 64 tia. Khi áp dụng lên bộ dữ liệu VinFast 360°, mô hình không nhận diện được xe tải (Truck) và xe buýt (Bus) mà phải phụ thuộc vào luật kích thước hậu xử lý; đồng thời khả năng phát hiện Pedestrian và Cyclist ở khoảng cách xa vẫn còn hạn chế và hay sinh box ảo.
- Công thức chi phí chưa phản ánh thời gian thực tế: Công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` là một đại lượng quy ước định lượng tương đối. Trong thực tế gán nhãn 3D cuboid, việc căn chỉnh chính xác chiều cao, đáy tiếp đất và góc xoay yaw của một box phức tạp thường tốn nhiều thời gian và sự tập trung hơn nhiều so với việc chỉ xóa một box thừa.
