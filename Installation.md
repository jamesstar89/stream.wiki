### Wamp
On its way...

### Mamp

#### Step 1

Install MAMP and go to the following directory:

```
Macintosh HD > Applications > MAMP > conf > apache
```

Clone stream into the htdocs folder.

Update the following files:

* httpd.conf
* extra > httpd-vhosts.conf

In httpd.conf, remove the hash before this line:

**Include /Applications/MAMP/conf/apache/extra/httpd-vhosts.conf**, save file.

In httpd-vhosts.conf, update/add the following to the bottom of this file:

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
    DocumentRoot "/Applications/MAMP/htdocs/streambaseproductv0.01/public"
    ServerName baseproduct.dev
	<Directory /Applications/MAMP/htdocs/streambaseproductv0.01/public>
	    Options Indexes FollowSymLinks
	    AllowOverride All
        Order allow,deny
        Allow from all
	</Directory>
</VirtualHost>
```

#### Step 2

Update the host file:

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

Coming...

### GoDaddy
On its way...