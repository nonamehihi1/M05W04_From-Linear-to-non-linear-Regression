Khi mô hình trở lên phức tạp hơn, nguy cơ bị overfitting cũng tăng lên, để khắc phục điều này, các kỹ thuật điều chuẩn như Ridge Regression(L2)
và Lasso Regression(L1)

1. Mô hình Ridge Regression (L2): 
Hàm mất mát của Ridge Regression được viết như sau:
<img width="242" height="56" alt="image" src="https://github.com/user-attachments/assets/2c8acbe5-5c44-4591-a147-c2f5b83d3614" />

2. Mô hình Lasso Regression (L1):
Hàm mất mát mô tả như sau: 
<img width="267" height="66" alt="image" src="https://github.com/user-attachments/assets/71967a54-20b2-4be8-8cc4-33cbfceb3400" />


Sự khác nhau giữa Lasso và Ridge là Ridge sử dụng giá trị tuyệt đối của trọng số, nhờ vậy, mô hình có đặc tính đặc biệt là có thể sử dụng
một số hệ số về đúng 0, tức là loại bỏ hoàn toàn các đặc trưng ít quan trọng

XÂY DỰNG MÔ HÌNH HỒI QUY NÂNG CAO CHO BÀI TOÁN DỰ ĐOÁN GIÁ NHÀ:
- Mục tiêu là ước lượng chính xác giá bán (SalePrice) bằng cách áp dụng các kỹ thuật hồi quy nâng cao, bao gồm: Polynomial Regression, L2, L1
