# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**
```md
In this step, you'll use the Amazon VPC service in the Amazon VPC console to create a VPC. We will set up the following:

- Create a VPC with a /16 IPv4 CIDR block (a network with 65,536 private IP addresses).

- Attach an internet gateway to the VPC.

- Create a size /24 IPv4 subnet (a range of 256 private IP addresses) in the VPC.

- A custom route table, and associates it with your subnet, so that traffic can flow between the subnet and the internet gateway.
```

## Steps from the process
**Walkthrough the process of the lab**

### Step 1: Create a VPC using the Your VPC menu

- VPC Services

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/6e85e954-efaa-4e94-a0e9-d7c8c6b24353)

- Create VPC

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/70a1a949-e501-49d8-bb81-2b3777c32c10)

- New VPC
![image](https://github.com/dthomsen116/SYS-360/assets/71229951/54e91161-1c0f-4214-9990-4662fa6a2fa6)

### Step 2. View information about your VPC

- In the navigation pane, choose Subnets. The console displays the subnet that was created when you created your VPC. You can identify the subnet by its name in Name column, or you can use the VPC information that you obtained in the previous step and look in the VPC column.

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/155b591b-2348-4a07-8f16-0867f8d9bf2a)


- In the navigation pane, choose Internet Gateways. You can find the internet gateway that's attached to your VPC by looking at the VPC column, which displays the ID and the name (if applicable) of the VPC.

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/282d17ef-7f89-476c-a6d4-69ac5c63aad7)

- In the navigation pane, choose Route Tables. There are two route tables associated with the VPC. Select the custom route table (the Main column displays No), and then choose the Routes tab to display the route information in the details pane:

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/554a9ce2-9598-49c1-abbd-e426cc3df52e)

- Running instance on VPC

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/06954884-a8b1-4c31-a1cc-e43402c43127)


## Step 4: Create an Elastic IP

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/d4021c81-0b02-4317-9870-8dd011a4439d)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/f1434749-f142-4c13-b9b5-71d93b66c5e7)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/34ef26f5-acde-4df6-b1fb-b7f273e1a4f6)

### Step 5: Configure a Web Service and Connect

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/81eaa497-229e-4fed-8c7d-7852e8a0eb9b)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/dc5f00de-3875-4fd7-80e2-7ffe0e88b06e)
(Used NGINX instead)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/126d4c25-3ff9-4660-9cff-8915915d107f)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

The link I was unable to find: https://www.duckdns.org

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A