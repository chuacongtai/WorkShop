---
title : "Quản lý vòng đời nâng cao cho EC2 Instance"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
---

# Quản lý vòng đời nâng cao cho EC2 Instance

### Tổng quan
Trong bài lab này, bạn sẽ học các kỹ thuật nâng cao để quản lý vòng đời của các phiên bản Amazon EC2 bằng cách sử dụng AWS Lambda, Amazon CloudWatch, Amazon EventBridge và Amazon DynamoDB. Bài lab hướng dẫn cách tự động hóa hoạt động của EC2, bao gồm lập lịch dừng/khởi động, đưa instance vào trạng thái ngủ đông (hibernate) khi sử dụng CPU thấp, và làm mới AMI cho các instance có mức sử dụng CPU cao hoặc AMI đã lỗi thời. Bạn sẽ thực hành tạo và quản lý các quy trình tự động hóa này để tối ưu hóa chi phí và hiệu suất.

![ConnectPrivate](/images/Network_Design.png) 

### Nội dung
 1. [Giới thiệu](1-introduce/)
 2. [Chuẩn bị EC2 và VPC](2-prerequiste/)
 3. [Chuẩn bị DynamoDB](3-accessibilitytoinstances/)
 4. [Tạo IAM roles](4-s3log/)
 5. [Chuẩn bị Lambda](5-prepairinglambda/)
 6. [Chuẩn bị EventBridge](6-prepairingevenbridge/)
 7. [Chuẩn bị CloudWatch](7-cloudwatch/)
 8. [Kiểm tra hệ thống](8-check/)
