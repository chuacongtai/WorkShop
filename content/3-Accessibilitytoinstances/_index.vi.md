---
title: "Chuẩn bị DynamoDB"
date: "`r Sys.Date()`"
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong bước này, bạn sẽ thiết lập các tài nguyên AWS cần thiết để tự động hóa quản lý vòng đời phiên bản EC2. Điều này bao gồm việc tạo và cấu hình bảng DynamoDB để theo dõi trạng thái của các phiên bản.

Để tìm hiểu thêm về cách tạo EC2, VPC và các dịch vụ AWS khác, tham khảo:
  - [Giới thiệu về Amazon EC2](https://000060.awsstudygroup.com/vi/)

---

### Các bước thực hiện

1. Truy cập AWS Console và tìm kiếm **DynamoDB**.  
   ![DynamoDB](/images/3.connect/1.search.png)

2. Nhấp **Create table**.  
   ![DynamoDB](/images/3.connect/2.create.png)

3. Nhập tên bảng và khóa phân vùng (partition key).  
   ![DynamoDB](/images/3.connect/3.setup.png)

4. Cuộn xuống và nhấn **Create table**.  
   ![DynamoDB](/images/3.connect/4.create_table.png)

5. Chọn bảng bạn vừa tạo.  
   ![DynamoDB](/images/3.connect/5.clicktable.png)

6. Nhấn vào **Explore table items**.  
   ![DynamoDB](/images/3.connect/6.clickexploretable.png)

7. Nhấn **Create item**.  
   ![DynamoDB](/images/3.connect/7.createitem.png)

8. Thêm giá trị và thuộc tính để kiểm tra.  
   ![DynamoDB](/images/3.connect/8.addattribute.png)

9. Nhấn **Create item** để lưu lại.  
   ![DynamoDB](/images/3.connect/9.save.png)

---


