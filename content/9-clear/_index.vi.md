---
title : "Kiểm tra hệ thống"
date : "`r Sys.Date()`"
weight : 8
chapter : false
pre : " <b> 8. </b> "
---

Trong bước này, bạn sẽ thiết lập các tài nguyên cần thiết trên AWS để tự động hóa quá trình quản lý vòng đời EC2 instance. Điều này bao gồm việc **kiểm tra hệ thống**.

1. Truy cập AWS Console và tìm kiếm Lambda.  
![Check](/images/8.check/1.png)

2. Ở góc trái, chọn "Function", sau đó click vào "FCJ_EC2ScheduleStopStart".  
![Check](/images/8.check/2.png)

3. Chọn tab Configuration và nhấn vào Edit.  
![Check](/images/8.check/3.png)

4. Đặt thời gian chờ (timeout) là 5 phút, sau đó nhấn nút Save.  
![Check](/images/8.check/4.png)

5. Cấu hình tương tự cho các hàm **FCJ_EC2InstanceRefresh** và **FCJ_EC2HibernateOnLowCPU**.  
![Check](/images/8.check/5.png)  
![Check](/images/8.check/6.png)

6. Bây giờ hãy test function **FCJ_EC2ScheduleStopStart**: chọn tab Test, kéo xuống nhập mã JSON: `{"hour": 18}` rồi nhấn nút Test.  
![Check](/images/8.check/7.png)  
![Check](/images/8.check/8.png)

7. Xem kết quả của bài test.  
![Check](/images/8.check/9.png)

8. Kiểm tra trạng thái trên EC2.  
![Check](/images/8.check/10.png)

9. Thử test lúc 8:00 sáng với mã JSON: `{"hour": 8}`  
![Check](/images/8.check/11.png)  
![Check](/images/8.check/12.png)  
![Check](/images/8.check/13.png)

10. Chuyển sang function **FCJ_EC2InstanceRefresh**. Đầu tiên, ta kết nối vào EC2 để giả lập trạng thái quá tải.  
![Check](/images/8.check/15.png)  
![Check](/images/8.check/16.png)

11. Chạy lệnh trong thư mục bạn lưu **Key Pair**.  
![Check](/images/8.check/17.png)

12. Dán lệnh đã copy vào.  
![Check](/images/8.check/18.png)

13. Chuyển sang tab Test của hàm **FCJ_EC2InstanceRefresh** và nhập chuỗi JSON: `{}`  
![Check](/images/8.check/20.png)  
![Check](/images/8.check/21.png)

14. Chuyển sang tab **Test** của hàm **FCJ_EC2HibernateOnLowCPU** và nhập chuỗi JSON sau:

```json
{
  "detail": {
    "instance-id": "i-0123456789abcdef0"
  }
}
```
{{% notice info %}}
Nhập Intance ID của bạn
{{% /notice %}}

![Check](/images/8.check/22.png)

{{% notice info %}}
Hiện tại không thể khởi tạo instance có tính năng hibernate.
{{% /notice %}}
