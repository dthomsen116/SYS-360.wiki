# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

In this lab, you will update your LAMP Server so that it is using a certificate issued by a Certificate Authority (Let's Encrypt) instead of one that is self-signed.

The "Let's Encrypt" Certificate Authority is the centerpiece of an effort by the Electronic Frontier Foundation (EFF) to encrypt the entire internet. In line with that goal, Let's Encrypt host certificates are designed to be created, validated, installed, and maintained with minimal human intervention.

The automated aspects of certificate management are carried out by a software agent running on your web server. After you install and configure the agent (aka Certbot), it communicates securely with Let's Encrypt and performs administrative tasks on Apache and the key management system.

## Steps from the process
**Walkthrough the process of the lab**

### Step 1 - Acquire a Sub-Domain to use for your server  (using DuckDNS)

- Acquire DuckDNS domain

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/a7fed98c-4310-44e9-b085-fd0a6a29db10)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/24c0cdd3-d934-48fc-b0bd-54c52cffa38f)

### Step 2 - Use Certbot to acquire a certificate for your server

```bash
[ec2-user ~]$ cd /home/ec2-user
[ec2-user ~]$ sudo wget -r --no-parent -A 'epel-release-*.rpm' https://dl.fedoraproject.org/pub/epel/7/x86_64/Packages/e/
[ec2-user ~]$ sudo yum-config-manager --enable epel*
[ec2-user ~]$ sudo yum install -y certbot python2-certbot-apache
```

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/5041287f-7112-466c-85ef-c33d98a9edbe)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/6c22a28f-4552-4a88-ae4c-afdb78367e95)




## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A