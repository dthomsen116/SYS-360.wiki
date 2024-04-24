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
1. Create Web Server AMI
  - Launch an Amazon Linux Instance (T2-micro)
  - Connect via SSH

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/b0fade74-85fa-466a-a87d-361ca0b94426)


  - Install httpd 
  - Create an index.html file in /var/www/html. (can just be a text file with your name and SYS-360)
  - Start httpd and verify you can view page (may need to update Security Group to allow HTTP)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/0d886afa-f164-4e0b-b5ad-7d712f3f8625)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/b9e71e6a-eb53-473b-8940-9952e43ce3e3)

  - Create a Amazon Machine Image from the Instance (and call it something you will remember)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/e28b038f-16ad-4cfa-b15e-e740f37424a8)

  - Terminate Instance

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/4342c477-36ff-4fcd-b514-f3f334f7390e)


2. Create Launch Template
  - Use your AMI
  - T2-micro for Instance Type
  - Networking: You need to make sure that your VPC, subnets, and security group are all set correctly.
  - NOTE: Must select 2 subnets in same VPC, but different Zones

## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A