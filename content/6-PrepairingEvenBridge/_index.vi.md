---
title : "Thiết lập EventBridge"
date : "`r Sys.Date()`"
weight : 6
chapter : false
pre : " <b> 6. </b> "
---

Trong bước này, bạn sẽ thiết lập các tài nguyên AWS cần thiết để tự động hóa quản lý vòng đời của EC2 instance.  
Việc này bao gồm tạo và cấu hình EventBridge.

Để tìm hiểu thêm về cách tạo EventBridge, tham khảo:  
  - [Giới thiệu về EventBridge](https://docs.aws.amazon.com/eventbridge/)

1. Truy cập AWS Console và tìm kiếm **EventBridge**.  
![EventBridge](/images/6.clean/1.search.png)

2. Ở góc trái, chọn **Schedules** và nhấn **Create schedule**.  
![EventBridge](/images/6.clean/2.setup1.png)

3. Nhập thông tin:  
Tên lịch: `FCJ_EC2HibernateOnLowCPUSchedule`  
![EventBridge](/images/6.clean/3.setup2.png)

4. Cuộn xuống để tiếp tục cấu hình rồi nhấn nút **Next**.  
![EventBridge](/images/6.clean/4.setup3.png)

5. Chọn mục tiêu, sau đó cuộn xuống và nhấn nút **Next**.  
![EventBridge](/images/6.clean/5.setup4.png)  
![EventBridge](/images/6.clean/6.setup5.png)

6. Nhập tên role: `FCJ_EventBridge_Role_EC2HibernateOnLowCPUSchedule` rồi nhấn **Next**.  
![EventBridge](/images/6.clean/7.setup6.png)

7. Kiểm tra lại và nhấn **Create Schedule**.  
![EventBridge](/images/6.clean/8.setup7.png)

8. Tương tự, tạo thêm ba lịch nữa:  
Tên lịch: `FCJ_EC2InstanceRefreshSchedule`  
![EventBridge](/images/6.clean/10.setup9.png)  
![EventBridge](/images/6.clean/11.setup10.png)  
![EventBridge](/images/6.clean/12.setup11.png)  
![EventBridge](/images/6.clean/13.setup12.png)  
Tên role: `FCJ_EventBridgeRole_EC2InstanceRefreshSchedule`  
![EventBridge](/images/6.clean/14.setup13.png)  
![EventBridge](/images/6.clean/15.setup14.png)

9. Tiếp tục tạo lịch **Start schedule**:  
Tên lịch: `FCJ_EC2StartSchedule`  
![EventBridge](/images/6.clean/16.setup15.png)  
![EventBridge](/images/6.clean/17.setup16.png)  
![EventBridge](/images/6.clean/18.setup17.png)  
![EventBridge](/images/6.clean/13.setup12.png)  
Tên role: `FCJ_EventBridgeRole_EC2StartSchedule`  
![EventBridge](/images/6.clean/19.setup18.png)  
![EventBridge](/images/6.clean/20.setup19.png)

10. Tương tự như lịch Start, tạo lịch **Stop schedule**:  
Tên lịch: `FCJ_EC2StopSchedule`  
![EventBridge](/images/6.clean/21.setup20.png)  
![EventBridge](/images/6.clean/22.setup21.png)  
![EventBridge](/images/6.clean/23.setup22.png)  
![EventBridge](/images/6.clean/13.setup12.png)  
Tên role: `FCJ_EventBridgeRole_EC2StopSchedule`  
![EventBridge](/images/6.clean/24.setup23.png)
