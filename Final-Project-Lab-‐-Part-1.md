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

### Step Four: Create Instances




### Step Five: Configure security groups



### Step Six: NOTE: Also add a NAT-Gateway Instance in your Public Subnet



### Step Seven:  Configure EC2-Web and EC2-MySQL as a LAMP Stack (can find lots of simple config guides online)



## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A