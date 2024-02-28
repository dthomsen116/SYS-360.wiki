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

# Worked with [Oliver-Mustoe](https://github.com/Oliver-Mustoe)

# Lab Outline: Setting up and Accessing WordPress on Amazon Lightsail

## Step 1: Create a WordPress instance in Lightsail
Complete the following steps to set up a WordPress instance on Amazon Lightsail.

- a. Sign in to the Lightsail console.
- b. On the Instances tab, choose Create instance.
- c. Select AWS Region and Availability Zone.
- d. Choose instance image: Linux/Unix, Blueprint: WordPress.
- e. Choose an instance plan.
- f. Enter a name for your instance and choose Create instance.

![1](https://github.com/dthomsen116/SYS-360/assets/71229951/e32ade2c-3dd8-4441-b51c-8981e95098aa)
![2](https://github.com/dthomsen116/SYS-360/assets/71229951/dc631799-53c5-429c-ae2a-26533cd19370)
![3](https://github.com/dthomsen116/SYS-360/assets/71229951/e952a6c4-678f-4921-855c-261dbbbf31c6)


## Step 2: Connect to your instance via SSH and get the WordPress password
Follow these steps to connect to your instance and retrieve the default application password.

- a. On the Instances tab, choose the SSH quick-connect icon for your WordPress instance.
- Too many people using it at the time of completion so we utilized [AWS Cloudshell](https://lightsail.aws.amazon.com/ls/webapp/us-east-1/instances/TeamToo-SYS360/connect)

![4](https://github.com/dthomsen116/SYS-360/assets/71229951/0157e6b9-fc2d-40b8-a52e-24955c3b8927)
![6](https://github.com/dthomsen116/SYS-360/assets/71229951/efb62668-994e-4c92-8ce4-6310787a7100)
![7](https://github.com/dthomsen116/SYS-360/assets/71229951/8a88bee2-10b8-45e8-b0f9-d9d17e2c6c95)

## Step 3: Sign in to the administration dashboard of your WordPress website
Now that you have the password, follow these steps to sign in to the administration dashboard.

- a. In a browser, go to: `http://PublicIpAddress/wp-login.php`.
- b. Log in with Username: user, Password: [Default Password].
- c. You are now signed in to the administration dashboard.

![9](https://github.com/dthomsen116/SYS-360/assets/71229951/4251b4c5-32e5-4463-bfce-1d6283105501)
![10](https://github.com/dthomsen116/SYS-360/assets/71229951/6021b939-b4b6-4d63-b4b3-99a447039b3f)


## Step 4: Create a Lightsail static IP address and attach it to your WordPress instance
Set up a static IP to maintain a consistent address for your WordPress instance.

- a. On the Instances tab, choose your running WordPress instance.
- b. Choose the Networking tab, then Create static IP.
- c. Select the WordPress instance from the dropdown.
- d. Name your static IP and choose Create.

![13](https://github.com/dthomsen116/SYS-360/assets/71229951/85d13850-c3ac-455e-b54c-813306f77ba8)

## Step 5: Add a post to your WordPress site
Demonstrate accessibility by adding a post to your WordPress site.

![14](https://github.com/dthomsen116/SYS-360/assets/71229951/45ff2223-7952-4729-8d46-5bd8647b129f)



## Submission:
Include a screenshot of the running Lightsail WordPress instance and the custom post. Mention team member names. Limit one submission per team.

## Step 6: Clean up
a. On the Instances tab, choose the ellipsis (⋮) icon next to the WordPress instance.
b. Choose Delete, then confirm with Yes.



## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A