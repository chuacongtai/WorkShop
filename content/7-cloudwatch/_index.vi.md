---
title : "Cấu hình CloudWatch"
date : "`r Sys.Date()`"
weight : 7
chapter : false
pre : " <b> 7. </b> "
---

Trong bước này, bạn sẽ thiết lập các tài nguyên AWS cần thiết để tự động hóa quản lý vòng đời EC2 instance. Bao gồm việc tạo và cấu hình CloudWatch.

Để tìm hiểu thêm về cách tạo CloudWatch, tham khảo:
  - [Giới thiệu về CloudWatch](https://000008.awsstudygroup.com/vi/)

1. Truy cập AWS Console và tìm kiếm "CloudWatch".
![CloudWatch](/images/7.cloudwatch/1.png)

2. Ở góc trái, chọn **Dashboard** và nhấn **Create dashboard**.
![CloudWatch](/images/7.cloudwatch/2.png)

3. Điền thông tin và nhấn nút **Create**\
Tên dashboard: `FCJ_EC2MonitoringDashboard`
![CloudWatch](/images/7.cloudwatch/3.png)

4. Chọn biểu đồ dạng đường (line graph), sau đó nhấn **Next**
![CloudWatch](/images/7.cloudwatch/4.png)

5. Chọn **EC2**, tiếp tục chọn **Per-instance Metrics**, sau đó chọn các chỉ số: `CPUUtilization`, `EBSWriteOps`, `EBSReadOps`, `NetworkIn`, `NetworkOut` và nhấn **Create widget**
![CloudWatch](/images/7.cloudwatch/5.png)
![CloudWatch](/images/7.cloudwatch/6.png)
![CloudWatch](/images/7.cloudwatch/7.png)

6. Kiểm tra biểu đồ, sau đó nhấn **Save**
![CloudWatch](/images/7.cloudwatch/8.png)

7. Quay lại trang chính của CloudWatch, chọn **All alarms**, rồi nhấn **Create alarms**
![CloudWatch](/images/7.cloudwatch/9.png)

8. Nhấn **Select metric**, chọn **EC2**, tiếp tục chọn **Per-instance Metrics**, sau đó chọn `StatusCheckFailed_Instance` rồi nhấn **Select metric**
![CloudWatch](/images/7.cloudwatch/10.png)
![CloudWatch](/images/7.cloudwatch/5.png)
![CloudWatch](/images/7.cloudwatch/6.png)
![CloudWatch](/images/7.cloudwatch/11.png)

9. Đặt tên metric là `FCJ_StatusCheckFailed_Instance`, xác minh instance đúng. Thiết lập alarm kiểm tra mỗi 1 phút, sau đó nhấn **Next**\
Metric name: `FCJ_StatusCheckFailed_Instance`
![CloudWatch](/images/7.cloudwatch/12.png)

10. Chọn **Create new topic**, nhập địa chỉ email của bạn. Sau đó nhấn **Create topic**, kéo xuống và nhấn **Next**\
Tên topic: `FCJ_CloudWatch_Alarms_Topic`
![CloudWatch](/images/7.cloudwatch/13.png)

11. Điền tên alarm, nhấn **Next** và kéo xuống nhấn **Create alarm**\
Alarm name: `FCJ_EC2InstanceFailureAlarm`
![CloudWatch](/images/7.cloudwatch/14.png)
![CloudWatch](/images/7.cloudwatch/15.png)

12. Kiểm tra email bạn đã nhập trước đó và nhấn nút **Confirm**.
![CloudWatch](/images/7.cloudwatch/16.png)
