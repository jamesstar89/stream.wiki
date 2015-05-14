### Wamp
On its way...

### Mamp

#### Step 1

First step, install Mamp.

Go to the following directory:

Macintosh HD > Applications > MAMP > conf > apache

In here there are x2 files you will be updating:

* httpd.conf
* extra > httpd-vhosts.conf

In httpd.conf, uncomment the hash before...
Include /Applications/MAMP/conf/apache/extra/httpd-vhosts.conf, save file.

Then in httpd-vhosts.conf, update the following at bottom of document:

```
<VirtualHost *:9999>
    DocumentRoot /Applications/MAMP/htdocs
    ServerName localhost
	<Directory /Applications/MAMP/htdocs>
	    Options Indexes FollowSymLinks
	    AllowOverride All
        Order allow,deny
        Allow from all
	</Directory>
</VirtualHost>
           
<VirtualHost *:9999>
    DocumentRoot "/Users/username/Labs/stream-base-product/public"
    ServerName base-product.dev
	<Directory /Users/username/Labs/stream-base-product/public>
	    Options Indexes FollowSymLinks
	    AllowOverride All
        Order allow,deny
        Allow from all
	</Directory>
</VirtualHost>
```

#### Step 2

Coming...

#### Step 3

Coming...

### GoDaddy
On its way...