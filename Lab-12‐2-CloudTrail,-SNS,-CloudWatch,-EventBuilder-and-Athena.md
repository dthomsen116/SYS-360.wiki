# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

AWS CloudTrail is an AWS service that helps you enable governance, compliance, risk auditing and operational auditing of your AWS Account. Actions taken by a Principal (User, Role or AWS Service) are recorded as events in CloudTrail. To learn more about AWS CloudTrail you can click on this [link](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html). Documentation on creating a Trail via the Console is located [here](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html#creating-a-trail-in-the-console). We will highlight the steps below.

## Steps from the process
**Walkthrough the process of the lab**

### Step 1: Create a Trail in CloudTrail

- Create Cloudwatch log group

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/b615d022-eff4-4d82-a47a-a8abb1a46404)

- Create Cloudtrail 

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/8b0ce44d-5e28-4b41-82cc-d5643dc32377)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/803cf027-0fbb-477d-a10f-2ef1af297224)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/de214fd3-3fe2-4c57-b39d-44fde3e74b24)

### Step 2: Create CloudWatch Alarms for Security and Network related API activity

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/f48aaa8e-4139-491d-b3bb-367ae7599967)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/4a91d9af-165a-4c50-8a55-994a384ab3f6)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/3344cfe4-60b8-4c8f-9e5a-0020525b9601)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/9223f714-eab8-434c-941a-d21f4a03b0f1)

### Step 3: ALERTING

- Create Event Bridge Alerts

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/6ede8b94-9802-4485-8d3c-b25d9547ce52)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/e3e16963-3962-48f9-98be-f4111f94afc0)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/040f1993-db87-42a7-93a4-da732be5ff66)

- Failed User Creation:

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/7b5bd84f-9aa4-413d-89e1-52c7b3e115de)

- Log: 

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/444355f5-1197-45af-beb7-5327a5c31f8e)

- Create another Rule:

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/3d6304d9-cf16-4eb8-90b8-74ae4d3f1a66)

- Athena

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/c539e4fa-7c0c-46db-88da-57513ef04ed2)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/7db4a769-c323-4a37-abba-d75673ccccfc)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/c8d49d0a-bd56-489f-9a48-01f8bcc4f51e)

- Bucket Email:

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/873acc42-8951-4365-a575-7eb6e271c5e3)

## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/748072a8-ce3c-4710-bfef-41f2943f90c4)

- Log group not specified properly

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A