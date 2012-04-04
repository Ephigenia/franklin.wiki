# Requirements

* PHP 5.3 or later
* PHP CURL module (e.g. "php5-curl" package)
* Some tests need special modules installed, check their documentation for further info

# Installation

1. copy all files into an extra directory in your webspace
2. make the directory `/app/data` writable by the user running cron.php
(see below)
3. cp `/app/config/config.php.dist` to `/app/config/config.php` and edit it
4. create a cron job that calls cron.php periodically (e.g. every 10mins)  
   example: `*/10 * * * * user  php5 -f /abs/app/cron.php 2>&1 > /dev/null`
5. open the Franklin html directory in your webbrowser to see the reports