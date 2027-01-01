# Đặc tả Dữ liệu Ảnh & Chuẩn hóa Nhãn Lỗi theo Nghiệp vụ Dệt May

## 1. Nguồn dữ liệu thực nghiệm
1. **Nhánh Lỗi bề mặt vải — AITEX Fabric Image Database (Kaggle / AFID):**
   - Quy mô: 245 ảnh dải vải độ phân giải cao (`4096 × 256` px) gồm 140 ảnh đạt chuẩn và 105 ảnh chứa 12 nhóm lỗi dệt kèm mặt nạ tọa độ lỗi (`*_mask.png`).
   - Tiền xử lý: Cắt cửa sổ trượt (*sliding window patches* `224 × 224` px) và chia Train / Val / Test theo từng dải vải gốc **trước khi** Augmentation để chống rò rỉ ảnh lân cận.
2. **Nhánh Lỗi đường may — Stitch / Sewing Defect Dataset (Roboflow YOLO Format):**
   - Tập trung 4 nhóm trạng thái cốt lõi tại bàn kiểm KCS cuối chuyền:
     - `normal_stitch`: Đường may đạt chuẩn (bước mũi đều, độ căng chỉ cân bằng).
     - `skipped_stitch`: Lỗi **bỏ mũi** (móc/ổ chao không bắt được vòng chỉ kim).
     - `broken_loose_thread`: Lỗi **đứt chỉ / sùi rối chỉ** (sai sức căng chỉ trên–dưới hoặc kim cùn).
     - `seam_puckering_stain`: Lỗi **nhăn đường may / vết bẩn dầu máy**.

## 2. Liên hệ quy chuẩn Kiểm soát Chất lượng (QC) ngành May
- **Kiểm vải đầu vào (Hệ thống 4 điểm – ASTM D5430):** Điểm phạt tính theo chiều dài vết lỗi được định vị từ khung dự đoán (*bounding box*) của YOLO.
- **Kiểm thành phẩm trên chuyền (AQL – ISO 2859-1):** Phân biệt nhóm lỗi nặng (*Major defect* như đứt chỉ, bỏ mũi gây bung đường may) cần ưu tiên **Recall cao** để hạn chế tối đa bỏ lọt hàng lỗi.
