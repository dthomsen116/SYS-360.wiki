**Step 3: Secure the database server**

1. Start the MariaDB server.

   ```bash
   [ec2-user ~]$ sudo systemctl start mariadb
Run mysql_secure_installation.

bash
Copy code
[ec2-user ~]$ sudo mysql_secure_installation
When prompted, type a password for the root account. Press Enter if no password is set.

Type Y to set a password, and type a secure password twice. Make sure to store this password securely.

Type Y to remove the anonymous user accounts.

Type Y to disable the remote root login.

Type Y to remove the test database.

Type Y to reload the privilege tables and save your changes.

Set the MariaDB server to start at every boot.

bash
Copy code
[ec2-user ~]$ sudo systemctl enable mariadb
Step 4: Install phpMyAdmin

Install the required dependencies.

bash
Copy code
[ec2-user ~]$ sudo yum install php-mbstring -y
Restart Apache.

bash
Copy code
[ec2-user ~]$ sudo systemctl restart httpd
Restart php-fpm.

bash
Copy code
[ec2-user ~]$ sudo systemctl restart php-fpm
Navigate to the Apache document root at /var/www/html.

bash
Copy code
[ec2-user ~]$ cd /var/www/html
Download the latest phpMyAdmin release from [phpMyAdmin Downloads](https://www.phpmyadmin.net/downloads).

bash
Copy code
[ec2-user html]$ wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz
Create a phpMyAdmin folder and extract the package into it.

bash
Copy code
[ec2-user html]$ mkdir phpMyAdmin && tar -xvzf phpMyAdmin-latest-all-languages.tar.gz -C phpMyAdmin --strip-components 1
Delete the phpMyAdmin-latest-all-languages.tar.gz tarball.

bash
Copy code
[ec2-user html]$ rm phpMyAdmin-latest-all-languages.tar.gz
(Optional) If the MySQL server is not running, start it now.

bash
Copy code
[ec2-user ~]$ sudo systemctl start mariadb
In a web browser, access the phpMyAdmin installation using the URL:

vbnet
Copy code
http://my.public.dns.amazonaws.com/phpMyAdmin
Ensure successful login with the root user name and the MySQL root password.

SUBMIT: Screenshot showing successful PHP MyAdmin Login