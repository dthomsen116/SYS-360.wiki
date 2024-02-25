# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

## Steps from the process
**Walkthrough the process of the lab**

# Lab Outline: AWS Management Console and Amazon RDS Deployment

## Task 1: Create a Security Group for the RDS DB Instance
1. In AWS Management Console, navigate to **VPC** under Services.
2. Select **Security groups** in the left pane.
3. Choose **Create security group** and configure settings.
   - Security group name: DB Security Group
   - Description: Permit access from Web Security Group
   - VPC: Lab VPC
4. In **Inbound rules**, choose **Add rule**:
   - Type: MySQL/Aurora (3306)
   - Source: Web Security Group
5. Choose **Create security group**.

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/787e5f78-339b-4c52-affe-66d669a76662)


## Task 2: Create a DB Subnet Group
1. In AWS Management Console, navigate to **RDS** under Services.
2. Select **Subnet groups** in the left pane.
3. Choose **Create DB Subnet Group** and configure settings.
   - Name: DB-Subnet-Group
   - Description: DB Subnet Group
   - VPC: Lab VPC
4. Add subnets:
   - Availability Zones: us-east-1a, us-east-1b
   - Subnets: 10.0.1.0/24, 10.0.3.0/24
5. Choose **Create**.

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/bcbb1321-f574-4260-9f4a-ac2d4f224106)

## Task 3: Create an Amazon RDS DB Instance
1. In AWS Management Console, choose **Databases** in the left pane.
2. Choose **Create database**.
3. Configure settings:
   - Engine: MySQL
   - Templates: Dev/Test
   - Multi-AZ DB instance under Availability and durability.
   - DB instance identifier: lab-db
   - Master username/password: main/lab-password
   - DB instance class: db.t3.micro
   - Storage: General Purpose (SSD), 20GB
   - Connectivity: Lab VPC, DB Security Group
   - Additional configuration: Initial database name: lab, Disable backups and encryption.
4. Choose **Create database**.
5. Wait for the database to be available.
6. Copy the Endpoint field.

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/d3160220-5c04-4e81-a36c-f762b34cf262)

## Task 4: Interact with Your Database
1. Discover WebServer IP address from AWS Details dropdown.
2. Open a new web browser tab, paste WebServer IP, and press Enter.
3. Choose **RDS link** at the top.
4. Configure application settings:
   - Endpoint: Paste copied Endpoint.
   - Database: lab, Username: main, Password: lab-password.
5. Choose **Submit**.
6. Test the web application by adding, editing, and removing contacts.

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/9a4801a4-ce22-4f7b-8ef6-292e3d7e3645)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

Changed the lab variables:

Initial database name: DT_Lab
DB instance identifier: dt-lab-db 

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A