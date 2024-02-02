# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

In this lab - you will

- install and configure the AWS CLI tools
- Launch an AWS EC2 Instance from the CLI
- Connect to instance
- Terminate instance


## Steps from the process
**Walkthrough the process of the lab**

1. Gather important information such as key pair, security group, and AMI-ID

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/386a15c6-d63f-4824-9380-9e4cbc084a80)

2. Use CLI to start an instance:

`aws ec2 run-instances --image-id ami-0c7217cdde317cfec --count 1 --instance-type t2.micro --key-name 'Dave Laptop' --security-groups Dave_SG_USEAST --region us-east-1`

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/571f4760-587f-44ec-b9af-de9610f8ff39)

3. Connect to the instance:

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/af25ac33-8606-49f1-8b6f-bad9e90775e5)

4. Terminate the Instance

`aws ec2 describe-instances` to view id

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/7f0e8d7b-6dba-45b9-89e5-14281a024d01)




## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

N/A

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A