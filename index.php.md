This is the landing action of the framework. Using Apache's mod_rewrite, all requests to the application is handled by index.php.

## Application's .htaccess 
```
    <IfModule mod_rewrite.c>
        RewriteEngine on
        RewriteRule    ^$    webroot/    [L]
        RewriteRule    (.*) webroot/$1    [L]
    </IfModule>
```
- all urls are routed to webroot

## webroot's .htaccess 
```
   <IfModule mod_rewrite.c> 
      RewriteEngine On
      RewriteCond %{REQUEST_FILENAME} !-d
      RewriteCond %{REQUEST_FILENAME} !-f
      RewriteCond %{REQUEST_URI} !^.*\.(jpg|css|js|gif|png|ico|js|html)$ [NC]
      RewriteRule ^(.*)$ index.php?/ [QSA,L] 
   </IfModule>
```
- all files not defined in **jpg|css|js|gif|png|ico|js|html** are processed by index.php

## Displaying Errors during Development
```
error_reporting(E_ALL); // TODO Change to 0 on production MODE
ini_set("display_errors", "on"); // TODO Change to off on production mode
```
- the first two lines of index.php allows displaying of errors. This is important during development phase. Developers should simply update the first two lines to disable displaying of errors.


