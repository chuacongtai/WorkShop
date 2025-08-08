---
title: "Giới thiệu"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

# Quản lý vòng đời EC2 nâng cao

**Quản lý vòng đời EC2 nâng cao** liên quan đến việc tự động hóa vận hành và bảo trì các phiên bản Amazon EC2 nhằm tối ưu hiệu suất, giảm chi phí và đảm bảo cấu hình luôn được cập nhật. Bài lab này sử dụng AWS Lambda, Amazon CloudWatch, Amazon EventBridge và Amazon DynamoDB để triển khai các quy trình tự động hóa trong quản lý EC2. Các quy trình này bao gồm lập lịch dừng/khởi động phiên bản, đưa phiên bản vào trạng thái ngủ đông khi sử dụng CPU thấp, và làm mới AMI cho các phiên bản có CPU cao hoặc AMI đã lỗi thời. Việc tự động hóa các tác vụ này giúp bạn sử dụng tài nguyên hiệu quả, tuân thủ chính sách vận hành và theo dõi trạng thái phiên bản trong cơ sở dữ liệu tập trung.

Trong bài lab này, bạn sẽ học cách:
- **Lập lịch dừng/khởi động phiên bản**: Tự động dừng EC2 lúc 18:00 UTC và khởi động lại lúc 08:00 UTC để giảm chi phí ngoài giờ, sử dụng hàm Lambda `EC2ScheduleStopStart`.
- **Đưa vào trạng thái ngủ đông khi CPU thấp**: Đưa phiên bản vào chế độ ngủ đông khi mức sử dụng CPU dưới 10% trong 15 phút, giữ nguyên trạng thái phiên bản và tiết kiệm chi phí, sử dụng hàm Lambda `EC2HibernateOnLowCPU`.
- **Làm mới AMI**: Tạo AMI mới cho các phiên bản có CPU sử dụng trên 80% hoặc AMI đã cũ hơn 30 ngày, nhằm đảm bảo cấu hình luôn cập nhật, sử dụng hàm Lambda `EC2InstanceRefresh` với cách đặt tên AMI phù hợp để tránh lỗi như `InvalidAMIName.Malformed`.
- **Theo dõi trạng thái phiên bản**: Lưu trữ và giám sát trạng thái phiên bản, ID AMI và dấu thời gian trong bảng DynamoDB (`EC2InstanceState`) để quản lý và kiểm tra tập trung.

### Lợi ích của quản lý vòng đời EC2 nâng cao

So với việc quản lý EC2 thủ công, cách tiếp cận tự động hóa này mang lại các lợi ích sau:
- **Tối ưu chi phí**: Tự động dừng hoặc đưa vào trạng thái ngủ đông các phiên bản trong thời gian sử dụng thấp để giảm chi phí vận hành EC2.
- **Hiệu quả hiệu năng**: Làm mới AMI để duy trì phần mềm và cấu hình cập nhật, giải quyết các tình huống CPU cao.
- **Quản lý trạng thái tập trung**: Sử dụng DynamoDB để theo dõi trạng thái phiên bản, AMI và thời gian cập nhật gần nhất, giúp giám sát và kiểm tra dễ dàng.
- **Xử lý lỗi**: Triển khai xử lý lỗi mạnh mẽ cho các vấn đề như tên AMI không hợp lệ, không hỗ trợ chế độ ngủ đông hoặc thiếu bản ghi DynamoDB.
- **Khả năng mở rộng**: Tận dụng serverless AWS Lambda và EventBridge để tự động hóa có thể mở rộng mà không cần quản lý hạ tầng bổ sung.
- **Tuân thủ chính sách**: Đảm bảo các phiên bản tuân thủ chính sách vận hành (ví dụ: dừng ngoài giờ làm việc) với nhật ký kiểm tra trong CloudWatch.

Khi hoàn thành bài lab này, bạn sẽ có kinh nghiệm thực hành trong việc tự động hóa vòng đời EC2, tích hợp các dịch vụ AWS, và xử lý các sự cố phổ biến như tên AMI không hợp lệ hoặc cấu hình ngủ đông không hỗ trợ.
