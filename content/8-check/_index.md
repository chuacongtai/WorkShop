---
title : "Checking System"
date : "`r Sys.Date()`"
weight : 8
chapter : false
pre : " <b> 8. </b> "
---


In this step, you will set up the necessary AWS resources to automate EC2 instance lifecycle management. This includes checking system

1. Go to the AWS Console and search for Lambda.
![Check](/images/8.check/1.png)
2. On the left corner, select "Function" and then click "FCJ_EC2ScheduleStopStart".
![Check](/images/8.check/2.png)
3. Select Configuration choose Edit
![Check](/images/8.check/3.png)
4. Set time out 5 minutes then click Save button
![Check](/images/8.check/4.png)
5. Configure similarly for **FCJ_EC2InstanceRefresh** and **FCJ_EC2HibernateOnLowCPU**
![Check](/images/8.check/5.png)
![Check](/images/8.check/6.png)
6. Now let's test the function **FCJ_EC2ScheduleStopStart**: Select tab Test then scroll down input the code Json: `{"hour": 18}` then click Test button
![Check](/images/8.check/7.png)
![Check](/images/8.check/8.png)
7. Let's take a look at the test results.
![Check](/images/8.check/9.png)
8. Check it in EC2
![Check](/images/8.check/10.png)
9. Test at 8:00 AM, code Json: `{"hour": 8}`
![Check](/images/8.check/11.png)
![Check](/images/8.check/12.png)
![Check](/images/8.check/13.png)
9. Switch to **FCJ_EC2InstanceRefresh** function. First, we connect to the EC2 instance to simulate an overload condition.
![Check](/images/8.check/15.png)
![Check](/images/8.check/16.png)
10. Run the command in the directory where YOUR KEY PAIR is saved.
![Check](/images/8.check/17.png)
11. Paste the copied command.
![Check](/images/8.check/18.png)
12. Switch to the Test tab of the ****FCJ_EC2InstanceRefresh** function and enter the JSON string: `{}`
![Check](/images/8.check/20.png)
![Check](/images/8.check/21.png)
13. Switch to the **Test** tab of the **FCJ_EC2HibernateOnLowCPU** function and enter the following JSON string:

```json
{
  "detail": {
    "instance-id": "i-0123456789abcdef0"
  }
}
```
{{% notice info %}}
Enter the instance ID.
{{% /notice %}}

![Check](/images/8.check/22.png)

{{% notice info %}}
At the moment, it's not possible to launch an instance with the hibernate feature enabled.
{{% /notice %}}

