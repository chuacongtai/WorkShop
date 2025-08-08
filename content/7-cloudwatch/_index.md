---
title : "Setup CloudWatch"
date : "`r Sys.Date()`"
weight : 7
chapter : false
pre : " <b> 7. </b> "
---


In this step, you will set up the necessary AWS resources to automate EC2 instance lifecycle management. This includes creating and configuring CloudWatch

To learn more about creating CloudWatch, refer to:
  - [About CloudWatch](https://000008.awsstudygroup.com/vi/)

1. Go to the AWS Console and search for CloudWatch.
![CloudWatch](/images/7.cloudwatch/1.png)
2. On the left corner, select "Dashboard" and then click "Create dashboard".
![CloudWatch](/images/7.cloudwatch/2.png)
3. Fill the infomation then click Create button\
Schedule name: `FCJ_EC2MonitoringDashboard`
![CloudWatch](/images/7.cloudwatch/3.png)
4. Choose the line graph then click Next button
![CloudWatch](/images/7.cloudwatch/4.png)
5. Select EC2, Per-instance Metrics then choose CPUUtilization, EBSWriteOps, EBSReadOps, NetworkIn, NetworkOut after that click Create widget button
![CloudWatch](/images/7.cloudwatch/5.png)
![CloudWatch](/images/7.cloudwatch/6.png)
![CloudWatch](/images/7.cloudwatch/7.png)
6. Check the graph then click Save button
![CloudWatch](/images/7.cloudwatch/8.png)
7. Go back to the main CloudWatch page and select All alarms then click Create alarms button
![CloudWatch](/images/7.cloudwatch/9.png)
8. Click Select metric button select choose EC2, Per-instance Metrics then chosse StatusCheckFailed_Instance after that click Select metric
![CloudWatch](/images/7.cloudwatch/10.png)
![CloudWatch](/images/7.cloudwatch/5.png)
![CloudWatch](/images/7.cloudwatch/6.png)
![CloudWatch](/images/7.cloudwatch/11.png)
9. Set the metric name to FCJ_StatusCheckFailed_Instance, then verify that it corresponds to the correct instance you selected. Next, configure the alarm to check every 1 minute. Then click Next button.\
Metric name: `FCJ_StatusCheckFailed_Instance`
![CloudWatch](/images/7.cloudwatch/12.png)
10. Continue by selecting Create new topic, then enter your email address. After that, click Create topic and scroll down and click Next.\
Topic name: `FCJ_CloudWatch_Alarms_Topic`
![CloudWatch](/images/7.cloudwatch/13.png)
11. Fill the name then click Next button. After that scroll down and click Crrate alarms\
Alarm name: `FCJ_EC2InstanceFailureAlarm`
![CloudWatch](/images/7.cloudwatch/14.png)
![CloudWatch](/images/7.cloudwatch/15.png)
12. Check the email address you entered earlier and click the Confirm button.
![CloudWatch](/images/7.cloudwatch/16.png)