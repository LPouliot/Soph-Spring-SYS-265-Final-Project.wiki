# Milestone 3

Docker01 is an Ubuntu VM that will connect to the row.local domain and will be hosting and deploying containerization with Docker. This guide will follow VM set up through Ubuntu, installation of docker, and containerization with a service following an example

VM Information: 
* Ubuntu
* IP 172.16.1.5/24
* Hostname docker01-row
* Gateway 172.16.1.2
* DNS 172.16.1.12
* Host backrow.local

***
## Docker01 Configuration 

First, login using the default credientals provided. For this VM, it would be:
* user - champuser
* pass - Ch@mpl@1n!22

Steps to add IP address, default gateway, and DNS server:
* Change directory to `/etc/netplan`
* Edit the file `00-installer-config.yaml` using vi or nano (sudo must be included)
* Include the following
  * Note: DHCP is a Client/Server protocol which allows network hosts to automatically receive an IP address allocation from a DHCP Server. We want to make our own so set it as false

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/b2d7ddc2-66b5-4051-81f7-ba14f5225c27)

To make sure that the netplan is applied correctly and there are no errors:
* `sudo netplan apply`

The hostname of the VM needs to be manually changed. Right now it says it's ubuntu, change that to docker01-row 
* `sudo vi /etc/hostname`
* Delete ubuntu and add docker01-row

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/9204de4d-e651-4659-adc9-ae3b50c3d103)


To add a sudo user, `adduser` will be used instead of useradd. This allows a home directory to be established:
* `sudo adduser row`
* To check what groups the user are in, `id row`
* For administrator, add the user into the adm group using, `sudo usermod -aG adm row`
* For Sudo, add the user into the sudo group using, `sudo usermod -aG sudo row`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/24b26284-78bb-4ec1-8645-d213832fbc56)

Enter the new row account and update cloud.cfg to save the new hostname:
* `su - row`
* `sudo vi /etc/cloud/cloud.cfg`
* Set prserve_hostname to true
* Save the file with `:wq`
* reboot the system using `sudo reboot`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/097b2e90-834a-42c0-82cd-4a363bffd5c5)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/b732f2a0-3878-46e8-9415-d12440304fde)

Add ocker01 VM to the DNS Manager in Mgmt01 VM. 
* Both forward and reverse lookup zones for DC01 or DC02 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/76f268fd-2e60-4e6e-a4af-d791bf522d1e)

***

## Installing Docker

Update your existing list of packages
* `sudo-apt update`

Install a few prerequisite packages that let apt use packages over HTTPS
* `sudo apt install apt-transport-https ca-certificates curl software-properties-common`

Add the GPG key for the official Docker repository to your system
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

Add the Docker repository to APT sources. This will also update our package database with the Docker packages from the newly added repo
* `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

Make sure you are about to install from the Docker repo instead of the default Ubuntu repo. **You should notice that docker-ce is not installed, but the candidate for installation is from the Docker repository for Ubuntu 20.04 (focal)**
* `apt-cache policy docker-ce`

Now it's time to install Docker
* `sudo apt install docker-ce`

Docker should now be installed, the daemon started, and the process enabled to start on boot. Check that it’s running. The output should be similar to the photo below, showing that the service is active and running. This should now give you not just the Docker service (daemon) but also the docker command line utility, or the Docker client.
* `sudo systemctl status docker`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/16ff9c45-372d-4416-baf7-4437d84bfb06)

***

## Executing the Docker Command Without Sudo (Optional)

If you want to avoid typing sudo whenever you run the docker command, add your username to the docker group
* `sudo usermod -aG docker row`

To apply for the new group membership, log out of the server and back in, or type the following
* `su row`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/d9937b8b-e23c-4717-89b2-79abf95d69e4)

Now you should be added to the docker group
* `groups`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/5b79308b-bb28-4a65-b648-c86c6dcc4238)


***

## Installing Docker Compose

***
### Reminder:

As this task will be using version 3.9, docker-compose version will not work. Instead, docker compose without the dash will work with the newer versions

***

The following command will download the 1.29.2 release and save the executable file at /usr/local/bin/docker-compose, which will make this software globally accessible as docker-compose. 
* `sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

Set the correct permissions so that the docker-compose command is executable
* `sudo chmod +x /usr/local/bin/docker-compose`

To verify that the installation was successful. Docker Compose should now be successfully installed on your system.
* `docker-compose --version`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/85c1bb24-a478-471c-8409-6c7aad96611d)

***

## Deploying PHP Web App with Docker Compose, Nginx, and MariaDB

What was used:
* [PHP](https://www.php.net/) for the web application (frontend)
* [Nginx](https://www.nginx.com/) for the web server (backend)
* [MariaDB](https://mariadb.org/) for the database
* [Database](https://github.com/rapidcode-technologies-private-limited/php-e-commerce) used for the PHP web application
* [Resource](https://medium.com/@tech_18484/deploying-a-php-web-app-with-docker-compose-nginx-and-mariadb-d61a84239c0d) used to help with the process

### **We will be working with an Nginx Container first**

Create a directory first, then navigate over to it
* `mkdir ~/docker-project`
* `cd docker-project`

Create a docker-compose.yml file and enter the following. Make sure to save the file with ctrlX. This configuration ensures that the Nginx container runs on port 80.
* `nano docker-compose.yml`

```
version: "3.9"
services:
    nginx:
      image: nginx:latest
      container_name: nginx-container
      ports:
       - 80:80
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/997b2059-a573-48d7-b99e-3a960fc7f1d1)


Launch the Nginx container.
* `docker compose up`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/9b7cc9a5-6778-48a7-9c79-1243d58d8471)


Verify that the Nginx container is up. The photo below shows the expected output.
* `docker ps`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/24470ddd-e315-446b-bc1a-830c2cd3ddb9)


Open a different VM that hosts Chrome or a web browser and access the Nginx container using the IP address of Docker-row. There should be a website saying welcome to nginx.
* `http://172.16.1.5`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/a2734305-286a-440d-8be1-8905034032fc)


### **We are now working with the PHP Container**

Head back into the Docker-row VM and create a new directory for PHP code.
* `mkdir ~/docker-project/php_code`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/c4f4edcd-661d-4436-a1be-9d637b728b3b)

Now clone the PHP code into the new php_code directory. For this example, we will be using an example website that is provided in the resources list above. 
* `git clone https://github.com/rapidcode-technologies-private-limited/php-e-commerce.git ~/docker-project/php_code/`

Next, create a dockerfile for the PHP container. Add the following code and save the file.
* `nano ~/docker-project/php_code/Dockerfile`

```
FROM php:7.0-fpm
RUN docker-php-ext-install mysqli pdo pdo_mysql
RUN docker-php-ext-enable mysqli
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/3fad438d-a36d-48e5-85a1-162eb7487b61)

Create another directory but this time for Nginx. 
* `mkdir ~/docker-project/nginx`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/1ef2ad26-b970-44ea-b4ad-edf486bdd074)

Add a new configuration file to run the PHP application. Then add the following configuration to the default.conf file. Make sure to save and quit the file. 
* `nano ~/docker-project/nginx/default.conf`

```
server {  

     listen 80 default_server;  
     root /var/www/html;  
     index index.html index.php;  

     charset utf-8;  

     location / {  
      try_files $uri $uri/ /index.php?$query_string;  
     }  

     location = /favicon.ico { access_log off; log_not_found off; }  
     location = /robots.txt { access_log off; log_not_found off; }  

     access_log off;  
     error_log /var/log/nginx/error.log error;  

     sendfile off;  

     client_max_body_size 100m;  

     location ~ .php$ {  
      fastcgi_split_path_info ^(.+.php)(/.+)$;  
      fastcgi_pass php:9000;  
      fastcgi_index index.php;  
      include fastcgi_params;
      fastcgi_read_timeout 300;
      fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;  
      fastcgi_intercept_errors off;  
      fastcgi_buffer_size 16k;  
      fastcgi_buffers 4 16k;  
    }  

     location ~ /.ht {  
      deny all;  
     }  
```

Now create a Dockerfile inside the nginx directory to copy the Nginx default config file. Then add the following to the file. Make sure to save and quit the file.
* `nano ~/docker-project/nginx/Dockerfile`

```
FROM nginx
COPY ./default.conf /etc/nginx/conf.d/default.conf
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/ba4a989f-d6fc-4cad-8301-fe003c2acac0)

Head back to the docker-compose.yml file and add the following. Make sure to save and close the file.
* `cd docker-compose`
* `nano docker-compose.yml`

```
version: "3.9"
services:
   nginx:
     build: ./nginx/
     ports:
       - 80:80
  
     volumes:
         - ./php_code/:/var/www/html/

   php:
     build: ./php_code/
     expose:
       - 9000
     volumes:
        - ./php_code/:/var/www/html/
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/97307681-1ff2-4c27-95ef-bc0f82eb7d0c)


Make sure to be in the right directory and launch the containers
* `cd ~/docker-project`
* `docker compose up -d`


To make sure everything is up and running
* `docker ps`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/f55ec03a-d9ac-4781-a18f-2905b8a467e8)


Open a different VM that hosts Chrome or a web browser and access the PHP web content using the IP address of Docker-row.
* `http://172.16.1.5`


### **We are now working with the MariaDB Container**

Edit the docker-compose.yml file to add an entry for a MariaDB container
* `nano ~/docker-project/docker-compose.yml`

```
   db:    
      image: mariadb  
      volumes: 
        -    mysql-data:/var/lib/mysql
      environment:  
       MYSQL_ROOT_PASSWORD: mariadb
       MYSQL_DATABASE: ecomdb 


volumes:
    mysql-data:
```

Now this should be the final look of the entire docker-compose.yml file

```
version: "3.9"
services:
   nginx:
     build: ./nginx/
     ports:
       - 80:80
  
     volumes:
         - ./php_code/:/var/www/html/

   php:
     build: ./php_code/
     expose:
       - 9000
     volumes:
        - ./php_code/:/var/www/html/


   db:    
      image: mariadb  
      volumes: 
        -    mysql-data:/var/lib/mysql
      environment:  
       MYSQL_ROOT_PASSWORD: mariadb
       MYSQL_DATABASE: ecomdb 


volumes:
    mysql-data:
```

Next run the command to update it
* `docker compose up -d`

A session is going to be created in the MariaDB container, called a CLI session, which is MariaDB's command line. For [db container id or name], choose the container ID port of the MariaDB that was just installed. 
* `docker exec -it [db container id or name] /bin/sh`

The next few commands will be for the MariaDB CLI session

Access MariaDB as the root user
* `mariadb -u root -pmariadb` 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/c8bf63c5-8f70-419a-ad46-021b228b0a2e)

Then create a new user for the database
* `CREATE USER 'backrow'@'%' IDENTIFIED BY "backrow123";`

Now, grant all privileges to the new user
* `GRANT ALL PRIVILEGES ON *.* TO 'row'@'%';`
* `FLUSH PRIVILEGES;`

Make sure to see Query OK once all three commands above are completed

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/86d3010e-421e-4089-bada-0f82b571776b)

Now exit the MariaDB shell. However, you are still working with MariaDB. 
* exit

Creating an SQL called db-load-script.sql script to create a table and insert data into an already created database called ecombd, which can be found in the docker-compose.yml file.
* `cat > db-load-script.sql <<-EOF`

```
USE ecomdb;
CREATE TABLE products (id mediumint(8) unsigned NOT NULL auto_increment,Name varchar(255) default NULL,Price varchar(255) default NULL, ImageUrl varchar(255) default NULL,PRIMARY KEY (id)) AUTO_INCREMENT=1;

INSERT INTO products (Name,Price,ImageUrl) VALUES ("Laptop","100","c-1.png"),("Drone","200","c-2.png"),("VR","300","c-3.png"),("Tablet","50","c-5.png"),("Watch","90","c-6.png"),("Phone Covers","20","c-7.png"),("Phone","80","c-8.png"),("Laptop","150","c-4.png");

EOF
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/66e39b1c-d435-41ea-9c45-fec2aca9b12d)

Once everything is scripted, run the SQL script
* `mariadb -u root -pmariadb < db-load-script.sql`

Now fully exit the MariaDB CLI session
* `exit`

It's time to configure some PHP code. Head over to the php_code directory and enter the index.php. The username and password are being replaced with the username and password created above to connect to MariaDB. 
* `nano ~/docker-project/php_code/php-e-commerce/index.php`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/4f3c3653-b5e1-40c7-8c39-25fc47051d77)

Check the URL that was being used prior and refresh it

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/f92441bf-dea0-4584-9bc2-471b9fc4a48c)






