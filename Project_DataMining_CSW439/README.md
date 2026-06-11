# Olist Early Warning System - Data Mining & Machine Learning Project

## Mục tiêu
Xây dựng mô hình phân loại nhị phân dự đoán đơn hàng sẽ nhận review Positive hay Negative tại thời điểm đơn hàng vừa được giao.

## Target Variable
- Negative (Class 0) = review_score 1, 2, 3
- Positive (Class 1) = review_score 4, 5

## Dữ liệu
- Nguồn: Brazilian E-commerce Public Dataset by Olist
- Số dòng sau xử lý: 95,824
- Features: 29 (vận hành, sản phẩm, thanh toán, khách hàng)
- Tỷ lệ Positive: ~79% | Negative: ~21%

## Models đã dùng
1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Extra Trees
5. Gradient Boosting (nâng cao)
6. XGBoost (nâng cao, nếu cài đặt)
7. Random Forest + SMOTE (nâng cao, nếu cài đặt)

## Cấu trúc folder
- `Olist_Early_Warning_System.ipynb`: notebook chính (EDA, Feature Engineering, Modeling, Evaluation)
- `Olist_Project_Report_Slides.pptx`: slides báo cáo
- `input/brazilian-ecommerce/`: dữ liệu gốc (CSV)
- `processed_model_dataset.csv`: dữ liệu sau feature engineering (tạo khi chạy notebook)
- `model_comparison.csv`: bảng so sánh tất cả models (tạo khi chạy notebook)
- `classification_reports.json`: classification report & confusion matrix (tạo khi chạy notebook)
- `feature_importance_random_forest.csv`: top feature importance (tạo khi chạy notebook)
- `figures/`: biểu đồ EDA, confusion matrix, ROC curve, feature importance (tạo khi chạy notebook)

## Hướng dẫn chạy
1. Cài thư viện: `pip install pandas numpy matplotlib seaborn scikit-learn xgboost imbalanced-learn`
2. Mở `Olist_Early_Warning_System.ipynb` trong Jupyter Notebook
3. Run All Cells
4. Các file output và figures sẽ được tạo tự động

## Lưu ý
Trước khi nộp, nhóm cần thay phần tên thành viên và % đóng góp thật ở cuối notebook/slides.
