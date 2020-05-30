# Installing AVideo and Avideo Encoder on Ubuntu 20.04 LTS on a Ubuntu LAMP server.

This instruction will explain how to install a vanilla installation of AVideo including the Encoder. The Encoder part is optional but recommended as your own encoder will give you a lot of options and benefits.

### Requirements
* Ubuntu 20.04 LTS installation
* MySQL
* Apache
* PHP
* ssh (preferred) or console access
* user account with sudo access
* Domain name
* DNS entry correctly set to your public ip

If you still need to install the LAMP part on your server it is recommended to follow the instructions as described in [here](https://github.com/ronaldod/Documentation/wiki/LAMP-(Linux-Apache-Mysql-and-PHP)-installation-on-ubuntu-20.04-LTS) as this is the base for installing the AVideo components.

### Variables
Replace in the instructions `video.domain.com` with your own domain name you reserved for this installation.
We assume that your website root directory is `/var/www/html/`. If it is different replace it with your own path.








