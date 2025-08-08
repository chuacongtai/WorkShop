---
title : "Create roles"
date : "`r Sys.Date()`"
weight : 4
chapter : false
pre : " <b> 4. </b> "
---


In this step, you will set up the necessary AWS resources to automate EC2 instance lifecycle management. This includes creating and configuring roles for devices such as: Lambda,..

To learn more about creating IAM, refer to:
  - [About IAM](https://000048.awsstudygroup.com/vi/)

1. Go to the AWS Console and search for DynamoDB.
![IAM](/images/4.s3/1.search.png)
2. Click roles
![IAM](/images/4.s3/2.clickrole.png)
3. Click create role
![IAM](/images/4.s3/3.clickcreaterole.png)
4. Select trusted entity
![IAM](/images/4.s3/4.setuprole1.png)
5. Add role DynamoDB full access
![IAM](/images/4.s3/5.setuprole2.png)
6. Add role EC2 full access
![IAM](/images/4.s3/6.setuprole3.png)
7. Add role SNS full access then click Next
![IAM](/images/4.s3/7.setuprole4.png)
8. Add role CloudWatch full access
![IAM](/images/4.s3/8.setuprole5.png)
9. Fill role name
![IAM](/images/4.s3/9.setuprole6.png)
10. Scroll down and click on "Create role"
![IAM](/images/4.s3/10.setuprole7.png)
11. Select the role you just created. 
![IAM](/images/4.s3/11.setuprole8.png)
12. Click create policy
![IAM](/images/4.s3/12.setuprole9.png)
13. Copy AccountID
![IAM](/images/4.s3/13.setuprole10.png)
14. Select Json
![IAM](/images/4.s3/14.setuprole11.png)
15. Paste code Json then click Next
`{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "events:PutEvents",
      "Resource": "arn:aws:events:ap-southeast-1:YourAccountID:event-bus/default"
    }
  ]
}`
![IAM](/images/4.s3/15.setuprole12.png)

{{% notice note %}}
Fill your account ID and check your Region
![IAM](/images/4.s3/16.setuprole13.png)
{{% /notice %}}

16. Fill the policy name then click Create policy
![IAM](/images/4.s3/17.setuprole14.png)
17. Check permission again
![IAM](/images/4.s3/18.setuprole15.png)




