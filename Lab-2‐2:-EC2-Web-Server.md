# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

In this lab, you will launch an instance in AWS, set it up as a web server, configure an additional SSH user, and allow connections to the web page.

## Steps from the process
**Walkthrough the process of the lab**

1. Create an Instance.
> ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/c06d8aea-e57f-4952-a2e2-a9de0e6275c2)

2. Create and Setup a webserver
> ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/2abf79da-2016-460e-a8da-20f2088501ca)

3. Customize the home page
> ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/69fcc5cb-55e4-4646-b7a2-11d76b6fb17e)

4. Make an Password-SSH unprivileged user

> - add the user via user add

> - edit /etc/ssh/sshd_config to allow PasswordAuthentication

> ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/d263c9b7-7923-4498-9914-a6713e451041)

> - restart sshd using systemctl

> - SSH in as the new user without a keypair

> ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/5dec8616-7d68-46df-b1fd-018e359e7074)

5. Terminate Instance

> ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/d5a0085e-ea2c-4bdc-ba04-869b2d160ea2)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A