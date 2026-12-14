# Báo cáo Lab Day 27 · Dữ liệu tổng hợp và Sim-to-Real cho ca hiếm

- **MSHV:** 2A202603995
- **Họ và tên:** Nguyễn Minh Triết
- **Lớp (L3/L4):** L3

## 1. Dự đoán

Điền 5 dự đoán **trước khi** chạy `python run.py all` (kiểm tra bằng `python run.py check CP0`):

| # | Câu hỏi | Dự đoán |
|---|---|---|
| 1 | Khi chia tập ngẫu nhiên theo từng khung hình thay vì theo cảnh video (`scene_id`), Recall nhóm đêm mưa trên tập kiểm định sẽ thay đổi theo chiều nào và vì sao? | Tăng. Các khung liền kề cùng `scene_id` nằm ở cả train lẫn val nên model được chấm trên dữ liệu gần giống lúc học, Recall đêm mưa bị thổi phồng. |
| 2 | Nếu trộn thẳng lô dữ liệu AI sinh (`gen_pool`) chưa qua kiểm chứng nhãn vào tập huấn luyện, chuyện gì xảy ra với Recall đêm mưa và ban ngày? | Recall đêm mưa tăng ít hoặc không tăng, vì vật có trong cảnh nhưng thiếu nhãn khiến model học đó là nền. Ban ngày có thể giảm nhẹ hoặc tăng báo động giả. |
| 3 | Lặp lại (oversample) 24 khung đêm mưa thật lên 15 lần có mang lại lượng thông tin tương đương 360 mẫu mới độc lập không? | Không. Bản sao không thêm thông tin mới; trọng số lớn tập trung vào 24 khung làm cỡ mẫu hiệu dụng thấp hơn nhiều so với số lượt danh nghĩa. |
| 4 | Trong hai cách sửa dữ liệu 3D Simulator: thêm nhiễu thật rộng (rớt tín hiệu 78 %, nhiễu biên độ ±340 %) hay thêm nhiễu khớp thống kê của log đêm mưa thật chưa gán nhãn, cách nào cho kết quả tốt hơn trên dữ liệu thật? | Nhiễu khớp thống kê log thật tốt hơn. Nhiễu quá rộng (rớt 78 %, biên độ ±340 %) làm mất phần lớn tín hiệu phân biệt. |
| 5 | Khi tăng tỷ lệ dữ liệu tổng hợp sạch `α` lên rất cao (85 %), chỉ số nào sẽ cảnh báo hiện tượng quên nhóm cũ (catastrophic forgetting) trên tập kiểm định thật? | `day_clear_f1` giảm (precision ban ngày tụt, báo động giả tăng), có thể trước cả khi `day_clear_recall` giảm rõ. |

## 2. Kiểm toán ban đầu và rò rỉ cảnh (CP1)

- Recall `v1` khi chia đúng theo cảnh (`honest_split`): ban ngày `day_clear` = 96,11 %, đêm mưa `night_rain` = 68,33 %, `macro_recall` = 88,75 %.
- Recall `v1` khi chia sai theo khung (`leaky_split`): đêm mưa `night_rain` = 77,27 %, độ thổi phồng `optimism_gap` = +8,94 điểm %.
- Vì sao điểm tổng và bản chia sai che khuất sự cố: `overall` recall vẫn là 90,52 % vì đêm mưa chỉ có 120 trong 612 mẫu kiểm định, còn `day_clear` chiếm 360 mẫu. Bản chia sai dùng chung 216 `scene_id` giữa train và val (100 % khung val bị rò rỉ), nên model được chấm trên cảnh đã thấy. Trong `fig_cp1_slices.png`, cột đêm mưa tăng từ 68 % lên 77 %; không phải lát cắt nào cũng bị thổi phồng (đêm quang giảm nhẹ).

## 3. Phễu làm sạch dữ liệu AI sinh và cỡ mẫu hiệu dụng (CP2–CP3)

| Giai đoạn | Số mẫu còn lại / bị loại | Nhận xét từ `results/cp2_label_trust.json` & `cp3_curation.json` |
|---|---|---|
| Tổng mẫu `gen_pool` ban đầu | 640 | Chưa kiểm chứng nhãn |
| Bị loại do ảo giác thiếu vật / lệch hộp / vật ma | loại 62 / 62 / 63, còn 453 | Precision mẫu sạch trên tập kiểm tay = 100 % (40 mẫu được giữ); loại được 100 % mẫu bẩn trong tập kiểm tay |
| Bị loại do rò rỉ tập kiểm định & trùng lặp | loại 20 rò rỉ + 108 trùng, còn 325 | Chọn theo độ bất định dưới ngân sách được 140 mẫu; CP5 dùng cả 325 mẫu |
| Cỡ mẫu hiệu dụng `ESS` khi oversample ×15 | 215,27 | So với số lượt danh nghĩa = 852 (chỉ còn khoảng 25 %) |

## 4. Thu hẹp khoảng cách Sim-to-Real (CP4)

- Tỷ lệ rớt tín hiệu cảm biến ước lượng từ log đêm mưa chưa gán nhãn `dropout_p` = 0,2342, khoảng cách chuẩn L2 `mean_l2_gap` = 10,07. Trước đó đã loại 9 khung NaN/Inf và 4 khung gai nhiễu khỏi 420 khung sim.
- Đối chiếu 4 cấu hình (Recall đêm mưa / Recall ban ngày / F1 ban ngày):

| Cấu hình | `night_rain` recall | `day_clear` recall | `day_clear` F1 |
|---|---|---|---|
| `real_only` | 68,33 % | 96,11 % | 97,74 % |
| `raw_sim` | 55,00 % | 46,67 % | 52,83 % |
| `wide_dr` | 76,67 % | 91,67 % | 93,75 % |
| `targeted_dr` | 95,00 % | 90,56 % | 92,61 % |

`raw_sim` làm hỏng cả hai nhóm. `targeted_dr` hơn `raw_sim` 40 điểm % ở đêm mưa, nhưng ở mức trộn 30 % của phép so này nó vẫn làm ban ngày giảm khoảng 5,6 điểm % recall so với `real_only`.

## 5. Quyết định tỷ lệ trộn, hiệu chuẩn ngưỡng và bàn giao `det-v2` (CP5)

- Tỷ lệ trộn được chọn `α*` = 0,10; các tỷ lệ bị loại do vi phạm ngưỡng bảo vệ (`max_day_drop = 4,0 %`): 0,20; 0,30; 0,45; 0,65; 0,85. F1 ban ngày tối thiểu cho phép là 93,74 %.
- Ngưỡng sau hiệu chuẩn `calibrated_threshold` = 0,60 (FPR ban ngày = 1,67 %), `ECE` = 0,0324 (đo trên xác suất của model, không phụ thuộc ngưỡng).
- **Cảnh báo trước khi phát hành:** `α*` được chọn ở ngưỡng 0,50 (recall ban ngày 92,22 %, F1 94,32 %). Ở ngưỡng bàn giao 0,60, recall ban ngày còn 89,44 % và F1 còn 93,60 %, tức giảm 6,7 và 4,1 điểm % so với `v1` ở ngưỡng 0,50. Cả hai đều vượt mức bảo vệ 4,0 điểm %. Cần chọn `α` và ngưỡng cùng lúc, hoặc kiểm tra lại ràng buộc sau khi đổi ngưỡng.
- So sánh ở cùng ngân sách huấn luyện trên tập kiểm định thật (ngưỡng 0,50):
  - `v1` (`α = 0`): đêm mưa = 68,33 %, F1 ban ngày = 97,74 %.
  - Trộn bừa chưa lọc (`α = 0,30`): đêm mưa = 53,33 %, F1 ban ngày = 67,46 %.
  - `det-v2` đã lọc + Targeted DR tại `α*`: đêm mưa = 85,00 %, F1 ban ngày = 94,32 %.
  - Đối chứng thêm, oversample đêm mưa thật ×15: đêm mưa = 86,67 %, F1 ban ngày = 92,70 %. Đêm mưa nhỉnh hơn `det-v2` nhưng F1 ban ngày dưới mức cho phép.
- Vì sao không dùng tập kiểm tra có lẫn ảnh sinh làm thước đo phát hành: đường `corrupted_synth_test_recall` vẫn tăng đến 96,15 % ở `α = 0,85`, trong khi trên dữ liệu thật recall ban ngày đã rơi xuống 82,78 % và F1 còn 83,71 %. Tập này gần với dữ liệu train tổng hợp và không đo ràng buộc ban ngày, nên sẽ khuyến khích chọn `α` quá cao.
- Bốn lỗi cài sẵn:
  - `B1` (`audit.py`, `optimism_gap`): trừ ngược dấu, khiến điểm bị thổi phồng hiện thành số âm.
  - `B2` (`label_trust.py`, `box_area`): hai cạnh âm nhân nhau ra diện tích dương, làm sai IoU của hộp rỗng hoặc hai hộp rời nhau.
  - `B3` (`sim_adapt.py`, `channel_mean_std`): gộp mọi kênh thành một mean/std, nên căn chỉnh sim sang miền thật bị sai theo từng kênh.
  - `B4` (`mixing.py`, `expected_calibration_error`): lấy trung bình đều các bin, khiến bin rất ít mẫu chi phối ECE.

## 6. Đối chiếu dự đoán và đề xuất cho Buổi 13

- Đối chiếu 5 dự đoán:
  1. Đúng chiều: đêm mưa bị thổi phồng +8,94 điểm %.
  2. Đúng một phần: recall đêm mưa không tăng mà còn giảm (68,33 → 53,33 %). Ban ngày giảm mạnh hơn nhiều so với "giảm nhẹ" (F1 97,74 → 67,46 %). Phép so này trộn cả sim chưa DR nên không tách được riêng tác động của `gen_pool`.
  3. Đúng: ESS 215,27 so với 852 lượt danh nghĩa.
  4. Đúng: targeted 95,00 % so với wide 76,67 % ở đêm mưa, dù wide giữ ban ngày tốt hơn một chút.
  5. Đúng một phần: ở `α = 0,85` F1 ban ngày giảm còn 83,71 %, nhưng recall cũng giảm còn 82,78 %. Không thấy F1 cảnh báo sớm hơn recall.
- Đề xuất cho Buổi 13: chạy vòng kín với cả ngưỡng 0,50 và 0,60; theo dõi recall ban ngày theo từng cảnh; kiểm định đêm mưa trên nhiều cảnh thật mới (hiện chỉ 120 khung); chưa phát hành `det-v2` cho tới khi ràng buộc ban ngày đạt ở đúng ngưỡng sẽ dùng.