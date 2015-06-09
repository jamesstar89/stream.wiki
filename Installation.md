### WAMP

#### Step 1

Install WAMP and go to the following directory:

```
C > wamp > bin > apache > apache2.4.x > conf
```

Update the following files:

* httpd.conf
* extra > httpd-vhosts.conf

In httpd.conf, remove the hash before this line:

**Include conf/extra/httpd-vhosts.conf**, save file.

In httpd-vhosts.conf, add the following to the bottom of the file:

```
<VirtualHost *:80>
   ServerName localhost
   DocumentRoot "C:/wamp/www"
   <Directory "C:/wamp/www">
	Options Indexes FollowSymLinks
	AllowOverride All
	Order allow,deny
	Allow from all
   </Directory>
</VirtualHost>

<VirtualHost *:80>
   DocumentRoot "c:/wamp/www/stream-base-product/public"
   ServerName baseproduct.dev
   <Directory "c:/wamp/www/stream-base-product/public">
	Options Indexes FollowSymLinks
	AllowOverride All
	Order allow,deny
	Allow from all
   </Directory>
</VirtualHost>
```

Clone Stream into **www** folder.

Update **settings.php**:

```
C > stream-base-product > app > config > settings.php
```

#### Step 2

Update the hosts file:

```
C:/Windows/System32/drivers/etc

http://127.0.0.1   baseproduct.dev
```

#### Step 3

Browse to http://baseproduct.dev in your browser.

```
Stream Admin: u - youremail@youremail.com | p - password
```

**Start streaming.**

### MAMP

#### Step 1

Install MAMP and go to the following directory:

```
Macintosh HD > Applications > MAMP > conf > apache
```

Update the following files:

* httpd.conf
* extra > httpd-vhosts.conf

In httpd.conf, remove the hash before this line:

**Include /Applications/MAMP/conf/apache/extra/httpd-vhosts.conf**, save file.

In httpd-vhosts.conf, add the following to the bottom of the file:

```
<VirtualHost *:8888>
   DocumentRoot /Applications/MAMP/htdocs
   ServerName localhost
   <Directory /Applications/MAMP/htdocs>
	Options Indexes FollowSymLinks
	AllowOverride All
	Order allow,deny
	Allow from all
   </Directory>
</VirtualHost>
           
<VirtualHost *:8888>
   DocumentRoot "/Applications/MAMP/htdocs/stream-base-product/public"
   ServerName baseproduct.dev
   <Directory /Applications/MAMP/htdocs/stream-base-product/public>
	Options Indexes FollowSymLinks
	AllowOverride All
	Order allow,deny
	Allow from all
   </Directory>
</VirtualHost>
```

Clone Stream into **htdocs** folder.

Update **settings.php**:

```
C > stream-base-product > app > config > settings.php
```

#### Step 2

Update the hosts file:

```
/etc

http://127.0.0.1   baseproduct.dev
```

#### Step 3

Browse to http://baseproduct.dev in your browser.

```
Stream Admin: u - youremail@youremail.com | p - password
```

**Start streaming.**

#### Common problems with MAMP

**MAMP not starting up on Yosemite.**

Workaround for the 10.10 Preview 5 bug: Rename the file “envvars” located in into “_envvars”.

### IIS
On its way...

### GoDaddy
On its way...