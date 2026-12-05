# Ubuntu VM to AWS Migration

## Project Overview

This project demonstrates the migration of an Ubuntu Linux web and MySQL database server from a local VirtualBox environment to Amazon Web Services (AWS).

The project simulates a traditional hosting migration scenario and demonstrates practical Cloud Engineering skills, including AWS infrastructure provisioning, networking, IAM security, backup and restore, database migration, and monitoring.

## Objectives

- Prepare an Ubuntu Linux source hosting environment.
- Provision AWS infrastructure for the migration.
- Configure secure networking using Amazon VPC and Security Groups.
- Migrate MySQL database backup to Amazon RDS.
- Transfer website backup files using Amazon S3.
- Restore the website on Amazon EC2 using Apache.
- Configure CloudWatch monitoring and SNS notifications.

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon VPC | Isolated cloud network |
| Amazon EC2 | Host the migrated website |
| Amazon RDS | Managed MySQL database |
| Amazon S3 | Secure migration backup storage |
| AWS IAM | Control EC2 access to S3 |
| Internet Gateway | Internet connectivity for public subnet |
| Security Groups | Control inbound and outbound traffic |
| Amazon CloudWatch | Monitor EC2 and RDS |
| Amazon SNS | Email notifications for CloudWatch alarms |

## Source Environment

- VirtualBox
- Ubuntu Linux 22.04 LTS
- Apache Web Server
- MySQL 8.0
- PHP 8.1

## AWS Environment

- Region: Asia Pacific (Tokyo) – ap-northeast-1
- EC2: Ubuntu Server 24.04 LTS, t3.micro
- RDS: MySQL 8.4, db.t3.micro
- S3: Private backup bucket with versioning and SSE-S3 encryption
- VPC: Custom VPC with public and private subnets

## Migration Process

### 1. Source Server Preparation
- Prepared Ubuntu Linux hosting environment.
- Installed and configured Apache, PHP, and MySQL.
- Created a sample company website and MySQL database.
- Created and validated a MySQL backup.

### 2. AWS Infrastructure Provisioning
- Created a custom VPC.
- Configured public and private subnets.
- Created and attached an Internet Gateway.
- Configured route tables and Security Groups.
- Created an EC2 instance and an RDS MySQL database.

### 3. Database Migration
- Created a MySQL logical backup using mysqldump.
- Transferred the backup to Amazon S3.
- Used an EC2 IAM role to download the backup.
- Restored the database into Amazon RDS.
- Verified the restored employee records.

### 4. Website Migration
- Created a website backup archive from the source Ubuntu server.
- Uploaded the archive to private Amazon S3.
- Downloaded the archive to EC2 using its IAM role.
- Installed Apache on EC2.
- Restored the custom ABC Company homepage.
- Verified website access using the EC2 public IP address.

### 5. Monitoring and Operations
- Checked EC2 CPU utilization and instance status checks.
- Reviewed RDS CPU, memory, database connections, and free storage.
- Created an Amazon CloudWatch alarm for EC2 CPU utilization above 80%.
- Created an SNS email topic and confirmed the email subscription.

## Security Configuration

- Enabled S3 Block Public Access.
- Enabled S3 server-side encryption using SSE-S3.
- Enabled S3 bucket versioning.
- Attached an IAM role to EC2 for S3 access.
- Restricted RDS access to the EC2 application Security Group.
- Kept RDS private and not publicly accessible.
- Restricted SSH access to the administrator's IP address.
- Enabled EBS encryption.

## Migration Validation

- Successfully restored the MySQL database to Amazon RDS.
- Verified all three sample employee records.
- Successfully restored the custom website homepage on EC2.
- Accessed the migrated website through the EC2 public IP.
- The public IP is intentionally visible in the website screenshot as evidence of successful connectivity testing. The EC2 instance was terminated    after the lab to eliminate ongoing instance costs and reduce the security exposure associated with leaving the test server running.
- Confirmed EC2 system, instance, and EBS status checks passed.
- Verified CloudWatch metrics and configured an SNS notification topic.

## Skills Demonstrated

- AWS Infrastructure Provisioning
- VPC and Network Configuration
- EC2 Administration
- Amazon RDS Management
- MySQL Backup and Restore
- Amazon S3 Backup Management
- IAM Roles and Least-Privilege Access
- Linux Server Administration
- CloudWatch Monitoring and SNS Notifications
- Cloud Migration Planning and Execution

## Important Note

This is a hands-on migration lab. The source hosting environment was simulated using a local Ubuntu VirtualBox VM. The destination AWS infrastructure and migration activities were implemented in a real AWS account.

No real company production data was used.

## Cost Management

AWS resources used in this project may incur charges. Resources should be reviewed and cleaned up after completing the lab.


## Project Screenshots

### 1. VPC Network Architecture
![VPC Resource Map](screenshots/01-vpc-resource-map.png)

### 2. EC2 Web Server
![EC2 Instance](screenshots/02-ec2-instance.png)

### 3. Amazon RDS Database
![RDS Database](screenshots/03-rds-database.png)

### 4. Amazon S3 Backup Bucket
![S3 Backup Bucket](screenshots/04-s3-backup-bucket.png)

### 5. IAM Role and Permissions
![IAM EC2 S3 Role](screenshots/05-iam-ec2-s3-role.png)

### 6. CloudWatch CPU Alarm
![CloudWatch CPU Alarm](screenshots/06-cloudwatch-cpu-alarm.png)

### 7. Migrated Website on EC2
![Migrated ABC Company Website](screenshots/07-migrated-website.png)

---

**Project:** Ubuntu VM to AWS Migration  
**Focus:** Cloud Engineering and AWS Infrastructure  
**AWS Region:** ap-northeast-1
