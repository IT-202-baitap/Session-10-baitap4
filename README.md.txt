 Pharmacy Inventory Optimization Report

 1. Vấn đề hệ thống
Kho dược có hơn 2 triệu bản ghi khiến truy vấn tìm thuốc rất chậm.

 2. Giải pháp
Triển khai:
 Single Index
 Composite Index
 Full-text Search

 3. Kết quả

 Không Index
 Full Table Scan
 Hiệu năng thấp

 Single Index
 Có cải thiện
 Chưa tối ưu hoàn toàn

 Composite Index
 Tốc độ nhanh nhất
 Giảm số dòng cần quét rất mạnh

 4. Vấn đề LIKE '%keyword%'
Index B-Tree bị vô hiệu hóa do wildcard ở đầu chuỗi.

 5. Giải pháp
 Dùng LIKE 'keyword%'
 Hoặc FULLTEXT INDEX

 6. Kết luận
Composite Index là giải pháp tối ưu cho truy vấn đa điều kiện trong hệ thống kho dược quy mô lớn.