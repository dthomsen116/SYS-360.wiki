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

### **Step 1: Enable TLS on the server**

- Launch EC2 Amazon Linux Instance

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/c365133a-887c-4fcd-9574-d279e5055b05)

- Update, Install and enable HTTPD
```bash
[ec2-user ~]$ sudo yum update -y 
[ec2-user ~]$ sudo yum install httpd
[ec2-user ~]$ sudo systemctl start httpd && sudo systemctl enable httpd
[ec2-user ~]$ sudo systemctl is-enabled httpd
```

- Install mod_ssl

```bash
[ec2-user ~]$ sudo yum install -y mod_ssl
```

- Make a dummy cert/key for testing

```bash
[ec2-user ~]$ cd /etc/pki/tls/certs
[ec2-user ~]$ sudo ./make-dummy-cert localhost.crt
[ec2-user ~]$ sudo vim ssl.conf
```
- Comment out the following line
'SSLCertificateKeyFile /etc/pki/tls/private/localhost.key'

- Restart services
```bash
[ec2-user ~]$ sudo systemctl restart httpd

```

- Connect to the server

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/5f884341-2d78-4044-b1fa-295a1ea9f12f)

### Step 2: Test and harden your TLS Server

- Test the Server at https://www.ssllabs.com/ssltest/

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/44ffc6e4-811a-4aab-9f59-8af84e921d9c)

- Make a new SSL Conf

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/59f8cfc7-4491-4dcb-8bdd-7352f903ed86)


```bash
comment out #SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5
[ec2-user ~]$ yum list installed | grep httpd 
[ec2-user ~]$ yum list installed | grep openssl
```

- Test again

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/cdca4fc2-9839-4572-8868-f292c415dbeb)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A