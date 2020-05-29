In this section is shown how to install a LAMP server on Ubuntu 20.04 for hosting AVideo and the video encoder.
For Live streaming we need [NGINX](https://nginx.org). This will be covered later in an other tutorial.

We could also just give you a huge one-liner to install everything but to avoid confusion and understanding what part is connected to what package and for easier troubleshooting the manual is made a little longer.

Expected result at the end of the installation will be a server with next options installed:
* Apache 2
* MySQL 8.0
* PHP 7.4

#### prerequisite:
* Ubuntu 20.04 LTS installed .
* An User account with sudo access
* ssh (preferred) or console

#### Out of scope:
* firewall with iptables

## Installation of the LAMP server.

### 1. Update server and packages.
Before installation it is good to have the server on the latest version for security and stability. For that you need to update the repository and the software packages.

#### Commands:
`sudo apt update` <br>
`sudo apt upgrade`

### 2. Installing Apache2
To install Apache2 including all needed modules for AVideo and AVideo-Encoder run the following commands:

##### Commands:
`sudo apt install -y apache2 libapache2-mod-xsendfile ` 


After it is installed run the following command to see if it running:

##### Commands:
`systemctl status apache2`


To enable that service apache2 will start after a reboot:
##### Commands:
`sudo systemctl enable apache2`


If you type in the public ip address of your server in your browser you will find the "Apache2 Ubuntu default page".
This means that the Apache web service is up and running. In case you run it local on your local machine type in `localhost`  or `127.0.0.1`.

The root of the webpage pages can be found at `/var/www/html`

### 3. Installing MySQL 8.0
To install MySQL 8.0 you need to install the server and client package with following command:

##### Commands:
`sudo apt install mysql-server mysql-client`


To check if the msyql server service is running:

##### Commands:
`systemctl status mysql`


To be sure that mysql service is running after reboot:

##### Commands:
`sudo systemctl enable mysql`


Standard there are still many "insecure" settings active in the standard MySQL installation. To clean those up you need to run the following command.
 
##### Commands:
`sudo mysql_secure_installation`


First it will ask you MySQL root password. You can press `enter` as this password is not yet defined. Press `y` or `Enter` to confirm you want to set the root password. And set your MySQL password.
The following questions you just can press `Enter` as all questions have their preferred answers set.

### 3. Installing PHP 7.4
Now the Apache2 and MySQL is installed PHP 7.4 with the needed modules these can be installed with the following command:

##### Commands:
`sudo apt install php php-fpm php-mysql php-common php-cli php-json php-opcache php-readline php-curl php-zip php-gd`

###### You could skip some packages but if you only install the encoder. But for now install all the packages.


To enable PHP 7.4 in Apache2:

##### Commands:
`sudo a2enmod php7.4`<br>
`sudo systemctl restart apache2`


This concludes the installation of a LAMP server on UBUNTU 20.04
For trouble shooting i refer to the trouble shooting page with all common problems related to this instruction.

[Under construction]
TODO adding enable rewrite mod,headers and xsendfile.




