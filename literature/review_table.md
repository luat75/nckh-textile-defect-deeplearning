# Tổng hợp Tài liệu: Học sâu (Deep Learning) Nhận diện Lỗi Vải & Đường may

## 1. Bảng đối chiếu 5 nghiên cứu quốc tế tiêu biểu (2019–2025)

| STT | Tác giả & Năm | Nguồn / DOI | Đối tượng & Bộ dữ liệu | Kiến trúc Deep Learning | Đóng góp & Hạn chế |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | Silvestre-Blanes et al. (2019) | *AUTEX Research Journal*, 19(4), 363–369 | Công bố bộ dữ liệu chuẩn **AITEX (AFID)**: 245 ảnh dải vải (`4096×256`), 7 cấu trúc dệt, 12 loại lỗi kèm mặt nạ pixel (`mask`) | Bộ dữ liệu chuẩn (Benchmark) | Nguồn dữ liệu nền tảng chuẩn hóa cho bài toán phân loại và phân vùng lỗi vải công nghiệp |
| 2 | Seçkin (2021) | *Alexandria Engineering Journal*<br>`10.1016/j.aej.2021.08.017` | Phát hiện & phân loại lỗi vải trên bộ **AITEX** | Trích xuất đặc trưng kết hợp mạng nhẹ **SqueezeNet** | Chứng minh kiến trúc CNN gọn nhẹ có thể đạt độ chính xác cao mà không cần mạng quá nặng |
| 3 | Nasim et al. (2024) | *Information* (MDPI – Open Access)<br>`10.3390/info15080476` | Phát hiện lỗi vải trong môi trường sản xuất thực tế (gồm **AITEX**) | **YOLOv8** & các kiến trúc Object Detection hiện đại | Đánh giá khả năng triển khai thực tế; tuy nhiên chưa kết hợp sâu giải thích thị giác (Grad-CAM) cho lỗi mũi may nhỏ |
| 4 | Xu, Bao, & Tian (2024) | *J. Measurements in Engineering*, 12(4), 706–721<br>`10.21595/jme.2024.24283` | Phát hiện **lỗi đường may trang phục** (đứt chỉ, mũi may không đều, mục tiêu kích thước nhỏ) | **Improved YOLOv8** (tích hợp cơ chế chú ý Coordinate Attention & Focal Loss) | Tối ưu tốt cho vết lỗi đường may nhỏ; cần đánh giá thêm tốc độ suy luận trên thiết bị cấu hình thấp tại xưởng |
| 5 | Jung et al. (2025) | *J. Computational Design and Engineering*, 12(4), 140–154<br>`10.1093/jcde/qwaf037` | Xây dựng tập dữ liệu **StitchingNet** (>14.500 ảnh mũi may) cho kiểm tra chất lượng đường may | Deep Transfer Learning (CNNs & Vision Transformers) | Khẳng định hiệu quả của học chuyển giao (Transfer Learning) trên ảnh đường may; hướng mở là mô hình nhẹ + giao diện kiểm tra trực tiếp |

## 2. Định hướng đóng góp của đề tài
1. **Ưu tiên kiến trúc Học sâu gọn nhẹ (*Lightweight DL*):** Đối chiếu **MobileNetV3-Small / EfficientNet-B0** và **YOLOv8n / YOLOv11n** để đảm bảo tốc độ xử lý thời gian thực trên máy tính phổ thông tại chuyền KCS/QC.
2. **Minh bạch hóa quyết định bằng Grad-CAM:** Trực quan hóa vùng nhiệt chứng minh mạng CNN tập trung đúng vào sợi chỉ đứt / mũi bỏ thay vì học nhầm kết cấu vân vải nền.
3. **Gắn với tiêu chuẩn kiểm hàng Dệt May:** Ánh xạ nhãn lỗi AI sang quy chuẩn kiểm vải **4-Point System (ASTM D5430)** và kiểm lỗi đường may **AQL**.
