# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603328
Link fork GitHub: https://github.com/leducthanh26012003/K5-L2-Lab-Day18-LeDucThanh-2A202603328-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Kaggle, GPU (CUDA device 0)

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Lệnh `labels` báo: tập test còn 96 car, 21 person (giữ nguyên 114, chỉnh 3, thêm 0, xóa 26); tập train còn 136 car, 13 person (giữ nguyên 144, chỉnh 1, thêm 4, xóa 32). Lab tự bỏ box có diện tích dưới 144 px².

Lỗi hay gặp nhất của nhãn gán sẵn là nhận nắp capo của xe gắn camera thành `car`, có khi 2–3 box chồng nhau trong một ảnh (r047.jpg, r050.jpg, r053.jpg). Lỗi thứ hai là gán người đang đi xe đạp thành `person` (r011.jpg, r031.jpg, r034.jpg); các box này đã xóa. Ở r031.jpg, biển hiệu bên phải bị gán thành vật và cũng đã xóa.

Trường hợp khó quyết định: xe chỉ lộ một phần ở mép ảnh (r014.jpg) hoặc sau bụi cây (r062.jpg).

Ghi chú dùng AI: Claude Code được dùng để soát lại ảnh, sửa hai nhãn (r019.jpg, r058.jpg) theo yêu cầu và soạn mục này; theo học viên, giảng viên cho phép.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 62.6

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 51.2 | 63.9 | 38.6 | 92.9 |
| synth_only | 32.9 | 41.7 | 24.0 | 95.5 |

`synth_only` đạt 95,5 trên ảnh mô phỏng nhưng chỉ 32,9 trên ảnh thật, nên gap là 95,5 − 32,9 = 62,6 điểm. Trên ảnh thật, recall của lượt này chỉ 28,2%.

Trong `results/synth_only_misses.jpg`, ảnh r015 có xe bán tải màu tối ở giữa đường khá lớn mà vẫn bị bỏ sót. Ở r028, các xe đỗ và người ở xa cũng bị sót. Trong các ảnh mô phỏng xem ở `*_batch.jpg`, xe buýt trắng thường chiếm giữa khung và một người đứng gần; ảnh thật có nhiều xe nhỏ, xe đỗ che nhau, bóng cây và nền tối hơn. Khác biệt về cỡ vật và bối cảnh này là một giả thuyết cho gap, chưa được đo riêng.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Mọi lượt dùng seed 0, 400 bước, freeze 10. Ảnh mô phỏng được script chọn theo seed, không lọc điều kiện và không dùng danh sách loại; không sửa `scripts/augment.py`.

- `thu1` (30 thật + 200 synth). Giả thuyết: thêm synth giúp AP50. Kết quả 52,8 (+1,6 so với `real_only`): car tăng 7,1 nhưng person giảm 4,0. Quyết định: giảm số synth.
- `thu2` (30 + 100). Giả thuyết: ít synth hơn thì person bớt giảm. Kết quả 55,1: car 71,8, person 38,4, gần bằng `real_only`. Quyết định: dùng làm gốc cho các lượt sau.
- `thu3` (`thu2` + fliplr 0,5, đơn giản). Giả thuyết: lật ngang giúp tăng AP50. Kết quả 55,0, coi như không đổi. `thu3_batch.jpg` cho thấy chữ CARLA bị đảo, box vẫn khớp vật. Quyết định: không giữ.
- `thu4` (`thu2` + mosaic 1,0, nâng cao). Giả thuyết: mosaic giúp gặp nhiều bối cảnh hơn. Kết quả 54,5: car tăng lên 74,7 nhưng person giảm còn 34,4. Trong `thu4_batch.jpg` nhiều vật bị cắt ở mép ghép, có box chỉ còn một mảnh xe, và cùng một cảnh lặp lại nhiều lần. Quyết định: không giữ.
- `thu5` (`thu2`, lặp ảnh thật 3 lần). Giả thuyết: tăng tỉ lệ ảnh thật giúp person. Person tăng lên 40,8 nhưng car giảm còn 66,8, AP50 chung 53,8. Quyết định: không giữ.
- `thu6` (`thu2`, imgsz 640). Giả thuyết: ảnh lớn hơn giúp vật nhỏ. Kết quả 67,7: car 84,6, person 50,8, recall 72,6. Quyết định: chọn lượt này.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 51.2 | 63.9 | 38.6 | 58.1 | 73.9 | 92.9 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 32.9 | 41.7 | 24.0 | 28.2 | 78.6 | 95.5 |
| thu6 | 30+100+0 | 400 | 640 | 10 | 67.7 | 84.6 | 50.8 | 72.6 | 79.4 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 55.1 | 71.8 | 38.4 | 58.1 | 74.7 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 55.0 | 71.4 | 38.5 | 59.0 | 77.5 | 98.0 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 54.5 | 74.7 | 34.4 | 59.0 | 71.9 | 99.8 |
| thu5 | 90+100+0 | 400 | 480 | 10 | 53.8 | 66.8 | 40.8 | 56.4 | 71.7 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 52.8 | 71.0 | 34.6 | 59.0 | 78.4 | 99.8 |

Cấu hình đã chọn: `thu6` (30 ảnh thật + 100 ảnh mô phỏng, imgsz 640, không augmentation). AP50 thật 67,7, cao hơn `real_only` 16,5 điểm (67,7 − 51,2). So với `thu2`, chỉ đổi imgsz đã tăng 12,6 điểm; phần còn lại 3,9 điểm đến từ việc thêm 100 ảnh mô phỏng ở imgsz 480.

Trong `results/thu6_misses.jpg` vẫn còn bỏ sót người nhỏ ở r015, người đứng sát nhau ở r026 và xe che nhau ở r028.

Giới hạn: cấu hình được chọn trên chính 24 ảnh thật dùng để so nhiều lượt nên 67,7 có thể lạc quan. Tập này chỉ có 21 person, sai vài vật đã đổi AP50 person đáng kể. Mỗi cấu hình mới chạy một seed, nên chênh lệch nhỏ giữa `thu2`, `thu3` và `thu4` chưa kết luận được. Chưa chạy `real_only` ở imgsz 640, nên chưa biết ảnh mô phỏng còn giúp bao nhiêu ở cỡ ảnh này.

Ghi chú dùng AI: Claude Code gợi ý cấu hình các lượt thử, đọc kết quả và soạn mục 2–4; theo học viên, giảng viên cho phép.
