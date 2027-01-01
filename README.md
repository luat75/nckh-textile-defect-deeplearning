# nckh-textile-defect-deeplearning# NCKH: Nhận diện & Định vị Tự động Lỗi Vải – Đường may bằng Học sâu nhẹ (Lightweight Deep Learning)

**Đề tài dự kiến:** Ứng dụng các kiến trúc Học sâu gọn nhẹ (Lightweight CNN / YOLO) kết hợp giải thích thị giác Grad-CAM trong phát hiện tự động lỗi bề mặt vải và đường may  
**Đơn vị:** Bộ môn Kỹ thuật Dệt May – Khoa Cơ khí, Trường ĐH Bách khoa – ĐHQG TP.HCM  
**Hình thức thực hiện:** Cá nhân chủ trì *(Mở rộng thêm 1–2 cộng sự Cơ điện tử / KHMT ở giai đoạn tích hợp phần cứng Camera nếu cần)*

## Chủ nhiệm đề tài
- **Nguyễn Hoàng Quang Luật (`@luat75`)** — MSSV: `2511614` | Lớp `CK25CDM1` (Ngành Công nghệ May – Khoa Cơ khí)
  - Phụ trách toàn bộ: Tổng quan tài liệu, chuẩn hóa bộ dữ liệu ảnh lỗi dệt may, huấn luyện mô hình Deep Learning trên Google Colab GPU, giải thích bản đồ nhiệt Grad-CAM và đóng gói Web Demo kiểm tra ảnh/webcam.
- **Vị trí mở rộng (Tùy chọn ở Giai đoạn 3–4):** Cộng sự hỗ trợ thiết kế khung gá camera + đèn LED chuẩn sáng thực nghiệm tại phòng lab Bộ môn.

---

## Lộ trình thực hiện cá nhân (12 tuần – Tối ưu 3–4 giờ/tuần cho 1 người)

### Giai đoạn 1: Tổng quan & Chuẩn bị Dữ liệu Ảnh (Tuần 1–3)
| Trạng thái | Tuần | Công việc | Đầu ra (Deliverable) |
| :---: | :---: | :--- | :--- |
| [ ] | 1 | Khởi tạo kho GitHub `nckh-textile-defect-deeplearning` và cấu trúc 5 thư mục chuẩn | Repo hoạt động |
| [ ] | 1–2 | Tổng hợp 5 bài báo quốc tế (2020–2025) về CNN / YOLO / Anomaly Detection trong kiểm tra lỗi vải & đường may | `literature/review_table.md` |
| [ ] | 2 | Thu thập & chuẩn hóa dữ liệu chuẩn công khai: **AITEX Fabric Image Database** (Kaggle) & **Stitch Defect Dataset** (Roboflow YOLO format) | `data/dataset_summary.md` + script tải dữ liệu tự động trên Colab |
| [ ] | 3 | Phân loại nhóm lỗi theo tiêu chuẩn kiểm hàng ngành may (4-point system / AQL: bỏ mũi, đứt chỉ, nhăn đường may, lỗi sợi/thủng vải) | Bảng chuẩn hóa lỗi kỹ thuật may |

### Giai đoạn 2: Tiền xử lý Ảnh & Huấn luyện Mạng Deep Learning (Tuần 4–7)
| Trạng thái | Tuần | Công việc | Đầu ra (Deliverable) |
| :---: | :---: | :--- | :--- |
| [ ] | 4 | Khám phá dữ liệu ảnh, cắt patch chuẩn hóa kích thước & chia Train/Val/Test độc lập **trước khi** tăng cường dữ liệu (*Data Augmentation*) | `notebooks/01_image_eda_and_split.ipynb` |
| [ ] | 5 | Nhánh 1 (Phân loại nhanh): Huấn luyện Transfer Learning so sánh **MobileNetV3-Small, EfficientNet-B0, ResNet-18** (Precision, Recall, F1-score) | `notebooks/02_cnn_classification.ipynb` |
| [ ] | 6–7 | Nhánh 2 (Khoanh vùng vị trí lỗi thời gian thực): Huấn luyện & so sánh **YOLOv8n vs YOLOv11n** (mAP@0.5, mAP@0.5:0.95, tốc độ xử lý FPS / độ trễ ms) | `notebooks/03_yolo_defect_detection.ipynb` |
| [ ] | 7 | Phân tích các ca nhận diện nhầm (*False Positive / False Negative* do vân vải dệt, bóng đổ hoặc chỉ cùng màu vải) | Mục phân tích lỗi trong `report/` |

### Giai đoạn 3: Giải thích Thị giác (Grad-CAM) & Web Demo Soi lỗi (Tuần 8–9)
| Trạng thái | Tuần | Công việc | Đầu ra (Deliverable) |
| :---: | :---: | :--- | :--- |
| [ ] | 8 | Trích xuất bản đồ nhiệt **Grad-CAM / Eigen-CAM** chứng minh mô hình tập trung đúng vào vết đứt chỉ/lỗi sợi thay vì nhiễu nền | `notebooks/04_gradcam_explainability.ipynb` |
| [ ] | 9 | Đóng gói ứng dụng Web Demo (Gradio / Streamlit): tải ảnh đường may lên hoặc bật Webcam để máy tự khoanh khung đỏ báo tên lỗi & độ tự tin (%) | Thư mục `app/` chạy trực quan |

### Giai đoạn 4: Kiểm chứng Mẫu thật & Báo cáo (Tuần 10–12)
| Trạng thái | Tuần | Công việc | Đầu ra (Deliverable) |
| :---: | :---: | :--- | :--- |
| [ ] | 10 | *(Mở rộng nếu có điều kiện)* Chụp thử nghiệm 50–100 mẫu đường may thực tế dưới ánh sáng đèn LED cố định để đánh giá khả năng khái quát (*Cross-fabric test*) | Tập ảnh kiểm chứng thực tế |
| [ ] | 11–12 | Hoàn thiện Báo cáo tổng kết NCKH, chuẩn hóa trích dẫn IEEE và thiết kế Slide/Video demo | Báo cáo + Slide bảo vệ |

---

## Công cụ sử dụng (100% Miễn phí)
- **Huấn luyện GPU:** Google Colab (NVIDIA T4 GPU)
- **Thư viện Học sâu:** `PyTorch`, `timm` / `torchvision`, `Ultralytics YOLO`, `pytorch-grad-cam`
- **Giao diện Demo:** `Gradio` / `Streamlit`
