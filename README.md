# MAI391_Topic5_HR_Report
Project 5 
# MAI391 Topic 5 – Employee Attrition Analysis

## 1. Giới thiệu dự án

Dự án này phân tích tình trạng **nhân viên nghỉ việc – Employee Attrition** bằng bộ dữ liệu **IBM HR Analytics Employee Attrition & Performance**.

Mục tiêu của dự án:

* Xác định các yếu tố liên quan đến khả năng nhân viên nghỉ việc.
* Xây dựng và so sánh Logistic Regression với Decision Tree.
* Đánh giá mô hình bằng các chỉ số phù hợp với dữ liệu mất cân bằng.
* Sử dụng SHAP để giải thích đóng góp của các đặc trưng.
* Đưa ra các đề xuất hỗ trợ bộ phận HR.

> Kết quả mô hình chỉ thể hiện mối liên hệ và khả năng dự đoán, không chứng minh quan hệ nhân quả. Mô hình không nên được dùng để tự động sa thải, xử phạt hoặc hạn chế cơ hội của nhân viên.

---

## 2. Research Questions

### RQ1 – Descriptive

**Which demographic, compensation, job-related, work-pattern, tenure, and satisfaction factors are most strongly associated with employee attrition?**

Những yếu tố về nhân khẩu học, thu nhập, công việc, hình thức làm việc, thâm niên và sự hài lòng nào có mối liên hệ mạnh nhất với tình trạng nhân viên nghỉ việc?

### RQ2 – Predictive

**Which model, Logistic Regression or Decision Tree, predicts attrition more effectively under class imbalance, and what is the performance–interpretability trade-off?**

Giữa Logistic Regression và Decision Tree, mô hình nào dự đoán nhân viên nghỉ việc hiệu quả hơn khi dữ liệu mất cân bằng, và sự đánh đổi giữa hiệu suất với khả năng giải thích là gì?

### RQ3 – Explanatory

**How do SHAP values explain the direction and contribution of key features, and what actionable HR recommendations can be developed from these explanations?**

SHAP giải thích hướng tác động và mức độ đóng góp của các đặc trưng quan trọng như thế nào, và có thể xây dựng những đề xuất nhân sự nào từ kết quả này?

---

## 3. Dataset sử dụng

* **Tên dataset:** IBM HR Analytics Employee Attrition & Performance
* **Tên file:** `WA_Fn-UseC_-HR-Employee-Attrition.csv`
* **Số lượng bản ghi:** 1,470 nhân viên
* **Số lượng biến:** 35 biến
* **Biến mục tiêu:** `Attrition`

  * `Yes`: Nhân viên nghỉ việc
  * `No`: Nhân viên tiếp tục làm việc
* **Tỷ lệ nhân viên nghỉ việc:** Khoảng 16.1%
* **Loại bài toán:** Binary Classification
* **Đặc điểm:** Dữ liệu bị mất cân bằng lớp.

Dataset bao gồm các nhóm biến:

* Nhân khẩu học: tuổi, giới tính, tình trạng hôn nhân.
* Công việc: phòng ban, vị trí, cấp bậc và số năm làm việc.
* Thu nhập và phúc lợi: thu nhập hàng tháng và quyền chọn cổ phiếu.
* Điều kiện làm việc: làm thêm giờ, công tác và khoảng cách từ nhà.
* Sự hài lòng: môi trường, công việc và mối quan hệ.
* Kinh nghiệm và thâm niên: tổng số năm làm việc, số năm tại công ty và số năm giữ vai trò hiện tại.

## 4. Phương pháp phân tích

Quy trình chính của dự án:

1. Kiểm tra kích thước và cấu trúc dữ liệu.
2. Kiểm tra giá trị thiếu và dữ liệu trùng lặp.
3. Mã hóa biến mục tiêu `Attrition`.
4. Phân tích tình trạng mất cân bằng lớp.
5. Thực hiện thống kê mô tả và trực quan hóa.
6. Phân tích biến số bằng Point-Biserial Correlation.
7. Phân tích biến phân loại bằng Chi-square và Cramer's V.
8. Xây dựng Majority Baseline.
9. Huấn luyện Logistic Regression.
10. Huấn luyện Decision Tree.
11. Tối ưu mô hình bằng GridSearchCV.
12. Đánh giá bằng Accuracy, Precision, Recall, F1-score, ROC-AUC và PR-AUC.
13. Giải thích Logistic Regression bằng coefficients và Odds Ratio.
14. Giải thích Decision Tree bằng cấu trúc cây và SHAP.
15. Chuyển kết quả thành các đề xuất cho HR.

---

## 5. Kết quả chính

### 5.1 Kết quả phân tích dữ liệu

* Tỷ lệ nhân viên nghỉ việc trong dataset là khoảng **16.1%**.
* Do dữ liệu mất cân bằng, Accuracy không được sử dụng như chỉ số đánh giá duy nhất.
* **Overtime** là một trong những tín hiệu mạnh nhất:

  * Nhân viên làm thêm giờ có tỷ lệ nghỉ việc khoảng **30.5%**.
  * Nhân viên không làm thêm giờ có tỷ lệ nghỉ việc khoảng **10.4%**.
* Một số vị trí như **Sales Representative** và **Laboratory Technician** có tỷ lệ nghỉ việc tương đối cao.
* Nhân viên trẻ hơn, có thu nhập thấp hơn, cấp bậc thấp hơn, ít kinh nghiệm hơn và thâm niên ngắn hơn thường có tỷ lệ nghỉ việc cao hơn.

Các yếu tố quan trọng được phát hiện:

* Overtime
* Total Working Years
* Years in Current Role
* Monthly Income
* Age
* Years with Current Manager
* Environment Satisfaction
* Stock Option Level
* Number of Companies Worked
* Business Travel

### 5.2 Kết quả mô hình

Kết quả tham chiếu với `random_state=42`, Train/Test Split 80:20 và 5-fold cross-validation:

| Model               | Accuracy | Precision | Recall | F1-score | ROC-AUC | PR-AUC |
| ------------------- | -------: | --------: | -----: | -------: | ------: | -----: |
| Logistic Regression |    0.742 |     0.341 |  0.660 |    0.449 |   0.792 |  0.581 |
| Decision Tree       |    0.745 |     0.341 |  0.638 |    0.444 |   0.708 |  0.331 |

### 5.3 Mô hình được lựa chọn

**Logistic Regression** được lựa chọn vì:

* Recall cao hơn Decision Tree.
* F1-score cao hơn.
* ROC-AUC và PR-AUC tốt hơn.
* Có khả năng giải thích bằng coefficients và Odds Ratio.
* Phù hợp với yêu cầu hỗ trợ quyết định HR minh bạch.

Decision Tree có Accuracy cao hơn một lượng rất nhỏ, nhưng khả năng phát hiện lớp nhân viên nghỉ việc và khả năng xếp hạng rủi ro thấp hơn Logistic Regression.

### 5.4 Kết quả SHAP

SHAP cho thấy các đặc trưng có ảnh hưởng đáng chú ý:

* Overtime
* Total Working Years
* Number of Companies Worked
* Environment Satisfaction
* Age
* Stock Option Level
* Monthly Income

SHAP được sử dụng để giải thích hành vi của mô hình ở mức tổng thể và từng quan sát. Giá trị SHAP không phải bằng chứng về quan hệ nhân quả.

### 5.5 Đề xuất cho HR

Doanh nghiệp có thể:

* Kiểm tra khối lượng công việc và chính sách làm thêm giờ.
* Xây dựng lộ trình nghề nghiệp cho các vị trí có tỷ lệ nghỉ việc cao.
* Tăng cường hỗ trợ nhân viên mới và nhân viên có thâm niên ngắn.
* Theo dõi sự hài lòng về công việc và môi trường làm việc.
* Xem xét tính cạnh tranh và công bằng của thu nhập, phúc lợi.
* Đánh giá ảnh hưởng của công tác thường xuyên đến cân bằng công việc và cuộc sống.
* Sử dụng mô hình như công cụ cảnh báo sớm, không dùng để tự động đưa ra quyết định bất lợi đối với nhân viên.
---

## 6. Hạn chế

* Dataset là dữ liệu công khai và mang tính mô phỏng.
* Dataset chỉ có 1,470 nhân viên.
* Số trường hợp nghỉ việc tương đối nhỏ.
* Không phân biệt nghỉ việc tự nguyện và không tự nguyện.
* Dữ liệu không theo dõi nhân viên qua nhiều thời điểm.
* Các kết quả thể hiện mối liên hệ dự đoán, không phải tác động nhân quả.
* Mô hình cần được kiểm tra fairness, calibration và model drift trước khi triển khai thực tế.

