# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

In this lab, you will learn how to use the AWS Config service to monitor changes to specific resources in your AWS account. You will discover how to use the service to identify changes that could be a security concern, such as a user modifying an Amazon Elastic Compute Cloud (Amazon EC2) security group. Furthermore, you will then gain practical experience by integrating AWS Config with AWS Lambda to automatically remediate specific security incidents of concern.

 

After completing this lab, you should be able to do the following:

  - Explain how to use AWS Identity and Access Management (IAM) roles to grant AWS services access to other AWS services.
  - Enable AWS Config to monitor resources in an AWS account.
  - Create a Lambda function and import function code.
  - Create and enable a custom AWS Config rule that uses a Lambda function.
  - Test the behavior of an AWS Config rule to ensure it's working as intended.
  - Analyze Amazon CloudWatch logs to audit when AWS Config rules are invoked.

## Steps from the process
**Walkthrough the process of the lab**

### Task 1: Examining and updating IAM roles

- Navigate to Roles and AwsConfigRoles
- Add permissions >> Attach policies

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/58233c30-2d6f-494f-a6e2-f5ad7e2532ce)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/666136d0-fc23-4e97-b606-b99786f9651c)

### Task 2: Setting up AWS Config to monitor resources

Navigate to AWS Config and Get Started for setup

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/ab4c9dd1-b149-45c2-a7c3-785ffe1eaa0c)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/dee90911-b9f1-4e6a-a6bd-c657776d79c5)

### Task 3: Modifying a security group that AWS Config monitors

Edit security rules

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/b87b685e-3c99-4f1c-b161-fe8d3ef3cd55)

### Task 4: Creating and running an AWS Config rule that calls a Lambda function

Create Lambda Function

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/de291160-72bb-4595-82a2-71b4d5917243)

Configure the function
 > Edit Handler to `awsconfig_lambda_security_group.lambda_handler`
 > Upload Lambda code

Create a new AWS Config Rule to invoke Lambda function

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/b17af950-94d6-4a2e-a6ca-3ed2d16fd750)


### Task 5: Revisiting the security group configuration

Lots of observations!

### Task 6: Using CloudWatch logs for verification

Check Cloutwatch Errors

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/97a752a3-f4ed-4782-b3c1-bb71e25e954d)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A