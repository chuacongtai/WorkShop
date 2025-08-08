---
title: "Tạo IAM Role"
date: "`r Sys.Date()`"
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

Trong bước này, bạn sẽ thiết lập các tài nguyên cần thiết của AWS để tự động hóa quá trình quản lý vòng đời của EC2 instance. Điều này bao gồm việc tạo và cấu hình các role cho các dịch vụ như Lambda, v.v.

Để tìm hiểu thêm về cách tạo IAM, tham khảo:
- [Giới thiệu về IAM](https://000048.awsstudygroup.com/vi/)

---

### Các bước thực hiện:

1. Vào AWS Console và tìm kiếm **DynamoDB**.  
   ![IAM](/images/4.s3/1.search.png)

2. Nhấp vào **Roles**.  
   ![IAM](/images/4.s3/2.clickrole.png)

3. Nhấp vào **Create role**.  
   ![IAM](/images/4.s3/3.clickcreaterole.png)

4. Chọn loại **Trusted entity**.  
   ![IAM](/images/4.s3/4.setuprole1.png)

5. Thêm quyền **DynamoDB full access**.  
   ![IAM](/images/4.s3/5.setuprole2.png)

6. Thêm quyền **EC2 full access**.  
   ![IAM](/images/4.s3/6.setuprole3.png)

7. Thêm quyền **SNS full access**, sau đó nhấn **Next**.  
   ![IAM](/images/4.s3/7.setuprole4.png)

8. Thêm quyền **CloudWatch full access**.  
   ![IAM](/images/4.s3/8.setuprole5.png)

9. Nhập tên cho role.  
   ![IAM](/images/4.s3/9.setuprole6.png)

10. Cuộn xuống và nhấp **Create role** để tạo.  
    ![IAM](/images/4.s3/10.setuprole7.png)

11. Chọn role bạn vừa tạo.  
    ![IAM](/images/4.s3/11.setuprole8.png)

12. Nhấp vào **Create policy**.  
    ![IAM](/images/4.s3/12.setuprole9.png)

13. Sao chép **Account ID** của bạn.  
    ![IAM](/images/4.s3/13.setuprole10.png)

14. Chọn tab **JSON**.  
    ![IAM](/images/4.s3/14.setuprole11.png)

15. Dán đoạn mã JSON dưới đây rồi nhấn **Next**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "events:PutEvents",
      "Resource": "arn:aws:events:ap-southeast-1:YourAccountID:event-bus/default"
    }
  ]
}
```

![IAM](/images/4.s3/15.setuprole12.png)

{{% notice note %}}
Hãy thay YourAccountID bằng ID tài khoản của bạn và kiểm tra đúng Region.
![IAM](/images/4.s3/16.setuprole13.png)
{{% /notice %}}

16. Nhập tên cho policy và nhấn Create policy.
![IAM](/images/4.s3/17.setuprole14.png)
17. Kiểm tra lại các quyền bạn đã cấp.
![IAM](/images/4.s3/18.setuprole15.png)