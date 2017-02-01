Apache is supported since version 0.1.0

## URL Rewrite
```htaccess
# deny executing .php files directly
<Files *.php>
Order Deny,Allow
Deny from all
Allow from 127.0.0.1
</Files>

# allow executing only index.php
<Files index.php>
Order Allow,Deny
Allow from all
</Files>

# rewrite if not exist to index.php
Options +FollowSymLinks
RewriteEngine On

RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.php [L]
```

## PHP
Damn Stupid Simple (DSS) requires at least PHP 5.6

## HHVM
see [HHVM support](https://github.com/damnstupidsimple/framework/wiki/HHVM-Support)