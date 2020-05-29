## Introduction

There are common problems or issues if steps are missed when following the installation guide. To keep it simple for maintenance we only post problems and errors related to our installation guides for AVideo, AVideo-Encoder and AVideo Live Streamer.

### Ubuntu 20.04 LxMP (Linux web-server PHP)
Common errors:

#### Permission denied in `/var/www/xxxx`
Most of the time it means the web server cannot access the file you want to access.
Solution 1:<br>
1- `cd /var/www/html`<br>
2- `chown www-data:www-data -R *`<br>
3- `cd /var/www/html`

Solution 2:
If you had this problem when generating the site map you need to set the rights of the sitemap.xml to 777 <br>
1-  `chmod 777 sitemap.xml`

