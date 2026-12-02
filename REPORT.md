# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603328
Link fork GitHub: https://github.com/leducthanh26012003/K5-L2-Lab-Day18-LeDucThanh-2A202603328-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): …

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Lệnh `labels` báo: tập test còn 96 car, 21 person (giữ nguyên 114, chỉnh 3, thêm 0, xóa 26); tập train còn 136 car, 13 person (giữ nguyên 144, chỉnh 1, thêm 4, xóa 32). Lab tự bỏ box có diện tích dưới 144 px².

Lỗi hay gặp nhất của nhãn gán sẵn là nhận nắp capo của xe gắn camera thành `car`, có khi 2–3 box chồng nhau trong một ảnh (r047.jpg, r050.jpg, r053.jpg). Lỗi thứ hai là gán người đang đi xe đạp thành `person` (r011.jpg, r031.jpg, r034.jpg); các box này đã xóa. Ở r031.jpg, biển hiệu bên phải bị gán thành vật và cũng đã xóa.

Trường hợp khó quyết định: xe chỉ lộ một phần ở mép ảnh (r014.jpg) hoặc sau bụi cây (r062.jpg).

Ghi chú dùng AI: Claude Code được dùng để soát lại ảnh, sửa hai nhãn (r019.jpg, r058.jpg) theo yêu cầu và soạn mục này; theo học viên, giảng viên cho phép.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): …

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | … | … | … | … |
| synth_only | … | … | … | … |

…

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

…

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

…
