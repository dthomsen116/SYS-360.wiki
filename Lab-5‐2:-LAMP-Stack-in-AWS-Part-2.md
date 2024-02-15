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


### Step 3: Secure the database server

1. Start the MariaDB server.

   ```bash
   [ec2-user ~]$ sudo systemctl start mariadb
   ```
- Run mysql_secure_installation.

    ```bash
    [ec2-user ~]$ sudo mysql_secure_installation
    ```

    ```bash
    [ec2-user ~]$ sudo systemctl enable mariadb 
    ```

    ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/827d23b4-ae9f-4fbb-9936-0e87c6ede063)

### Step 4: Install phpMyAdmin

Install the required dependencies.

```bash
[ec2-user ~]$ sudo yum install php-mbstring -y
```

Restart Apache.

```bash
[ec2-user ~]$ sudo systemctl restart httpd
```

Restart php-fpm.

```bash
[ec2-user ~]$ sudo systemctl restart php-fpm
```
Navigate to the Apache document root at /var/www/html.

```bash
[ec2-user ~]$ cd /var/www/html
```

Download the latest phpMyAdmin release from [phpMyAdmin Downloads](https://www.phpmyadmin.net/downloads).

```bash
[ec2-user html]$ wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz
```

Create a phpMyAdmin folder and extract the package into it.

```bash
[ec2-user html]$ mkdir phpMyAdmin && tar -xvzf phpMyAdmin-latest-all-languages.tar.gz -C phpMyAdmin --strip-components 1
```

Delete the phpMyAdmin-latest-all-languages.tar.gz tarball.

```bash
[ec2-user html]$ rm phpMyAdmin-latest-all-languages.tar.gz
```
(Optional) If the MySQL server is not running, start it now.

```bash
[ec2-user ~]$ sudo systemctl start mariadb
```

In a web browser, access the phpMyAdmin installation using the URL:


`http://my.public.dns.amazonaws.com/phpMyAdmin`

Ensure successful login with the root user name and the MySQL root password.


> ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/3cf753a8-fcaa-4fb5-930e-4a5d6518be50)

> ![image](https://github.com/dthomsen116/SYS-360/assets/71229951/48b6a94a-e5c5-45a2-9c66-a4d744947068)



## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

Changed password in the gui to use Random-gen as it is a public facing interface

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A