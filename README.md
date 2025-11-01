### Deploy WordPress with Remote MySQL on Two Red Hat EC2 Instances


Professional step-by-step README that strictly follows the project instruction you shared. Uses placeholder credentials (myuser / mypass) and screenshot placeholders.
Fully documented WordPress deployment using separate Web + DB servers on AWS with LVM, SELinux, Apache, and MySQL 8.

## Table of Contents

1. Project Summary
2. Architecture
3. Part A — Web Server LVM Setup
4. Part B — DB Server LVM Setup
5. Part C — Install WordPress
6. Part D — Install MySQL
7. Part E — DB Configuration & Testing
8. Screenshots
9. Conclusion

## Project summary

This repo documents the final, working steps to deploy WordPress on a Web Server EC2 (Red Hat) and connect it to a remote MySQL DB Server EC2 (Red Hat). The storage subsystem uses LVM across attached EBS volumes, Apache, PHP, and MySQL 8.0. All commands below are the ones that were executed to reach a working state.

![3-architecture-diagram](images/3-architecture-diagram.png)

![3-architecture-meaning](images/3-architecture-meaning.png)

### Prerequisites

 AWS account  
 Basic Linux command-line knowledge  
 SSH key pair  
 Two EC2 instances (Red Hat 9) in same VPC/AZ  
 Security group rules for ports 22, 80, 3306

### How to Reproduce

1. Launch 2 Red Hat EC2 instances in same VPC/AZ  
2. Attach EBS volumes as listed  
3. Follow Part A → Part E in order  
4. Open http://<Web-Public-IP>/wordpress and complete setup  

### Placeholders
You have created two Red Hat EC2 instances in the same AZ. You attached the EBS volumes as instructed: 

Web server: 3 × 10 GiB (expected device names: /dev/xvdf, /dev/xvdg, /dev/xvdh) 

DB server: 2 × 10 GiB (expected device names: /dev/xvdf, /dev/xvdg) You have SSH access to both servers.

Web server private IP: 172.31.24.92 (replace with your actual private IP)

DB server private IP: 172.31.24.65 (replace with your actual private IP)

Public access to WordPress via http://<Web-Server-Public-IP>/wordpress/

Database credentials used in the repo: DB_NAME=wordpress, DB_USER=myuser, DB_PASSWORD=mypass

All commands run as a user with sudo privileges.


## Part A — Web Server: Storage setup (LVM)

Per instruction: 3 × 10 GiB EBS attached to the Web EC2 (expected devices /dev/xvdf, /dev/xvdg, /dev/xvdh).

1. Inspect block devices and existing mounts

```
sudo lsblk
sudo df -h
```
![01-lsblk-webserver.png](images/01-lsblk-webserver.png)

2. Create a single GPT partition on each device (repeat for /dev/xvdf, /dev/xvdg, /dev/xvdh)
```
sudo gdisk /dev/xvdf
```
# In gdisk: n (new) -> accept defaults -> set type to 8E00 (Linux LVM) if prompted -> w (write) -> yes
# Repeat for /dev/xvdg and /dev/xvdh

![02-lsblk-partitioning.png](images/02-lsblk-partitioning.png)

3. Verify partitions
```
lsblk
sudo lmdiskscan
```
![2-lsblk-after-partitioning.png](images/2-lsblk-after-partitioning.png)

4. Install LVM tools
```
sudo yum install lvm2 -y
```
![03-install-lvm2-packages.png](images/03-install-lvm2-package.png)

5. Make physical volumes
```
sudo pvcreate /dev/xvdf1
sudo pvcreate /dev/xvdg1
sudo pvcreate /dev/xvdh1
sudo pvs
```
![04-create-physical-volumes.png](images/04-create-physical-volumes.png)

6. Create a volume group webdata-vg
```
sudo vgcreate webdata-vg /dev/xvdf1 /dev/xvdg1 /dev/xvdh1
sudo vgs
```
![05-create-volume-group.png](images/05-create-volume-group.png)

7. Create logical volumes
```
sudo lvcreate -n apps-lv -L 14G webdata-vg
sudo lvcreate -n logs-lv -L 14G webdata-vg
sudo lvs
```
![06-create-logical-volumes.png](images/06-create-logical-volumes.png)

8. Format LVs
```
sudo mkfs -t ext4 /dev/webdata-vg/apps-lv
sudo mkfs -t ext4 /dev/webdata-vg/logs-lv
```

9. Create mountpoints and prepare for mounting
```
sudo mkdir -p /var/www/html
sudo mkdir -p /home/recovery/logs
```

10. Backup current /var/log (important data will be lost when you mount)
```
sudo rsync -av /var/log/ /home/recovery/logs/
```

11. Mount the LVs
```
sudo mount /dev/webdata-vg/apps-lv /var/www/html
sudo mount /dev/webdata-vg/logs-lv /var/log
```
![07-mount-logical-volumes.png](images/07-mount-logical-volumes.png)

12. Restore logs
```
sudo rsync -av /home/recovery/logs/ /var/log/
```

13. Make mounts persistent via **/etc/fstab** (use UUIDs) 

Get UUIDs:
```
sudo blkid
```
Edit /etc/fstab and add lines (replace <UUID-...> with actual UUIDs you got from blkid, remove quotes):
# UUID=<UUID-for-apps-lv>  /var/www/html  ext4  defaults  0 0
# UUID=<UUID-for-logs-lv>  /var/log       ext4  defaults  0 0

# paste lines, save
```
sudo vi /etc/fstab
```
Reload:
```
sudo mount -a
sudo systemctl daemon-reload
```
Verify:
```
df -h
lsblk
```
![08-LVM configuration.png](images/08-LVM%20configuration.png)


# Part B — Prepare the DB Server (storage + mount) Follow the same steps as Web server but create one LV db-lv and mount it to /db. 

Example (on DB server)

2 × 10 GiB attached to DB EC2 (expected /dev/xvdf, /dev/xvdg). Create one LV db-lv and mount it to /db.

# create partitions (repeat for /dev/xvdf and /dev/xvdg) with gdisk as above
```
sudo gdisk /dev/xvdf 
```
# new partition -> type 8E00 -> write
```
sudo gdisk /dev/xvdg 
```
# new partition -> type 8E00 -> write

```
sudo yum install lvm2 -y
sudo pvcreate /dev/xvdf1 /dev/xvdg1
sudo vgcreate database-vg /dev/xvdf1 /dev/xvdg1
sudo lvcreate -n db-lv -L 18G database-vg
sudo mkfs -t ext4 /dev/database-vg/db-lv
sudo mkdir -p /db
sudo mount /dev/database-vg/db-lv /db
```

# make persistent via blkid -> /etc/fstab
```
sudo blkid
```

# add to /etc/fstab: # UUID=<uuid-db-lv> /db ext4 defaults 0 0
```
sudo mount -a
```

Verify
```
df -h
lsblk
```

# Part C — Install WordPress on Web Server 

1. Update repo and install packages

```
sudo yum -y update
sudo yum -y install wget httpd php php-mysqlnd php-fpm php-json
```

2. Start and enable Apache

```
sudo systemctl enable httpd
sudo systemctl start httpd
sudo systemctl status httpd
```

3. Install additional PHP packages

```
sudo yum -y install php-opcache php-gd php-curl php-xml php-mbstring
sudo systemctl start php-fpm
sudo systemctl enable php-fpm
```

4. SELinux boolean

```
sudo setsebool -P httpd_execmem 1
sudo setsebool -P httpd_can_network_connect=1
```

5. Download and extract WordPress

```
cd /tmp
wget http://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz
sudo rm -rf latest.tar.gz
```

6. Copy WordPress to web root
```
sudo cp -R /tmp/wordpress /var/www/html/
```

7. Configure files & ownership 

# copy sample config and edit later

```
sudo cp /var/www/html/wordpress/wp-config-sample.php /var/www/html/wordpress/wp-config.php
```

Edit /var/www/html/wordpress/wp-config.php and set the database fields exactly like below (replace DB host with DB private IP):

/** The name of the database for WordPress */
define('DB_NAME', 'wordpress');
/** MySQL database username */
define('DB_USER', 'myuser');
/** MySQL database password */
define('DB_PASSWORD', 'mypass');
/** MySQL hostname (DB server private IP) */
define('DB_HOST', '172.31.24.65');

Security note: The placeholder mypass is used in this README. Replace with a secure password for production.

# set ownership and SELinux context

```
sudo chown -R apache:apache /var/www/html/wordpress
sudo chcon -t httpd_sys_rw_content_t /var/www/html/wordpress -R
sudo setsebool -P httpd_can_network_connect=1
```

8. Finalize and test from browser

Ensure Security Group for web server allows inbound 80/tcp (0.0.0.0/0 or your IP)

Visit http://<Web-Server-Public-IP>/wordpress/

Fill the WordPress installation page (site title, admin username, use non-root, and email). 
![09-wordpress-installation.png](images/09-wordpress-installation.png)
![10-installation.png](images/10-installation.png)


# Part D — Install MySQL on DB Server 

1. Install MySQL server

```
sudo yum update -y
sudo yum install mysql-server -y
```

2. Enable & start MySQL

```
sudo systemctl enable mysqld
sudo systemctl start mysqld
sudo systemctl status mysqld
```

Part E — Configure DB to work with WordPress 

1. Create database and user (on DB server) Open MySQL and run commands (replace <web-server-private-ip> with the actual private IP of your Web EC2 instance):

```
sudo mysql
```

```
CREATE DATABASE wordpress;
CREATE USER 'myuser'@'<Web-Server-Private-IP>' IDENTIFIED BY 'mypass';
GRANT ALL PRIVILEGES ON wordpress.* TO 'myuser'@'<Web-Server-Private-IP>';
FLUSH PRIVILEGES;
SHOW DATABASES;
EXIT;
```

Do not forget to open MYSQL port 3306 on DB Server EC2. For extra security, you shall allow access to the DB server ONLY from your Web Server's IP addresss, so in the inbound Rule configuration specify source as /32 

1. Install MYSQL client and test that you can connect from your Web Server to your DB server by using mysql-client

```
sudo yum install mysql
sudo mysql -u myuser -p -h <DB-Server-Private-IP-address>
```
# enter: mypass


2. Verify if you can successfully execute SHOW DATABASES; command and see a list of existing databases.
```
SHOW DATABASES; 
```
# should show wordpress


3. Try to access from your browser the link to your WordPress http://<Web-Server-Public-IP-Address>/wordpress/

![11-installation-successful.com](images/11-installation-succcessful.png)
![12-wordpress-login.png](images/12-wordpress-login.png)
![13-wordpress-successfully-loggedin.png](images/13-wordpress-successfully-loggedin.png)



# Conclusion

This project successfully demonstrated the full deployment of a 3-tier architecture WordPress solution using two Red Hat–based EC2 instances on AWS, one functioning as a Web Server and the other as a Database Server.

By completing the project, the following objectives were achieved:

Hands-on experience with Linux storage administration
Including the use of EBS volumes, gdisk, LVM (PV, VG, LV), filesystem formatting, and persistent mounting via /etc/fstab.

Separation of application and log data
Implementing best-practice storage layout using apps-lv for WordPress files and logs-lv for /var/log, improving maintainability and disaster recovery.

Deployment of a real-world web stack
Configured Apache, PHP, SELinux policies, and WordPress in compliance with Red Hat server hardening.

Remote database integration
Configured MySQL on a separate EC2 instance, allowing WordPress to connect securely via private IP over port 3306.

Security best practices applied
 Port 3306 restricted to the Web Server only
 SELinux configured instead of disabled
 LVM used for flexible storage scaling

Full validation of deployment
Connection confirmed via mysql-client, WordPress loaded successfully in browser, and database communication verified.
