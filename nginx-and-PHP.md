# nginx and PHP

## PHP

```bash
sudo vi /etc/php/php.ini
```

```ini
# Uncomment and Edit
date.timezone = Asia/Tokyo # your timezone
display_errors = On
extension=gd
extension=pdo_mysql
extension=mysqli
extension=pdo_pgsql
extension=pgsql
extension=pdo_sqlite
extension=sqlite3
extension=imap
zend_extension=opcache
# Optional, For localization
mbstring.language = Japanese # your locale
mbstring.internal_encoding = UTF-8
```

```bash
sudo vi /etc/php/conf.d/imagick.ini
```

```ini
# Uncomment
extension=imagick
```

```bash
sudo vi /etc/php/conf.d/igbinary.ini
```

```ini
# Uncomment
extension=igbinary.so
```

```bash
sudo vi /etc/php/conf.d/redis.ini
```

```ini
# Uncomment
extension=redis
```

```bash
sudo vi /etc/php/conf.d/apcu.ini
```

```ini
# Uncomment
extension=apcu
```

```bash
sudo vi /etc/php/conf.d/xdebug.ini
```

```ini
# Uncomment
zend_extension=xdebug.so
# Add
xdebug.mode = debug
xdebug.start_with_request = yes
```

## nginx and php-fpm

```bash
sudo vi /etc/nginx/nginx.conf
```

```conf
user http;
worker_processes auto;
worker_cpu_affinity auto;

events {
    worker_connections 1024;
    multi_accept on;
}

http {
    include mime.types;
    default_type application/octet-stream;
    sendfile on;
    keepalive_timeout 65;
    charset utf-8;
    tcp_nopush on;
    tcp_nodelay on;
    server_tokens off;
    log_not_found off;
    types_hash_max_size 4096;
    client_max_body_size 16M;

    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log warn;

    ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH";
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;

    server {
        listen 80;
        listen [::]:80;
        server_name localhost;
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl http2;
        listen [::]:443 ssl http2;
        server_name  localhost;

        ssl_certificate ssl/server.crt;
        ssl_certificate_key ssl/server.key;

        root /usr/share/nginx/html;
        location / {
            index index.html index.htm;
        }
    }
}
```

```bash
sudo mkdir /etc/nginx/sites-available
sudo mkdir /etc/nginx/sites-enabled
sudo mkdir -p /usr/share/nginx/nginx1.<your domain>/html
sudo mkdir -p /usr/share/nginx/nginx2.<your domain>/html
```

```bash
sudo vi /etc/nginx/sites-available/nginx1.<your domain>.conf
```

```conf
server {
    listen 80;
    listen [::]:80;
    server_name nginx1.<your domain>;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name nginx1.<your domain>;

    ssl_certificate ssl/server.crt;
    ssl_certificate_key ssl/server.key;

    root /usr/share/nginx/nginx1.<your domain>/html;
    location / {
        index index.php index.html index.htm;
    }
    include /etc/nginx/php_fastcgi.conf;
}
```

```bash
sudo vi /etc/nginx/sites-available/nginx2.<your domain>.conf
```

```conf
server {
    listen 80;
    listen [::]:80;
    server_name nginx2.<your domain>;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name nginx2.<your domain>;

    ssl_certificate ssl/server.crt;
    ssl_certificate_key ssl/server.key;

    root /usr/share/nginx/nginx2.<your domain>/html;
    location / {
        index index.php index.html index.htm;
    }
    include /etc/nginx/php_fastcgi.conf;
}
```

```bash
sudo ln -s /etc/nginx/sites-available/nginx1.conf /etc/nginx/sites-enabled/nginx1.conf
sudo ln -s /etc/nginx/sites-available/nginx2.conf /etc/nginx/sites-enabled/nginx2.conf
```

```bash
sudo vi /etc/nginx/php_fastcgi.conf
```

```conf
location ~ \.php$ {
    g# 404
    gtry_files $fastcgi_script_name = 404;

    g# default fastcgi_params
    ginclude fastcgi_params;

    g# fastcgi settings
    gfastcgi_pass unix:/run/php-fpm/php-fpm.sock;
    gfastcgi_index index.php;
    gfastcgi_buffers 8 16k;
    gfastcgi_buffer_size 32k;

    g# fastcgi params
    gfastcgi_param DOCUMENT_ROOT    $realpath_root;
    gfastcgi_param SCRIPT_FILENAME  $realpath_root$fastcgi_script_name;
    g#fastcgi_param PHP_ADMIN_VALUE "open_basedir=$base/:/usr/lib/php/:/tmp/";
}
```

```bash
sudo mkdir /etc/nginx/ssl
cd /etc/nginx/ssl
sudo openssl req -new -x509 -nodes -newkey rsa:4096 -keyout server.key -out server.crt -days 3650
sudo chmod 400 server.key
sudo chmod 444 server.crt
```

```bash
sudo vi /etc/hosts
```

```conf
# Add
127.0.0.1 nginx1.<your domain>
::1       nginx1.<your domain>
127.0.0.1 nginx2.<your domain>
::1       nginx2.<your domain>
```

```bash
cd /usr/share/nginx/nginx1.<your domain>/html
sudo vi index.php
```

```php
<?php phpinfo(); ?>
```

```bash
sudo systemctl start nginx
sudo systemctl start php-fpm
```

Open `https://nginx1.<your domain>` in your browser.

**Additional .ini files parsed** include **/etc/php/conf.d/xdebug.ini**

```bash
sudo systemctl stop nginx
sudo systemctl stop php-fpm
```
