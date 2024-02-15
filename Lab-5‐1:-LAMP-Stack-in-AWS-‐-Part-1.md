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

## Step 1: Prepare the LAMP server

### Prerequisites
- Access the AWS Console through the AWS Educate Learner Lab
- Launch a new "free-tier" instance using Amazon Linux 2 image
  - Use your Security Group and Key Pair

### To prepare the LAMP server
1. Connect to your instance via SSH.
2. Update software packages on your instance:
    > ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/003f2a52-7a11-4be5-857d-b76a63d0119e)
    
    > Created the instance again using Amazon Linux 2
3. Install LAMP repositories:
    ```bash
    [ec2-user ~]$ sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2
    ```    
4. Install Apache web server, MariaDB, and PHP:
    ```bash
    [ec2-user ~]$ sudo yum install -y httpd mariadb-server
    ```
5. Start Apache web server:
    ```bash
    [ec2-user ~]$ sudo systemctl start httpd
    ```
6. Enable Apache to start at each system boot:
    ```bash
    [ec2-user ~]$ sudo systemctl enable httpd
    ```
7. Add security rule to Security Group for inbound HTTP connections (port 80).
8. Test the web server by entering the public DNS address in a web browser.
    > ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/7ebef83e-06c4-4605-ab12-6bcebd755ca0)

### Set File Permissions
1. Add user to the apache group:
    ```bash
    [ec2-user ~]$ sudo usermod -a -G apache ec2-user
    ```
2. Log out and log back in to pick up the new group, then verify membership:
    ```bash
    [ec2-user ~]$ exit
    [ec2-user ~]$ groups
    ```
3. Change group ownership of /var/www and its contents:
    ```bash
    [ec2-user ~]$ sudo chown -R ec2-user:apache /var/www
    ```
4. Set directory permissions and group ID:
    ```bash
    [ec2-user ~]$ sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;
    ```
5. Set file permissions:
    ```bash
    [ec2-user ~]$ find /var/www -type f -exec sudo chmod 0664 {} \;
    ```
6. Proof of DNS working:
    > ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/90b93f32-df56-49f7-b04e-bf1df10c731f)

## Step 2: Test your LAMP server

### Test PHP File Creation
1. Create a PHP file in the Apache document root:
    ```bash
    [ec2-user ~]$ echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php
    ```
2. In a web browser, type the URL of the file to see the PHP information page.
  
> ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/afd1f82b-7820-4c7d-bd50-790092a738b7)

### Clean Up
- Delete the phpinfo.php file:
    ```bash
    [ec2-user ~]$ rm /var/www/html/phpinfo.php
    ```

## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A