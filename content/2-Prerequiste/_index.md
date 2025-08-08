---
title : "Preparing EC2 and VPC"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
pre : " <b> 2. </b> "
---

{{% notice info %}}
In this lab, the Singapore region is used: ap-southeast-1
{{% /notice %}}


In this step, you will set up the necessary AWS resources to automate EC2 instance lifecycle management. This includes creating a VPC with public launching EC2 instances with hibernation support.

<!-- The architecture overview after completing this step will be as follows:


![VPC](/images/arc-01.png) -->

To learn more about creating EC2 instances, VPCs, and other AWS services, refer to:
  - [About Amazon EC2](https://000004.awsstudygroup.com/en/)
  - [Works with Amazon VPC](https://000003.awsstudygroup.com/en/)
  - [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
  - [Amazon DynamoDB Getting Started](https://000060.awsstudygroup.com/vi/)

1. Go to the AWS Console and search for EC2.
![EC2](/images/2.prerequisite/SearchEC2.png)
2. Enter a name and select the AMI.
![EC2](/images/2.prerequisite/CreateEC2.png) 
3. Select instance type and create key-pair.
![EC2](/images/2.prerequisite/CreateEC22.png) 
4. Create a key pair if you don't have one.
![EC2](/images/2.prerequisite/CreateKeyPair.png) 
5. Select VPC
![EC2](/images/2.prerequisite/SelectVPC.png) 
6. Click Instance
![EC2](/images/2.prerequisite/WaitEC2.png) 
7. Click VPC ID
![EC2](/images/2.prerequisite/ClickVPC.png) 
8. Click 
![EC2](/images/2.prerequisite/ClickSG.png) 
9. Edit Inbound rules
![EC2](/images/2.prerequisite/EditRule.png) 

