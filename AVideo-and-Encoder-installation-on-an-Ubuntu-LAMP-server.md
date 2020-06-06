# Installing AVideo and Avideo Encoder on Ubuntu 20.04 LTS on a Ubuntu LAMP server.

This instruction will explain how to install a vanilla installation of AVideo including the Encoder. The Encoder part is optional but recommended as your own encoder will give you a lot of options and benefits.

### Requirements
* Ubuntu 20.04 LTS installation
* MySQL
* Apache2 
* PHP 7.4
* ssh (preferred) or console access
* user account with sudo access
* Domain name
* DNS entry correctly set to your public ip

If you still need to install the LAMP part on your server it is recommended to follow the instructions as described in [here](https://github.com/ronaldod/Documentation/wiki/LAMP-(Linux-Apache-Mysql-and-PHP)-installation-on-ubuntu-20.04-LTS) as this is the base for installing the AVideo components.

### Expected result
A video server that will be reachable on the  URL `"https://video.domain.com"` and the optional encoder is reachable  on the URL `"https://video.domain.com/upload"`. You can also skip the step for the encoder and use one of the free encoders from [AVideo.com](https://www.avideo.com).<br>
For the SSL encryption we are using [Let's Encrypt](https://letsencrypt.org/). This is a free SSL certificate system.

### Variables
Replace in the instructions `"video.domain.com"` with your own domain name you planned for this installation.
This document assumes that your website root directory is `"/var/www/avideo/"`. If it is different replace it with your own path.

### Commands
The commands should be ran in the SSH connection to your server or ran in the console after you logged in.
For this you can use [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) or any other terminal program with SSH support.

### Part 1 Installing needed packages on the servers
AVideo need some extra packages to run properly.

1. **ffmpeg for encoding video files and making sprites.**

#### Command:
`sudo apt install -y ffmpeg`
<br>
<br>

2. **Youtube-DL is needed for downloading video files from many different sources like of course YouTube, Facebook and many more.**

As it needs Python3 to run we also install the package for python.

#### Commands:
`sudo apt install -y python3-pip`
`sudo -H pip3 install youtube-dl`
<br>

As websites are changing on regular basis this tool need to be updated daily. For that you need to install a crontab entry. 

#### Command:
`sudo crontab -e`

Select option 1 for nano or another if you like to go hardcore.

And add at the end of the crontab the next line:<br>
`@daily sudo -H pip3 install --upgrade youtube-dl > /dev/null`
<br>
If you used NANO press Ctrl+x for exit and saving the file.


3. **libimage-exiftool-perl for handling multi-media files.**

#### command:
`sudo apt install -y libimage-exiftool-perl`
<br>
<br>


### Part 2 Installing AVideo  and the encoder (optional) files on the server.

The source for the AVideo server will be the git on github `https://github.com/WWBN/AVideo.git` and for the encoder will be `https://github.com/WWBN/AVideo-Encoder.git`. At the moment this will install a "latest/DEV" version. That means that this version is edited daily and can have development issues. In the short future this will be changed to an LTS (Long Time Service) release that is stable and should have no known issues.
 
The website will be installed in the `/var/www/avideo` directory. 

Going first to the root directory of the webserver
#### Commands:
`cd /var/www/`

With Git create a clone from the git repository. If you want an other directory to have the files installed you need the change the `avideo` in the command to a different name.

#### Command:
`sudo git clone https://github.com/WWBN/AVideo.git avideo`

If you do not want to install the Encoder you can skip the next commands.
#### Commands:
`cd avideo`<br>
`sudo git clone https://github.com/WWBN/AVideo-Encoder.git upload`<br>
`cd ..`<br>

The files for the AVideo framework are now copied to the server but they are installed under root. The Apache web-server is using www-data to access the files. To make it work correct the ownership needs to be corrected to www-data. And one file needs to get full write permission to work correctly.

#### Commands:<br>
`sudo chown www-data:www-data /var/www/avideo/ -R`<br>
`sudo chmod 777 /var/www/avideo/sitemap.xml`<br>

The avideo framework needs some extra settings in Apache to work like the rewrite, headers and  module.

#### Commands:<br>
`sudo a2enmod rewrite`
`sudo a2enmod headers`
`sudo systemctl restart apache2`



### Part 3 Preparing the database.
The AVideo and the AVideo encoder needs a database for storing information. Both have a separate database with a separated user. It is also possible to have one user for both. For security reasons it is better to have 2 separated users.

Connect to your database
#### command:
`sudo mysql`

If prompted type in your root password that set for your mysql server.

Create a database for AVideo. The command is naming it `avideo` but you can give it an other name if you want.
#### Command:
`create database avideo;`

A user needs to be created and a password will be set. Replace `password` with a password of your choosing. You are also allowed to change `avideouser` to a name of your liking.
#### Command:
`create user avideouser@localhost identified by 'password';`

This new user need to have access to the previous created avideo database.

If you did not wanted to install the Encoder you can skip the next step:

Create a database for the encoder. The command is naming it `encoder` but you can give it an other name if you want.
#### Command:
`create database encoder;`

A user needs to be created and a password will be set. Replace `password` with a password of your choosing. You are also allowed to change `encoderuser` to a name of your liking.
#### Command:
`create user encoderuser@localhost identified by 'password';`

This new user need to have access to the previous created encoder database.

You can leave the mysql command by typing `exit`

### part 4 SSL

SSL will be installed using [Let's Encrypt](https://letsencrypt.org/). This is a free and trused SSL certificate. It only works if the server is reacheble from the internet on the FQDN you choosed for this server. To generate this you need to install certbot from Let's Encrypt and install the certificate in Apache.
Replace in the commands `youremail@domain.com` with the e-mail address you want to recieve notification on if the renawel of the certificate goes wrong.
And Replace `yourdomain` with the domain of your AVideo installation.

#### Commands:
`sudo apt install -y python3-certbot-apache`
`certbot --apache --agree-tos --redirect --hsts --staple-ocsp --email youremail@domain.com -d yourdomain --noninteractiv`e
















