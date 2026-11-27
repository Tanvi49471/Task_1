AWS VPC, EC2, Apache & RDS MySQL Project
Project Overview
This project demonstrates the deployment of a secure AWS infrastructure using VPC, EC2, Apache Web Server, and Amazon RDS MySQL.

Architecture Diagram
![Architecture Diagram](./AWS_web
.png)
VPC

![Architecture Diagram](./instance.png)

![Architecture Diagram](./resource_Map.png)
VPC Configuration
Created a custom VPC with the following CIDR block:

10.0.0.0/16
VPC Screenshot

![Architecture Diagram](./VPC.png)
VPC

Subnet Configuration
Public Subnet
10.0.1.0/24
Used for:

EC2 Instance
Private Subnet 1
10.0.2.0/24
Used for RDS.

Private Subnet 2
10.0.3.0/24
Used for RDS DB Subnet Group.

Subnet Screenshot
Subnets

![Architecture Diagram](./subnet.png)

Internet Gateway
Created and attached an Internet Gateway to provide internet access to the public subnet.

Route Table Configuration:

0.0.0.0/0 → Internet Gateway
EC2 Instance
Ubuntu EC2 instance deployed in the public subnet.

Security Group Rules
SSH - Port 22
HTTP - Port 80
EC2 Screenshot
EC2 Instance

Apache Web Server Setup
Installed Apache on Ubuntu EC2.

sudo apt update
sudo apt install apache2 -y
Created a custom web page displaying:

Participant Name
Competition Identifier
Website Screenshot

![Architecture Diagram](./Website.png)

WebsiteURL: http://3.107.176.123/

Amazon RDS MySQL
Created an Amazon RDS MySQL instance using private subnets.

Configuration:

Engine: MySQL
Public Access: Disabled
Database Screenshot

![Architecture Diagram](./Database.png)

Security curity Group
MySQL (3306)
Source: EC2 Security Group
This ensures only the EC2 instance can connect to the database.

EC2 to RDS Connectivity
Installed MySQL client on EC2.

sudo apt install mysql-client -y
Connection Command:

mysql -h <RDS-ENDPOINT> -u admin -p
Connection between EC2 and RDS was successfully established.

Database Operations
Create Database
CREATE DATABASE company_db;
Use Database
USE company_db;
Create Table
CREATE TABLE customers (
id INT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(100),
email VARCHAR(100)
);
Insert Records
INSERT INTO customers(name,email)
VALUES
('Tanvi','tanvi@gmail.com'),
('Aditya','adi@gmail.com');
Retrieve Records
SELECT \* FROM customers;
Database Output Screenshot
Database_output.png

![Architecture Diagram](./Databse_output.png)

Project Deliverables Completed
✅ Custom VPC Created

✅ Public Subnet Created

✅ Two Private Subnets Created

✅ Internet Gateway Attached

✅ Route Tables Configured

✅ Ubuntu EC2 Instance Deployed

✅ Apache Web Server Installed

✅ Custom HTML Webpage Hosted

✅ RDS MySQL Database Created

✅ RDS Deployed in Private Subnets

✅ EC2 Connected to RDS

✅ Database Created

✅ Customers Table Created

✅ Records Inserted

✅ Records Retrieved Successfully

Technologies Used
AWS VPC
AWS EC2
Amazon RDS MySQL
Ubuntu Linux
Apache Web Server
MySQL Client
Author
Tanvi

AWS Cloud Infrastructure Project
