# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

This lab walks you through using the Elastic Load Balancing (ELB) and Auto Scaling services to load balance and automatically scale your infrastructure.

Elastic Load Balancing automatically distributes incoming application traffic across multiple Amazon EC2 instances. It enables you to achieve fault tolerance in your applications by seamlessly providing the required amount of load balancing capacity needed to route application traffic.

Auto Scaling helps you maintain application availability and allows you to scale your Amazon EC2 capacity out or in automatically according to conditions you define. You can use Auto Scaling to help ensure that you are running your desired number of Amazon EC2 instances. Auto Scaling can also automatically increase the number of Amazon EC2 instances during demand spikes to maintain performance and decrease capacity during lulls to reduce costs. Auto Scaling is well suited to applications that have stable demand patterns or that experience hourly, daily, or weekly variability in usage.  

By the end of this lab, you will be able to:

- Create an Amazon Machine Image (AMI) from a running instance.

- Create a load balancer.

- Create a launch template and an Auto Scaling group.

- Automatically scale new instances 

- Create Amazon CloudWatch alarms and monitor performance of your infrastructure.

## Steps from the process
**Walkthrough the process of the lab**

### Task 1: Create an AMI for Auto Scaling

In this task, you will create an AMI from the existing Web Server 1. This will save the contents of the boot disk so that new instances can be launched with identical content.

 - Navigate to EC2 instances and create an image of the WebServer1

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/259aff20-9a08-467c-bcd6-77f20e03eddf)


### Task 2: Create a Load Balancer
In this task, you will first create a target group and then you will create a load balancer that can balance traffic across multiple EC2 instances and Availability Zones.

  - Navigate to Target Groups within EC2 and create a target group

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/a5910e4a-f875-4df2-87dd-c22a91434685)

  - Navigate to Load Balancers within EC2 and create a load balancer

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/c4cbb2ad-3937-48ba-bd2c-4130a387f385)

### Task 3: Create a Launch Template and an Auto Scaling Group

In this task, you will create a launch template for your Auto Scaling group. A launch template is a template that an Auto Scaling group uses to launch EC2 instances. When you create a launch template, you specify information for the instances such as the AMI, the instance type, a key pair, and security group.

  - Navigate to Launch Templates within EC2 and create a launch template

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/10be0ea1-4fba-45c0-879b-9f06b339e397)

  - Select the instance and navigate to Actions > Create Auto Scaling Group

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/0a1d7a9f-1018-4bbf-9c4c-482043ed382d)

### Task 4: Verify that Load Balancing is Working

  - Check Instances

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/885b07d8-bed8-47c8-a07d-f81c2b98ce35)

  - Check Target Groups

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/60211b30-c6ad-4087-9a7a-578a3f76a4c6)

  - Check Load Balancers
![image](https://github.com/dthomsen116/SYS-360/assets/71229951/ff39c1ac-b542-4efc-977f-038d18825a81)

### Task 5: Test Auto Scaling

You created an Auto Scaling group with a minimum of two instances and a maximum of six instances. Currently two instances are running because the minimum size is two and the group is currently not under any load. You will now increase the load to cause Auto Scaling to add additional instances.

  - Check CloudWatch Alarms

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/8a8b7ce5-f863-4182-8761-8b818ce977b5)

  - Load Test

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/83ac3760-67e3-4acc-967d-4863ff435f6c)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/58aa1d37-55c2-4001-bd51-5df484fcb518)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/21a36351-9811-449a-a603-bb8714579e8f)


### Task 6: Terminate Web Server 1

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/5eba15ed-6d1d-4495-891c-708552579b29)





## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A