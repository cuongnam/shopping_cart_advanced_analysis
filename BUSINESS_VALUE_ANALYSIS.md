Chủ đề 3: Đánh giá Luật kết hợp theo Lift, Trọng số và Giá trị kinh doanh

📌 Tóm Tắt Phân Tích
    Notebook này thực hiện đánh giá lại các luật kết hợp đã tìm được từ thuật toán Apriori, nhưng không chỉ dừng lại ở các chỉ số toán học (support, lift). Chúng ta đưa yếu tố Giá trị kinh tế (UnitPrice) vào để xác định những luật thực sự mang lại lợi nhuận cho doanh nghiệp.

📊 Dữ liệu sử dụng
    Tập luật gốc: Các luật kết hợp từ rules_apriori.csv.

    Trọng số (Weight): Được tính dựa trên đơn giá trung bình của sản phẩm trong hệ thống.

    Chỉ số mới: Weighted Support = Support × Average_UnitPrice.
    
🚀 1. Bảng Xếp Hạng Luật (Rankings)
    Chúng ta so sánh hai cách xếp hạng để thấy sự khác biệt giữa "Độ phổ biến" và "Giá trị thực tế":
    
2. Phân Nhóm Luật theo Giá Trị Kinh Doanh
    Dựa trên thực nghiệm, các luật được chia thành 3 nhóm chiến lược:

Nhóm 1: Luật "Chủ Lực" (High Support, High Lift, High Value)
Đặc điểm: Tần suất xuất hiện cao và giá trị đơn hàng cũng rất tốt.

    Ý nghĩa: Đây là "xương sống" của doanh thu cửa hàng.
    
    Số lượng tìm thấy: 2 luật.

Nhóm 2: Luật "Đất Tiền" (Low Support, High Weighted Support)
Đặc điểm: Khách hàng ít mua hơn, nhưng hễ mua là đơn giá rất cao (Luật cao cấp).

    Ý nghĩa: Các mặt hàng mang lại biên lợi nhuận lớn dù doanh số không cao.
    
    Số lượng tìm thấy: 9 luật.

Nhóm 3: Luật "Bổ Trợ" (High Confidence, Low Lift/Value)
Đặc điểm: Khách mua theo thói quen ngẫu nhiên hoặc các món đồ giá trị thấp (vd: mua thiệp kèm quà).

    Ý nghĩa: Chỉ dùng để duy trì dịch vụ, không nên tổn chi phí marketing.

## 🚀 Cách Tiếp Cận (Methodology)

### 1. Tính toán Trọng số (Weighting)
- Sử dụng đơn giá trung bình (`UnitPrice`) của từng sản phẩm từ file `cleaned_uk_data.csv`.
- Gán trọng số cho từng luật dựa trên giá trị của các mặt hàng cấu thành.

### 2. Chỉ số Weighted Support
- Tính toán độ phổ biến có trọng số để dịch chuyển thứ hạng các luật từ "phổ biến đơn thuần" sang "có giá trị cao".

---

## 🎯 1. Phân Nhóm Luật Chiến Lược

Dựa trên thực nghiệm, các luật được phân loại vào 3 nhóm để đưa ra quyết định Marketing:

| Nhóm Luật | Đặc điểm | Chiến lược Marketing |
|:---|:---|:---|
| **Nhóm 1: Chủ Lực** | Support Cao, Giá trị Cao | Tập trung cho khách hàng đại trà, đặt vị trí trung tâm website. |
| **Nhóm 2: Đắt Tiền** | Support Thấp, Giá trị Cao | Nhắm mục tiêu khách hàng VIP, tư vấn cá nhân hóa (Premium). |
| **Nhóm 3: Bổ Trợ** | Lift thấp, Giá trị Thấp | Tối ưu vận hành kho bãi, không tốn chi phí quảng cáo. |



---

## 💡 2. Đề Xuất Chiến Lược Marketing

### 🛒 Tăng quy mô giỏ hàng (Nhóm 1)
- Thiết kế các bộ **Combo tiết kiệm** dựa trên các luật có Support cao để tăng số lượng món đồ trên mỗi hóa đơn.
- Sử dụng thuật toán gợi ý "Sản phẩm thường mua cùng" (Frequently Bought Together) tại trang thanh toán.

### 💎 Tăng biên lợi nhuận (Nhóm 2)
- Thực hiện chiến dịch **Up-selling**: Gợi ý các sản phẩm cao cấp thuộc Nhóm 2 khi khách hàng đang xem các sản phẩm tương tự ở phân khúc thấp hơn.

---

## ✅ Checklist Hoàn Thành

- [x] Đọc dữ liệu từ `cleaned_uk_data.csv` và `rules_apriori.csv`.
- [x] Xây dựng hàm tính toán `Weighted Support`.
- [x] Thực hiện phân loại luật thành 3 nhóm kinh doanh.
- [x] Trực quan hóa kết quả bằng biểu đồ phân tán (Scatter Plot).
- [x] Đưa ra nhận xét và chiến lược Marketing thực tế.

---

## 🎯 Tham Khảo
1. **Weighted Association Rule Mining** - Các phương pháp gán trọng số trong khai phá dữ liệu.
2. **Business Intelligence in Retail** - Ứng dụng phân tích giỏ hàng trong kinh doanh bán lẻ.