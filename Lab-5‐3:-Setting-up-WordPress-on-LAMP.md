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

### Step 1: Install WordPress and Download Installation Package

```bash
$ wget https://wordpress.org/latest.tar.gz
$ tar -xzf latest.tar.gz
```

### Step 2: Create MySQL Database and User for WordPress

```bash
# Start Database Server
$ sudo systemctl start mariadb

# Log in to MySQL Server
$ mysql -u root -p

# Create User and Password
$ CREATE USER 'wordpress-user'@'localhost' IDENTIFIED BY 'your_strong_password';

# Create Database
$ CREATE DATABASE `wordpress-db`;

# Grant Privileges
$ GRANT ALL PRIVILEGES ON `wordpress-db`.* TO "wordpress-user"@"localhost";

# Flush Privileges and Exit
$ FLUSH PRIVILEGES
$ exit
```

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/4fdacd4b-7fae-48e7-978f-7b812aebefea)


### Step 3: Create and Edit wp-config.php File

```bash
$ cp wordpress/wp-config-sample.php wordpress/wp-config.php
$ nano wordpress/wp-config.php
# Edit DB_NAME, DB_USER, DB_PASSWORD, and set Authentication Unique Keys and Salts
# Save and exit
```

### Step 4: Install WordPress Files under Apache Document Root
```bash
$ cp -r wordpress/* /var/www/html/
```

### Step 5: Allow WordPress Permalinks
```bash
$ sudo vim /etc/httpd/conf/httpd.conf
# Change AllowOverride None to AllowOverride All in the specified <Directory> section
# Save and exit
```

Step 6: Install PHP GD Library (for image modification)
```bash
$ sudo yum install php-gd
$ sudo yum list installed | grep php  # Verify installed version
```

Step 7: Fix File Permissions for Apache
```bash
$ sudo chown -R apache /var/www
$ sudo chgrp -R apache /var/www
$ sudo chmod 2775 /var/www
$ find /var/www -type d -exec sudo chmod 2775 {} \;
$ find /var/www -type f -exec sudo chmod 0664 {} \;
$ sudo systemctl restart httpd
```

Step 8: Run WordPress Installation Script
```bash
$ sudo systemctl enable httpd && sudo systemctl enable mariadb
$ sudo systemctl status mariadb  # Verify database server
$ sudo systemctl status httpd    # Verify Apache web server

# If services are not running, start them
$ sudo systemctl start mariadb
$ sudo systemctl start httpd

# Open WordPress installation script in web browser and provide required information
```
> ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/06e48fc0-e118-4b77-8cee-4ac622eddc1a)

> ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/a784ec69-87c0-4632-87e8-37cfb4093863)

> **URL: `http://ec2-54-236-85-143.compute-1.amazonaws.com/wp-admin/`**

## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A