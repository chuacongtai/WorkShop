---
title : "Tạo vai trò (Create roles)"
date : "`r Sys.Date()`"
weight : 4
chapter : false
pre : " <b> 4. </b> "
---

Trong bước này, bạn sẽ thiết lập các tài nguyên AWS cần thiết để tự động hóa việc quản lý vòng đời của EC2 instance.  
Điều này bao gồm việc tạo và cấu hình các vai trò cho các dịch vụ như: Lambda, ...

Để tìm hiểu thêm về cách tạo IAM, tham khảo:  
  - [Về IAM](https://000048.awsstudygroup.com/vi/)

1. Truy cập AWS Console và tìm kiếm **DynamoDB**.  
![IAM](/images/4.s3/1.search.png)

2. Nhấn vào **Roles**.  
![IAM](/images/4.s3/2.clickrole.png)

3. Nhấn vào **Create role**.  
![IAM](/images/4.s3/3.clickcreaterole.png)

4. Chọn **Trusted entity**.  
![IAM](/images/4.s3/4.setuprole1.png)

5. Thêm quyền **DynamoDB full access**.  
![IAM](/images/4.s3/5.setuprole2.png)

6. Thêm quyền **EC2 full access**.  
![IAM](/images/4.s3/6.setuprole3.png)

7. Thêm quyền **SNS full access**, sau đó nhấn **Next**.  
![IAM](/images/4.s3/7.setuprole4.png)

8. Thêm quyền **CloudWatch full access**.  
![IAM](/images/4.s3/8.setuprole5.png)

9. Điền tên cho vai trò (Role name).  
![IAM](/images/4.s3/9.setuprole6.png)

10. Cuộn xuống và nhấn **Create role**.  
![IAM](/images/4.s3/10.setuprole7.png)

11. Chọn vai trò bạn vừa tạo.  
![IAM](/images/4.s3/11.setuprole8.png)

12. Nhấn **Create policy**.  
![IAM](/images/4.s3/12.setuprole9.png)

13. Sao chép **Account ID**.  
![IAM](/images/4.s3/13.setuprole10.png)

14. Chọn tab **JSON**.  
![IAM](/images/4.s3/14.setuprole11.png)

15. Dán đoạn mã JSON sau rồi nhấn **Next**:
```python
import boto3
import logging
from datetime import datetime, timedelta

logging.getLogger().setLevel(logging.INFO)

def lambda_handler(event, context):
    try:
        # Khởi tạo clients với region cụ thể
        ec2 = boto3.client('ec2', region_name='ap-southeast-1')
        cloudwatch = boto3.client('cloudwatch', region_name='ap-southeast-1')
        dynamodb = boto3.resource('dynamodb', region_name='ap-southeast-1')
        table = dynamodb.Table('FCJ_Database')

        # Lấy instance ID từ event
        instance_id = event.get('detail', {}).get('instance-id')
        if not instance_id:
            logging.error("Không tìm thấy instance-id trong event.")
            return

        logging.info(f"Kiểm tra CPU utilization cho instance {instance_id}")

        # Kiểm tra CPU utilization trong 15 phút qua
        end_time = datetime.utcnow()
        start_time = end_time - timedelta(minutes=15)
        response = cloudwatch.get_metric_statistics(
            Namespace='AWS/EC2',
            MetricName='CPUUtilization',
            Dimensions=[{'Name': 'InstanceId', 'Value': instance_id}],
            StartTime=start_time,
            EndTime=end_time,
            Period=300,  # 5 phút
            Statistics=['Average']
        )

        # Kiểm tra CPU utilization
        cpu_data = response.get('Datapoints', [])
        if not cpu_data:
            logging.info(f"Không có dữ liệu CPUUtilization cho {instance_id}. Cập nhật trạng thái hiện tại.")
        else:
            avg_cpu = sum([dp['Average'] for dp in cpu_data]) / len(cpu_data)
            logging.info(f"CPU utilization trung bình cho {instance_id}: {avg_cpu}%")

        # Lấy trạng thái hiện tại của instance
        instance_info = ec2.describe_instances(InstanceIds=[instance_id])['Reservations'][0]['Instances'][0]
        current_state = instance_info['State']['Name']
        logging.info(f"Instance {instance_id} hiện tại ở trạng thái: {current_state}")

        # Thử hibernate nếu CPU < 10% và instance đang running
        if cpu_data and avg_cpu < 10 and current_state == 'running':
            hibernation_enabled = instance_info.get('HibernationOptions', {}).get('Configured', False)
            if not hibernation_enabled:
                logging.error(f"Instance {instance_id} không được cấu hình để hibernate.")
            else:
                try:
                    ec2.stop_instances(InstanceIds=[instance_id], Hibernate=True)
                    logging.info(f"Đã gửi lệnh hibernate cho instance {instance_id}")
                    ec2.get_waiter('instance_stopped').wait(InstanceIds=[instance_id])
                    logging.info(f"Instance {instance_id} đã được hibernate thành công")
                    current_state = 'stopped'  # Cập nhật trạng thái sau hibernate
                except ec2.exceptions.ClientError as e:
                    logging.error(f"Lỗi khi hibernate instance {instance_id}: {str(e)}")
        else:
            logging.info(f"Không thực hiện hibernate cho {instance_id}. Lý do: "
                        f"{'CPU không đủ thấp' if cpu_data else 'Không có dữ liệu CPU'} hoặc trạng thái {current_state}")

        # Cập nhật DynamoDB
        try:
            table.update_item(
                Key={'InstanceId': instance_id},
                UpdateExpression='SET #state = :state, LastUpdated = :time',
                ExpressionAttributeNames={'#state': 'State'},
                ExpressionAttributeValues={
                    ':state': current_state,
                    ':time': datetime.utcnow().isoformat()
                }
            )
            logging.info(f"Đã cập nhật DynamoDB cho instance {instance_id} với trạng thái {current_state}")
        except dynamodb.meta.client.exceptions.ConditionalCheckFailedException:
            logging.warning(f"Instance {instance_id} không tồn tại trong DynamoDB, tạo mới...")
            table.put_item(
                Item={
                    'InstanceId': instance_id,
                    'State': current_state,
                    'LastUpdated': datetime.utcnow().isoformat(),
                    'AMIId': instance_info.get('ImageId', 'unknown'),
                    'LaunchTime': instance_info.get('LaunchTime', datetime.utcnow()).isoformat()
                }
            )
            logging.info(f"Đã tạo bản ghi mới trong DynamoDB cho instance {instance_id}")

    except Exception as e:
        logging.error(f"Lỗi trong hàm Lambda: {str(e)}")
        raise e
``` 
Sau đó ấn nút Deploy
![Lambda](/images/5.fwd/6.setup4.png)
7. Tương tự, tạo thêm 2 hàm Lambda nữa.\
Tên hàm: `FCJ_EC2InstanceRefresh`
![Lambda](/images/5.fwd/7.setup5.png)
8. Thay thế đoạn code bên dưới:
```python
import boto3
import logging
from datetime import datetime, timedelta

# Thiết lập logging
logging.getLogger().setLevel(logging.INFO)

def lambda_handler(event, context):
    try:
        # Khởi tạo clients với region cụ thể
        ec2 = boto3.client('ec2', region_name='ap-southeast-1')
        cloudwatch = boto3.client('cloudwatch', region_name='ap-southeast-1')
        dynamodb = boto3.resource('dynamodb', region_name='ap-southeast-1')
        table = dynamodb.Table('FCJ_Database')

        # Lấy danh sách instances
        response = ec2.describe_instances(Filters=[{'Name': 'instance-state-name', 'Values': ['running']}])
        instance_ids = []
        for reservation in response.get('Reservations', []):
            for instance in reservation.get('Instances', []):
                instance_ids.append(instance['InstanceId'])

        if not instance_ids:
            logging.info("Không tìm thấy instance nào ở trạng thái running.")
            return

        # Kiểm tra từng instance
        for instance_id in instance_ids:
            logging.info(f"Kiểm tra instance {instance_id} để refresh AMI.")

            # Lấy thông tin instance
            instance_info = ec2.describe_instances(InstanceIds=[instance_id])['Reservations'][0]['Instances'][0]
            current_state = instance_info['State']['Name']
            ami_id = instance_info.get('ImageId', 'unknown')
            launch_time = instance_info.get('LaunchTime')

            # Kiểm tra CPU utilization trong 15 phút qua
            end_time = datetime.utcnow()
            start_time = end_time - timedelta(minutes=15)
            response = cloudwatch.get_metric_statistics(
                Namespace='AWS/EC2',
                MetricName='CPUUtilization',
                Dimensions=[{'Name': 'InstanceId', 'Value': instance_id}],
                StartTime=start_time,
                EndTime=end_time,
                Period=300,  # 5 phút
                Statistics=['Average']
            )

            # Kiểm tra CPU utilization
            cpu_data = response.get('Datapoints', [])
            avg_cpu = sum([dp['Average'] for dp in cpu_data]) / len(cpu_data) if cpu_data else 0
            logging.info(f"CPU utilization trung bình cho {instance_id}: {avg_cpu}%")

            # Kiểm tra tuổi AMI (> 30 ngày)
            ami_age_days = 0
            if ami_id != 'unknown':
                ami_response = ec2.describe_images(ImageIds=[ami_id])
                ami_creation_date = ami_response['Images'][0]['CreationDate']
                ami_creation_time = datetime.strptime(ami_creation_date, '%Y-%m-%dT%H:%M:%S.%fZ')
                ami_age_days = (datetime.utcnow() - ami_creation_time).days
                logging.info(f"Tuổi AMI {ami_id} của instance {instance_id}: {ami_age_days} ngày")

            # Nếu CPU > 80% hoặc AMI > 30 ngày, tạo AMI mới
            if avg_cpu > 80 or ami_age_days > 30:
                try:
                    # Tạo tên AMI hợp lệ
                    timestamp = datetime.utcnow().strftime('%Y%m%d%H%M%S')  # Format: YYYYMMDDHHMMSS
                    ami_name = f'ami-refresh-{instance_id}-{timestamp}'
                    if len(ami_name) > 128:
                        ami_name = ami_name[:128]  # Cắt bớt nếu vượt quá 128 ký tự
                    logging.info(f"Tạo AMI mới cho instance {instance_id} với tên: {ami_name}")

                    # Tạo AMI
                    new_ami = ec2.create_image(InstanceId=instance_id, Name=ami_name)
                    logging.info(f"Đã tạo AMI mới {new_ami['ImageId']} cho instance {instance_id}")

                    # Cập nhật DynamoDB với AMI mới
                    try:
                        table.update_item(
                            Key={'InstanceId': instance_id},
                            UpdateExpression='SET #state = :state, LastUpdated = :time, AMIId = :ami_id',
                            ExpressionAttributeNames={'#state': 'State'},
                            ExpressionAttributeValues={
                                ':state': current_state,
                                ':time': datetime.utcnow().isoformat(),
                                ':ami_id': new_ami['ImageId']
                            }
                        )
                        logging.info(f"Đã cập nhật DynamoDB cho instance {instance_id} với AMI {new_ami['ImageId']}")
                    except dynamodb.meta.client.exceptions.ConditionalCheckFailedException:
                        logging.warning(f"Instance {instance_id} không tồn tại trong DynamoDB, tạo mới...")
                        table.put_item(
                            Item={
                                'InstanceId': instance_id,
                                'State': current_state,
                                'LastUpdated': datetime.utcnow().isoformat(),
                                'AMIId': new_ami['ImageId'],
                                'LaunchTime': launch_time.isoformat()
                            }
                        )
                        logging.info(f"Đã tạo bản ghi mới trong DynamoDB cho instance {instance_id}")
                except ec2.exceptions.ClientError as e:
                    logging.error(f"Lỗi khi tạo AMI cho instance {instance_id}: {str(e)}")
            else:
                logging.info(f"Không cần tạo AMI mới cho {instance_id}. CPU: {avg_cpu}%, AMI tuổi: {ami_age_days} ngày")

            # Cập nhật DynamoDB với trạng thái hiện tại nếu không tạo AMI
            try:
                table.update_item(
                    Key={'InstanceId': instance_id},
                    UpdateExpression='SET #state = :state, LastUpdated = :time',
                    ExpressionAttributeNames={'#state': 'State'},
                    ExpressionAttributeValues={
                        ':state': current_state,
                        ':time': datetime.utcnow().isoformat()
                    }
                )
                logging.info(f"Đã cập nhật DynamoDB cho instance {instance_id} với trạng thái {current_state}")
            except dynamodb.meta.client.exceptions.ConditionalCheckFailedException:
                logging.warning(f"Instance {instance_id} không tồn tại trong DynamoDB, tạo mới...")
                table.put_item(
                    Item={
                        'InstanceId': instance_id,
                        'State': current_state,
                        'LastUpdated': datetime.utcnow().isoformat(),
                        'AMIId': ami_id,
                        'LaunchTime': launch_time.isoformat()
                    }
                )
                logging.info(f"Đã tạo bản ghi mới trong DynamoDB cho instance {instance_id}")

    except Exception as e:
        logging.error(f"Lỗi trong hàm Lambda: {str(e)}")
        raise e
```
Sau đó ấn nút Deploy

![Lambda](/images/5.fwd/8.setup6.png)
9. Kế tiếp tạo thêm 1 hàm nữa \
Tên Function: ` FCJ_EC2ScheduleStopStart`
![Lambda](/images/5.fwd/9.setup7.png)
10. Thay thế bằng đoạn code bên dưới
```python
import boto3
import logging
from datetime import datetime

# Thiết lập logging
logging.getLogger().setLevel(logging.INFO)

def lambda_handler(event, context):
    try:
        # Khởi tạo clients với region cụ thể
        ec2 = boto3.client('ec2', region_name='ap-southeast-1')
        dynamodb = boto3.resource('dynamodb', region_name='ap-southeast-1')
        table = dynamodb.Table('FCJ_Database')
        
        # Lấy giờ từ event hoặc thời gian hiện tại
        hour = event.get('hour', datetime.utcnow().hour)
        logging.info(f"Giờ hiện tại (UTC): {hour}")
        
        # Xác định trạng thái và bộ lọc
        if hour == 18:
            state = 'stopped'
            filters = [{'Name': 'instance-state-name', 'Values': ['running']}]
        elif hour == 8:
            state = 'running'
            filters = [{'Name': 'instance-state-name', 'Values': ['stopped']}]
        else:
            logging.info("Không đúng giờ (8h hoặc 18h UTC), thoát.")
            return
        
        # Lấy danh sách instances
        response = ec2.describe_instances(Filters=filters)
        reservations = response.get('Reservations', [])
        instance_ids = []
        
        if not reservations:
            logging.info(f"Không tìm thấy reservations nào với trạng thái {'running' if hour == 18 else 'stopped'}.")
            return
        
        for reservation in reservations:
            for instance in reservation.get('Instances', []):
                instance_ids.append(instance['InstanceId'])
        
        if not instance_ids:
            logging.info(f"Không tìm thấy instance nào để {state}.")
            return
        
        logging.info(f"Instances sẽ được {state}: {instance_ids}")
        
        # Stop hoặc Start instances
        if state == 'stopped':
            ec2.stop_instances(InstanceIds=instance_ids)
            logging.info(f"Đã gửi lệnh dừng instances: {instance_ids}")
            # Chờ trạng thái ổn định
            ec2.get_waiter('instance_stopped').wait(InstanceIds=instance_ids)
            logging.info(f"Instances đã dừng hoàn toàn: {instance_ids}")
        else:
            ec2.start_instances(InstanceIds=instance_ids)
            logging.info(f"Đã gửi lệnh khởi động instances: {instance_ids}")
            ec2.get_waiter('instance_running').wait(InstanceIds=instance_ids)
            logging.info(f"Instances đã khởi động hoàn toàn: {instance_ids}")
        
        # Cập nhật DynamoDB
        for instance_id in instance_ids:
            try:
                table.update_item(
                    Key={'InstanceId': instance_id},
                    UpdateExpression='SET #state = :state, LastUpdated = :time',
                    ExpressionAttributeNames={'#state': 'State'},
                    ExpressionAttributeValues={
                        ':state': state,
                        ':time': datetime.utcnow().isoformat()
                    }
                )
                logging.info(f"Đã cập nhật DynamoDB cho instance {instance_id} với trạng thái {state}")
            except dynamodb.meta.client.exceptions.ConditionalCheckFailedException:
                logging.warning(f"Instance {instance_id} không tồn tại trong DynamoDB, tạo mới...")
                table.put_item(
                    Item={
                        'InstanceId': instance_id,
                        'State': state,
                        'LastUpdated': datetime.utcnow().isoformat(),
                        'AMIId': 'unknown',  # Thay bằng AMI ID thực nếu cần
                        'LaunchTime': datetime.utcnow().isoformat()
                    }
                )
                logging.info(f"Đã tạo bản ghi mới trong DynamoDB cho instance {instance_id}")
    
    except Exception as e:
        logging.error(f"Lỗi trong hàm Lambda: {str(e)}")
        raise e
```
Ấn nút Deploy
![Lambda](/images/5.fwd/10.setup8.png)
