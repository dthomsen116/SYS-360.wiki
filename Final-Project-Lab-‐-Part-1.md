# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/6a5a7670-cec0-45a7-a307-b8136e25ca5b)

Objectives: Build a LAMP Stack in which the Database (MySQL) is on a separate server on a private subnet from the web server.

## Steps from the process
**Walkthrough the process of the lab**

### Step One: Nuke the entire previous environment.

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/291064a0-90ea-47e2-9c80-07db953004f2)

### Step Two: Start from scratch?

Reset took 3 hours...

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/d8253d20-98eb-4574-aed6-d3039834e691)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/747b5554-0935-403c-8359-f4d7cc57dcab)


### Step Three: Configure Networking (VPC, Elastic IPs, Gateway, Routing)

VPC - 10.10.0.0/16 - Dave-Final-VPC

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/2bfac1e4-6a93-476d-8509-d57fc8986938)

Public Subnet - 10.10.10.0/24 - Dave-Public-Subnet

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/493bd77f-5a3f-466e-a1f2-0660891aa053)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/b5aa7b06-d5b4-4889-bfab-ea54d54f57f8)

Internet Gateway

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/b78d3792-9aed-4a26-bdf0-88d3ee53fbfd)

Attatch IGW to VPC

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/de6a16b9-254e-4f8d-8732-c074a57098f2)

Create Elastic IP

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/f6b3d04d-0055-410d-ae74-fce65c351be5)

Create Public and Private Route Tables

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/08838f26-8e2e-48eb-adcc-0f2b1832ec43)

Attatch The Public and Private Subnets

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/7be6bfcd-7ced-434c-8bd8-351409627ee1)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/db9467d2-7ba8-462e-9a31-cb251f9dba37)

Allow Internet to Public

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/e7519f15-5a69-4a8c-a783-843ab9500c81)

Create Keypair

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/1f35e373-8d33-43cc-9f7e-1f09d38179b8)

Create Security Group (Name was changed to Dave-Pub-SG)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/35d57982-14bd-4ed2-9c88-ec8345113e22)



### Step Four: Create Instances

Web Instance - Ubuntu - Using above Key, SG, VPC, Subnet

Connection ✅ 
IP -- 10.10.10.25 ✅ 

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/f2132fff-7440-4729-a24e-4d355cfdf470)


Jumpbox Instance - Ubuntu - Using Dave-Key, Pub-SG, Final-VPC, Pub-Subnet

Connection ✅ 

IP -- 10.10.10.30 ✅ 

Move Keys ✅ 

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/c8454067-7cbb-4384-9b8e-9f3a0e725bb6)



MYSQL Instance - Ubuntu - Using Dave-Key, Priv-SG, Final-VPC, Priv-Subnet - SSHed in via Jumpbox

Connection ✅ 

IP -- 10.10.15.60 ✅ 

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/4c6fa3d3-e322-4ab1-a0c0-9d5c6b889530)


### Step Five: Configure security groups

Public:

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/c5bc1b9e-86f3-4a7b-a0ef-8b310955873c)

Private:

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/91ae65d2-68a6-4ba1-a1f8-1cbf848af869)


### Step Six: NOTE: Also add a NAT-Gateway Instance in your Public Subnet

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/4246a9fd-a347-4c89-9223-e80e360f0ad6)

Edit Priv Route Table

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/d4c52e28-a9c9-47ba-ac08-577f6516defa)

Elastic IP Set for Jump Box and Web

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/bd4507b2-f997-4f22-af5b-42f41453750c)


### Step Seven:  Configure EC2-Web and EC2-MySQL as a LAMP Stack (can find lots of simple config guides online)

Updates

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/af064ed6-1f44-42dd-a6b2-7a56d0cdbbc7)

Install MySQL

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/759f5d2c-b6db-467f-aa07-f2cccce25cfb)

Set Up for Wordpress (password censored)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/c1043417-b549-4caf-b735-410f0d5548aa)

Install WordPress on Web and edit the Conf file:

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/264775ff-33dd-4a7c-8c1f-7d03d2c16827)

Open it and Check if it works

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/4c08a827-e177-4e62-9542-ced7f1ffda5f)

Nope

Start the MySQL service and it will actually connect

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/a38a426f-f00e-4522-8bf5-aca5f3616642)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

Web Server (pub subnet) - successful netcat to Database Server on tcp/3306

Jump Box (pub subnet) - Unsuccessful netcat to Database server on tcp/3306

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/0be55e9b-0656-4ac7-8e3a-2e8d2bb908d0)


Jump box to database server - successful ssh

Web server to Database server - unsuccessful ssh

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/a21aa30d-88f5-4006-a6dd-ff0c50a8bee4)


(screenshots of security groups and or NACLs should show that the rules are correct)

Taken during creation above

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A