# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt`, dùng nhất quán ở các vòng.
- **Bộ test:** 30 ảnh; 83 box `car`, 6 box `truck` và 10 box `pedestrian`.
- **Cách chọn 20 ảnh vòng 0:** Tôi giữ nguyên danh sách công cụ gợi ý với seed 42, trải đều các đoạn ghi.
- **Trường hợp khó khi gán nhãn:** Với xe khó phân biệt giữa `car` và `truck`, chẳng hạn `d19_047.jpg`, tôi cân nhắc công năng và chọn `truck` khi xe thiên về chở hàng hoặc chuyên dụng.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.597 | 0.776 | 0.768 | 0.772 | 0.875 | 0.275 | 0.642 |
| round0 | 20 | 0.670 | 0.804 | 0.828 | 0.816 | 0.917 | 0.497 | 0.597 |
| round1 | 35 | 0.737 | 0.821 | 0.879 | 0.849 | 0.938 | 0.648 | 0.626 |
| round2 | 50 | 0.740 | 0.806 | 0.879 | 0.841 | 0.935 | 0.662 | 0.621 |

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | Ví dụ chỉnh sửa |
|---|---:|---|---|
| round1 | 15/15 | 38 / 24 / 4 / 9 / 12 | `d19_012.jpg`: tôi chỉnh tọa độ một số box car và xóa một box. |
| round2 | 15/15 | 30 / 8 / 1 / 2 / 3 | `d19_008.jpg`: tôi chỉnh tọa độ một số box car. |

Khi soát pre-label, tôi thấy nhiều box chưa ôm sát vật thể; ngoài ra có box lặp và một số trường hợp nhầm `car` với `truck`. Tôi chỉnh các box cần thiết và duyệt từng ảnh. Không xác định được nguyên nhân cụ thể model phân vân ở hai ảnh ví dụ trên.

## 4. Phân tích

So với baseline COCO, mAP50 tăng từ 0.597 lên 0.740 ở round2. AP50 của `car` tăng từ 0.875 lên 0.935, `truck` tăng từ 0.275 lên 0.662, còn `pedestrian` giảm từ 0.642 xuống 0.621.

`truck` cải thiện nhiều nhất; `pedestrian` có AP50 thấp nhất ở vòng cuối và không cải thiện so với baseline. Trong 50 ảnh train, tôi gán 19 box truck trong 12 ảnh và 13 box pedestrian trong 8 ảnh. Tôi cho rằng số ví dụ pedestrian ít hơn có thể khiến model có ít cơ hội học các tình huống đa dạng. Đây chỉ là giả thuyết; tập test cũng nhỏ, chỉ có 6 box truck và 10 box pedestrian.

- **Bỏ sót:** Ở `d19_042.jpg`, model vòng 2 bỏ sót một pedestrian. Người này hơi mờ nhưng vẫn có hình người rõ ràng. Độ mờ hoặc số ví dụ pedestrian ít trong tập train có thể là yếu tố; tôi chưa xác định chắc nguyên nhân.
- **Nhận nhầm:** Ở `d19_024.jpg`, model dự đoán thêm car không khớp nhãn test. Ảnh có nhiều xe cao dưới ngưỡng 16 px nên không được gán theo guideline; một giả thuyết là model dự đoán các vật nhỏ không thuộc tiêu chí gán nhãn. Tôi chưa xác nhận từng box thừa ứng với xe nào.
- **So với vòng 0:** Tôi giữ danh sách gợi ý trải đều các đoạn ghi ở vòng 0; các vòng sau dùng danh sách model chọn theo độ bất định và các bộ lọc. Qua soát pre-label, tôi phải kiểm lại cả box chưa khít, box lặp và lớp của vật.

## 5. Giới hạn

Test chỉ có 30 ảnh từ ba đoạn ghi, nên kết quả có thể chưa đại diện cho đường sá, thời tiết và góc quay khác; số box truck và pedestrian trong test cũng ít. Tôi dừng ở round2 sau các vòng bắt buộc. Nếu có thêm hai giờ, tôi sẽ làm thêm một vòng và tập trung kiểm tra các trường hợp pedestrian.
