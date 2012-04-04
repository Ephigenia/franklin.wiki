## Requirements

* PHP 5.3 or later
* PHP CURL module (e.g. "php5-curl" package)
* Some tests need special modules installed, check their documentation for further info

## Installation

1. copy all files into an extra directory in your webspace
1. make the directory `/data` writable by the user running cron.php
(see below)
1. cp `/config/config.php.dist` to `/config/config.php` and edit it (more about [[Configuration]])
1. create a cron job that calls cron.php periodically (e.g. every 10mins)  
   example:  
		`*/10 * * * * user  php5 -f /cron.php 2>&1 > /dev/null`
1. open the Franklin public directory in your webbrowser to see the reports