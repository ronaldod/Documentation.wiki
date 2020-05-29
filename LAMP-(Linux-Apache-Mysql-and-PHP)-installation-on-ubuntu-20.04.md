In this section is shown how to install a LAMP server on Ubuntu 20.04 for hosting AVideo and the video encoder.
For Live streaming we need [NGINX](https://nginx.org). This will be covered later in an other tutorial.

We could also just give you a huge one-liner to install everything but to avoid confusion and understanding what part is connected to what package and for easier troubleshooting the manual is made a little longer.

Expected result at the end of the installation will be a server with next options installed:
* Apache 2
* MySQL 8.0
* PHP 7.4
* SSL with [Let's Encrypt](https://letsencrypt.org/)

### prerequisite:
* Ubuntu 20.04
* A User account with sudo access
* ssh (preferred) or console

### Optional:
* FQDN for the SSL certificate.
* public ip with open port on 80 and 443 (443 if you run ssl).

### Out of scope:
* firewall with iptables

## Installation

### 1. Update server and packages.
Before installation it is good to have the server on the latest version for security and stability. For that you need to update the repository and the software packages.

> #### Commands:
> `sudo apt update` <br>
> `sudo apt upgrade`

### 2. Installing Apache2
To install Apache2 including all needed modules for AVideo run the following commands:

> #### Commands:
> `sudo apt install -y apache2 libapache2-mod-xsendfile ` 

After it is installed run the following command to see if it running:

> #### Commands:
> `systemctl status apache2` Is not needed to run under `sudo`

To enable that service apache2 will start:
> #### Commands:
> `sudo systemctl enable apache2`

If you type in the public ip address of your server in your browser you will find the "Apache2 Ubuntu default page".
This means that the Apache web service is up and running. In case you run it local on your local machine type in `localhost`  or `127.0.0.1`.

The root of the html pages can be found at `/var/www/`

### 3. Installing MySQL 8.0
To install MySQL 8.0 you need to install the server and client package with following command:

> #### Commands:
> `sudo apt install mysql-server mysql-client`

To check if the msyql server service is running:

> #### Commands:
> 'systemctl status mysql'

To be sure that mysql service is running after reboot:
> #### Commands:
> 'sudo systemctl enable mysql'


