---
title: "Chuẩn bị EC2 và VPC"
date: "`r Sys.Date()`"
weight: 2
chapter: false
pre: " <b> 2</b> "
---

{{% notice info %}}
Trong bài lab này, vùng Singapore được sử dụng: ap-southeast-1  
{{% /notice %}}

Trong bước này, bạn sẽ thiết lập các tài nguyên AWS cần thiết để tự động hóa quản lý vòng đời phiên bản EC2. Điều này bao gồm việc tạo một VPC với EC2 công khai có hỗ trợ chế độ ngủ đông (hibernation).

<!-- Tổng quan kiến trúc sau khi hoàn thành bước này sẽ như sau:

![VPC](/images/arc-01.png) -->

Để tìm hiểu thêm về việc tạo EC2, VPC và các dịch vụ AWS khác, tham khảo:
  - [Giới thiệu về Amazon EC2](https://000004.awsstudygroup.com/en/)
  - [Làm việc với Amazon VPC](https://000003.awsstudygroup.com/en/)
  - [Hướng dẫn dành cho nhà phát triển AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
  - [Bắt đầu với Amazon DynamoDB](https://000060.awsstudygroup.com/vi/)

---

### Các bước thực hiện

1. Truy cập AWS Console và tìm kiếm **EC2**.  
   ![EC2](/images/2.prerequisite/SearchEC2.png)

2. Nhập tên và chọn AMI.  
   ![EC2](/images/2.prerequisite/CreateEC2.png)

3. Chọn loại phiên bản và tạo key pair.  
   ![EC2](/images/2.prerequisite/CreateEC22.png)

4. Tạo một key pair nếu bạn chưa có.  
   ![EC2](/images/2.prerequisite/CreateKeyPair.png)

5. Chọn VPC.  
   ![EC2](/images/2.prerequisite/SelectVPC.png)

6. Nhấp vào **Instance**.  
   ![EC2](/images/2.prerequisite/WaitEC2.png)

7. Nhấp vào **VPC ID**.  
   ![EC2](/images/2.prerequisite/ClickVPC.png)

8. Nhấp vào nhóm bảo mật (Security Group).  
   ![EC2](/images/2.prerequisite/ClickSG.png)

9. Chỉnh sửa các **Inbound Rules**.  
   ![EC2](/images/2.prerequisite/EditRule.png)

---

### Nội dung liên quan
  - [Tạo EC2](2.1-CreateEc2/)
  <!-- - [Tạo Public Subnet](2.1.2-createpublicsubnet/)
  - [Tạo Private Subnet](2.1.3-createprivatesubnet/)
  - [Tạo nhóm bảo mật](2.1.4-createsecgroup/)
  - [Tạo server Linux công khai](2.1.5-createec2linux/)
  - [Tạo server Windows riêng tư](2.1.6-createec2windows/) -->
