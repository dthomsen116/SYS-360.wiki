# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

This lab walks you through AWS Virtual Private Cloud (VPC) creation from scratch. In this lab, we will create a VPC without using VPC Wizard. We will create our own public and private subnets. Along with that, we will be configuring Route tables.

## Steps from the process
**Walkthrough the process of the lab**

### Create a VPC

- Used (`10.1.0.0/16`) instead as I created a 10.0.0.0 VPC previously and I would like to prevent overlap if possible. 

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/e0856ad0-4b77-4579-8ee2-737f53ceede8)


### Create a Public and Private Subnet

- VPC > Subnet

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/a35b864f-d2cd-44d9-aa47-da563cb7587a)


### Create and configure Internet Gateway

- VPC > Internet Gateways > Create > Actions > Attach to VPC

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/08de8962-e641-4dee-ae56-295e08538752)

### Create Priv/Pub Route Tables

- VPC > Route Tables > Create

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/238aa4c0-61c9-4e60-b199-3b973575d284)

### Associate the public subnet to the public route table (same w/ priv)

- Select Subnet > Subnet Associations > Edit

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/feb8b275-35cd-4fb8-b545-6c62e651fcfa)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/8bdf002d-0541-4052-8a4c-a4bf5c4ae237)


### PublicRouteTable: Add a route to allow Internet traffic to the VPC.

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/62ffb16f-5318-4710-81a3-497987dcf6ac)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/119940ab-8a36-4f53-b972-c54031779b2f)


### Create EC2 Instances on the Subnets:

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/f19112c0-c223-4eaf-9744-e09e8fa348dc)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/8541b07b-479d-4936-ad31-8fdfa7db64bc)


### SSH into the Public instance

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/96e8d973-ed3a-4d78-b791-2e4bc5e2b1b9)

- SCP the Key over to SSH into the Priv instance

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/8058a406-1c91-46b0-b59c-842f42262ab4)

- SSH into the Priv instance

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/da9d33cf-8a23-4c59-8b3e-3bfec9122216)

### Ping test

- Public should be able to ping out, Priv shouldnt.

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/4bd83bcc-a4ff-488a-a8d8-fffd51dbbe05)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A