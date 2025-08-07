# AutoVolumeBackup

## Introduction:

 This project automates the backup process of Amazon Elastic Block Store (EBS) volumes using AWS Lambda and Amazon EventBridge.Amazon EventBridge is used to define a scheduled rule that triggers an AWS Lambda function at defined intervals—such as daily or weekly. The Lambda function identifies EBS volumes  and creates snapshots of them programmatically.

This serverless solution is cost-effective, scalable, and easy to manage. It eliminates the need for manual snapshot creation and ensures that backup operations happen consistently and reliably, without human intervention.

## Architecture

![img](./img/Lambda-Volume-Backup.jpg)

## Prerequisites:
IAM Role                                                
Python Code      
Event-Bridge   
EC2 Instance  
Lambda Function

## Note:
 We will need of code written in python to deploy and run test.

 Step-1
 Create function in lambda.

 ![img](./img/create%20function.png)

 Name:VolumeBackupFunction   
 Runtime:Python

 ![img](./img/Function.png)

 Step-2 In code copy your python code which we create snapshots in specific region.

 ![img](./img/code.png)
 Here you have to copy your written code.

 Step-3 Now create event test which will invoke function to create snapshots.

 ![img](./img/test.png)

 Step-4 Now launch an EC2 instance with extra volume i.e one which should be in-use and other will be in availaible state.

 ![img](./img/instance.png)
 ![img](./img/volumes.png)

 As we can see there is no snapshot first in this region where we have launched one instance.

 ![img](./img/empty%20snapshots.png)

 Step-5 Create IAM Role 

 Name:Volume-backup-role  
 Policy-EC2FULLACCESS

 ![img](./img/role.png)

 ## Note: 
 An IAM Role in AWS is an identity with permission policies that you can assume to perform specific actions on AWS resources.
 An IAM Role in AWS is an identity with permission policies that you can assume to perform specific actions on AWS resources.

 Step-6 Attach role to lambda in configuration panel and increase timeout to 1min 30sec.

 ![img](./img/configuration.png)

 Step-7 Now for automated backup event create a rule in "Event Bridge"service of AWS.

 ![img](./img/event%20bridge.png)

 Create rule with scheduled rule type.Select lambda service as target event and volume-backup-function to schedule snapshots creation.

 ![img](./img/rule.png)

 In next step select rate- based schedule ,give rate as 30 days which means lambda will create snapshots after every 30 days according to rule.

 ![img](./img/schedule%20type.png)

 Step-8 Now event bridge will run the rule-1 and will test the code in lambda function and will create snapshot of volume for backup.

 ![img](./img/output%20snapshots.png)

 ## Summary
 This project implements an automated backup solution for Amazon EBS volumes using AWS Lambda and Amazon EventBridge.

 IAM roles with fine-grained permissions are used to securely manage access to AWS resources like EC2 and CloudWatch.

This solution is ideal for environments where data integrity and regular backups are essential, especially across multiple EC2 instances and volumes.

