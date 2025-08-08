---
title : "Setup EvenBridge"
date : "`r Sys.Date()`"
weight : 6
chapter : false
pre : " <b> 6. </b> "
---


In this step, you will set up the necessary AWS resources to automate EC2 instance lifecycle management. This includes creating and configuring EventBridge

To learn more about creating EventBridge, refer to:
  - [About EventBridge](https://docs.aws.amazon.com/eventbridge/)

1. Go to the AWS Console and search for EventBridge.
![EventBridge](/images/6.clean/1.search.png)
2. On the left corner, select "Schedules" and then click "Create schedule".
![EventBridge](/images/6.clean/2.setup1.png)
3. Fill the infomation \
Schedule name: `FCJ_EC2HibernateOnLowCPUSchedule`
![EventBridge](/images/6.clean/3.setup2.png)
4. Scroll down and continue set up then click Next button
![EventBridge](/images/6.clean/4.setup3.png)
5. Select target then scroll down and click Next button
![EventBridge](/images/6.clean/5.setup4.png)
![EventBridge](/images/6.clean/6.setup5.png)
6. Fill the role name: `FCJ_EventBridge_Role_EC2HibernateOnLowCPUSchedule` then click Next button
![EventBridge](/images/6.clean/7.setup6.png)
7. Check agian then click Create Schedule button
![EventBridge](/images/6.clean/8.setup7.png)
8. Similarly, create three more schedules
Schedule name: `FCJ_EC2InstanceRefreshSchedule`
![EventBridge](/images/6.clean/10.setup9.png)
![EventBridge](/images/6.clean/11.setup10.png)
![EventBridge](/images/6.clean/12.setup11.png)
![EventBridge](/images/6.clean/13.setup12.png)
Role name: `FCJ_EventBridgeRole_EC2InstanceRefreshSchedule`
![EventBridge](/images/6.clean/14.setup13.png)
![EventBridge](/images/6.clean/15.setup14.png)
9. Continue create Start schedule
Schedule name: `FCJ_EC2StartSchedule`
![EventBridge](/images/6.clean/16.setup15.png)
![EventBridge](/images/6.clean/17.setup16.png)
![EventBridge](/images/6.clean/18.setup17.png)
![EventBridge](/images/6.clean/13.setup12.png)
Role name: `FCJ_EventBridgeRole_EC2StartSchedule`
![EventBridge](/images/6.clean/19.setup18.png)
![EventBridge](/images/6.clean/20.setup19.png)
9. Similartly Start schedule, create Stop schedule
Schedule name: `FCJ_EC2StopSchedule`
![EventBridge](/images/6.clean/21.setup20.png)
![EventBridge](/images/6.clean/22.setup21.png)
![EventBridge](/images/6.clean/23.setup22.png)
![EventBridge](/images/6.clean/13.setup12.png)
Role name: `FCJ_EventBridgeRole_EC2Stopchedule`
![EventBridge](/images/6.clean/24.setup23.png)

