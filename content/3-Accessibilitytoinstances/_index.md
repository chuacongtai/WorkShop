---
title : "Prepairing DynamoDB"
date : "`r Sys.Date()`"
weight : 3
chapter : false
pre : " <b> 3. </b> "
---

In this step, you will set up the necessary AWS resources to automate EC2 instance lifecycle management. This includes creating and configuring a DynamoDB table to track instance states.

To learn more about creating EC2 instances, VPCs, and other AWS services, refer to:
  - [About Amazon EC2](https://000060.awsstudygroup.com/vi/)

1. Go to the AWS Console and search for DynamoDB.
![DynamoDB](/images/3.connect/1.search.png)
2. Create table
![DynamoDB](/images/3.connect/2.create.png)
3. Fill name and partition key
![DynamoDB](/images/3.connect/3.setup.png)
4. Scroll down and click on "Create table"
![DynamoDB](/images/3.connect/4.create_table.png)
5. Select the table you just created.
![DynamoDB](/images/3.connect/5.clicktable.png)
6. Click Explore table items.
![DynamoDB](/images/3.connect/6.clickexploretable.png)
7. Click create items
![DynamoDB](/images/3.connect/7.createitem.png)
8. Add test value and attribute
![DynamoDB](/images/3.connect/8.addattribute.png)
9. Click create items
![DynamoDB](/images/3.connect/9.save.png)


