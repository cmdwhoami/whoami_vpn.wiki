# How to Install Nextcloud with Nginx and PHP7-FPM on CentOS 7

Published: October 25, 2018

## Interduction
The purpose of this Wiki is to describe how to install and configure the latest Nextcloud 14 release on a CentOS 7 server. I will run Nextcloud with a Nginx web server and PHP7-FPM and use MariaDB as the database system.

## Nextcloud
Nextcloud is a free (Open Source) Dropbox-like software, a fork of the ownCloud project. Nextcloud is written in PHP and JavaScript, it supports many database systems such as, MySQL/MariaDB, PostgreSQL, Oracle Database and SQLite. In order to keep your files synchronized between Desktop and your own server, Nextcloud provides applications for Windows, Linux and Mac desktops and a mobile app for android and iOS. Nextcloud is not just a dropbox clone, it provides additional features like Calendar, Contacts, Schedule tasks, and streaming media with Ampache.

## Prerequisite
* CentOS 7 64bit
* Root privileges on the server

# Install Nginx and PHP7-FPM on CentOS 7
Before we start with the Nginx and php7-fpm installation, we have to update CentOS.

`yum -y update`

The default PHP version on CentOS 7 is PHP 5.4 and Nextcloud 14 requires PHP 7 or above, in this step we will install PHP version 7.

Install Remi and EPEL repository packages:

`yum install -y epel-release`

`rpm -Uvh http://rpms.remirepo.net/enterprise/remi-release-7.rpm`

Now install Nginx from the EPEL repository:

`yum -y install nginx`

The default PHP version on CentOS 7 is PHP 5.4 and Nextcloud 14 requires PHP 7 or above, in this step we will install PHP version 7.

Next, you need to install yum-utils, a collection of useful programs for managing yum repositories and packages. It has tools that basically extend yum’s default features.

It can be used for managing (enabling or disabling) yum repositories as well as packages without any manual configuration and so much more.

`yum -y install yum-utils`

One of the programs provided by yum-utils is yum-config-manager, which you can use to enable Remi repository as the default repository for installing different PHP versions as shown.

Install PHP 7 on CentOS 7, just enable it as shown.

`yum-config-manager --enable remi-php71`

Next, install PHP7-FPM and some additional packages for the Nextcloud installation.

Direct the system to use PHP 7.1 and issue installation command:

`yum install php-common php-gmp php-intl php-imap php-opcache php-fpm php-cli php-gd php-mcrypt php-mysqlnd php-pear php-xml php-mbstring php-pdo php-json php-pecl-apcu php-pecl-apcu-devel php-zip -y`

Now, check the PHP version from server terminal to verify that PHP installed correctly.

`php -v`

<pre>[root@localhost ~]# php -v
PHP 7.1.23 (cli) (built: Oct 10 2018 12:11:12) ( NTS )
Copyright (c) 1997-2018 The PHP Group
Zend Engine v3.1.0, Copyright (c) 1998-2018 Zend Technologies
    with Zend OPcache v7.1.23, Copyright (c) 1999-2018, by Zend Technologies
[root@localhost ~]#</pre>

# Configure PHP7-FPM
Here we will configure php-fpm to run with Nginx. Php-fpm will run under user nginx and listen on port 9000.

Edit the default php-fpm configuration file with vi:

`vi /etc/php-fpm.d/www.conf`

In line 8 and 10, change user and group to 'nginx'.

<pre>user = nginx
group = nginx</pre>

In line 22, make sure php-fpm is running under server port.

<pre>listen = 127.0.0.1:9000</pre>

Uncomment line 366-370 to activate the php-fpm system environment variables.

<pre>env[HOSTNAME] = $HOSTNAME
env[PATH] = /usr/local/bin:/usr/bin:/bin
env[TMP] = /tmp
env[TMPDIR] = /tmp
env[TEMP] = /tmp</pre>
Save the file and exit the vim editor.

Next, create a new directory for the session path in the '/var/lib/' directory, and change the owner to the 'nginx' user.

`mkdir -p /var/lib/php/session`

`chown nginx:nginx -R /var/lib/php/session/`

Now start php-fpm and Nginx, then enable the services to start at boot time.

`sudo systemctl start php-fpm`

`sudo systemctl start nginx`

`sudo systemctl enable php-fpm`

`sudo systemctl enable nginx`

<pre>[root@localhost ~]# sudo systemctl start php-fpm
[root@localhost ~]# sudo systemctl start nginx
[root@localhost ~]# sudo systemctl enable php-fpm
Created symlink from /etc/systemd/system/multi-user.target.wants/php-fpm.service to /usr/lib/systemd/system/php-fpm.service.
[root@localhost ~]# sudo systemctl enable nginx
Created symlink from /etc/systemd/system/multi-user.target.wants/nginx.service to /usr/lib/systemd/system/nginx.service.
[root@localhost ~]#
</pre>

PHP7-FPM configuration is done.

# Install and Configure MariaDB
I will use MariaDB for the Nextcloud database. Install the mariadb-server package from the CentOS repository with yum.

`yum -y install mariadb mariadb-server`

Start the MariaDB service and add it to run at boot time.

`systemctl start mariadb`

`systemctl enable mariadb`

Now configure the MariaDB root password.

`mysql_secure_installation`

Type in your root password when requested, and answer Yes to the following four questions.
<pre>Set root password? [Y/n] Y
New password:
Re-enter new password:

Remove anonymous users? [Y/n] Y
Disallow root login remotely? [Y/n] Y
Remove test database and access to it? [Y/n] Y
Reload privilege tables now? [Y/n] Y</pre>

The MariaDB root password has been set, now we can login to the mysql shell to create a new database and a new user for Nextcloud. I will be creating a new database named 'nextcloud_db' and a user '_nextclouduser_' with password '_nextclouduser@_'. These entries will be use to finish the install using the Nextcloud Instillation Wizard at the end of this process.

`mysql -u root -p`

Type in the mysql query below to create a new database and a new user.

`create database nextcloud_db;`

`create user nextclouduser@localhost identified by 'nextclouduser@';`

`grant all privileges on nextcloud_db.* to nextclouduser@localhost identified by 'nextclouduser@';`

`flush privileges;`

`exit`

<pre>[root@localhost ~]# mysql -u root -p
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 2
Server version: 5.5.60-MariaDB MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> create database nextcloud_db;
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> create user nextclouduser@localhost identified by 'nextclouduser@';
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> grant all privileges on nextcloud_db.* to nextclouduser@localhost identified by 'nextclouduser@';
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> flush privileges;
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> exit
Bye
[root@localhost ~]#</pre>

The nextcloud_db database with user 'nextclouduser' has been created.

# Generate a Self-signed SSL Certificate for Nextcloud
In this tutorial, I will run nextcloud with a https connection for the client. You can use free SSL such as let's encrypt or create  self signed SSL certificate. I will create my own self-signed SSL certificate file with the OpenSSL command.

Create a new directory for the SSL file.

`mkdir -p /etc/nginx/cert/`

And generate a new SSL certificate file with the the openssl command below.

`openssl req -new -x509 -days 365 -nodes -out /etc/nginx/cert/nextcloud.crt -keyout /etc/nginx/cert/nextcloud.key`

Finally, change the permission of all certificate files to 600 with chmod.

`chmod 700 /etc/nginx/cert`

`chmod 600 /etc/nginx/cert/*`

# Download and Install Nextcloud
We will download Nextcloud with wget directly to the server, so we have to install wget first. Additionally, we need the unzip program. Install both applications with yum.

`yum -y install wget unzip`

Go to the /tmp directory and download latest stable Nextcloud version from the [Nextcloud website](https://nextcloud.com/install/#instructions-server) with wget.

`cd /tmp`

`wget https://download.nextcloud.com/server/releases/nextcloud-14.0.3.zip`

Extract the nextcloud zip file and move it's content to the '/usr/share/nginx/html/' directory.

`unzip nextcloud*`

`mv nextcloud/ /usr/share/nginx/html/`

Next, go to the Nginx web root directory and create a new 'data' directory for Nextcloud.

`cd /usr/share/nginx/html/`

`mkdir -p nextcloud/data/`

Change the owner of the 'nextcloud' directory to the 'nginx' user and group.

`chown nginx:nginx -R nextcloud/`

# Configure Nextcloud Virtual Host in Nginx
 We've downloaded the Nextcloud source code and configured it to run under the Nginx web server. But we still need to configure a virtual host for Nextcloud. Create a new virtual host configuration file 'nextcloud.conf' in the Nginx 'conf.d' directory.

`cd /etc/nginx/conf.d/`

`vi nextcloud.conf`

Change the server_name variable to either your registered domain name, external IP address, or if your going to access the server remotely through a secure VPN tunnel like I am, the local IP of the host. Then paste the Nextcloud virtual host configuration below.
<pre>upstream php-handler {
    server 127.0.0.1:9000;
    #server unix:/var/run/php/php7.0-fpm.sock;
}

server {
    listen 80;
    listen [::]:80;
    server_name 192.168.0.38;
    # enforce https
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name 192.168.0.38;

    # Use Mozilla's guidelines for SSL/TLS settings
    # https://mozilla.github.io/server-side-tls/ssl-config-generator/
    # NOTE: some settings below might be redundant
    ssl_certificate /etc/nginx/cert/nextcloud.crt;
    ssl_certificate_key /etc/nginx/cert/nextcloud.key;

    # Add headers to serve security related headers
    # Before enabling Strict-Transport-Security headers please read into this
    # topic first.
    add_header Strict-Transport-Security "max-age=15768000;
    includeSubDomains; preload;";
    #
    # WARNING: Only add the preload option once you read about
    # the consequences in https://hstspreload.org/. This option
    # will add the domain to a hardcoded list that is shipped
    # in all major browsers and getting removed from this list
    # could take several months.
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Robots-Tag none;
    add_header X-Download-Options noopen;
    add_header X-Permitted-Cross-Domain-Policies none;
    add_header Referrer-Policy no-referrer;

    # Remove X-Powered-By, which is an information leak
    fastcgi_hide_header X-Powered-By;

    # Remove X-Powered-By, which is an information leak
    fastcgi_hide_header X-Powered-By;

    # Path to the root of your installation
    root /usr/share/nginx/html/nextcloud/;

    location = /robots.txt {
        allow all;
        log_not_found off;
        access_log off;
    }

    # The following 2 rules are only needed for the user_webfinger app.
    # Uncomment it if you're planning to use this app.
    #rewrite ^/.well-known/host-meta /public.php?service=host-meta last;
    #rewrite ^/.well-known/host-meta.json /public.php?service=host-meta-json
    # last;

    location = /.well-known/carddav {
      return 301 $scheme://$host/remote.php/dav;
    }
    location = /.well-known/caldav {
      return 301 $scheme://$host/remote.php/dav;
    }

    # set max upload size
    client_max_body_size 512M;
    fastcgi_buffers 64 4K;

    # Enable gzip but do not remove ETag headers
    gzip on;
    gzip_vary on;
    gzip_comp_level 4;
    gzip_min_length 256;
    gzip_proxied expired no-cache no-store private no_last_modified no_etag auth;
    gzip_types application/atom+xml application/javascript application/json application/ld+json application/manifest+json application/rss+xml application/vnd.geo+json application/vnd.ms-fontobject application/x-font-ttf application/x-web-app-manifest+json application/xhtml+xml application/xml font/opentype image/bmp image/svg+xml image/x-icon text/cache-manifest text/css text/plain text/vcard text/vnd.rim.location.xloc text/vtt text/x-component text/x-cross-domain-policy;

    # Uncomment if your server is build with the ngx_pagespeed module
    # This module is currently not supported.
    #pagespeed off;

    location / {
        rewrite ^ /index.php$request_uri;
    }

    location ~ ^/(?:build|tests|config|lib|3rdparty|templates|data)/ {
        deny all;
    }
    location ~ ^/(?:\.|autotest|occ|issue|indie|db_|console) {
        deny all;
    }

    location ~ ^/(?:index|remote|public|cron|core/ajax/update|status|ocs/v[12]|updater/.+|ocs-provider/.+)\.php(?:$|/) {
        fastcgi_split_path_info ^(.+?\.php)(/.*)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
        fastcgi_param HTTPS on;
        #Avoid sending the security headers twice
        fastcgi_param modHeadersAvailable true;
        fastcgi_param front_controller_active true;
        fastcgi_pass php-handler;
        fastcgi_intercept_errors on;
        fastcgi_request_buffering off;
    }

    location ~ ^/(?:updater|ocs-provider)(?:$|/) {
        try_files $uri/ =404;
        index index.php;
    }

    # Adding the cache control header for js and css files
    # Make sure it is BELOW the PHP block
    location ~ \.(?:css|js|woff|svg|gif)$ {
        try_files $uri /index.php$request_uri;
        add_header Cache-Control "public, max-age=15778463";
        # Add headers to serve security related headers (It is intended to
        # have those duplicated to the ones above)
        # Before enabling Strict-Transport-Security headers please read into
        # this topic first.
        add_header Strict-Transport-Security "max-age=15768000; 
		includeSubDomains; preload;";
        #
        # WARNING: Only add the preload option once you read about
        # the consequences in https://hstspreload.org/. This option
        # will add the domain to a hardcoded list that is shipped
        # in all major browsers and getting removed from this list
        # could take several months.
        add_header X-Content-Type-Options nosniff;
        add_header X-XSS-Protection "1; mode=block";
        add_header X-Robots-Tag none;
        add_header X-Download-Options noopen;
        add_header X-Permitted-Cross-Domain-Policies none;
        add_header Referrer-Policy no-referrer;

        # Optional: Don't log access to assets
        access_log off;
    }

    location ~ \.(?:png|html|ttf|ico|jpg|jpeg)$ {
        try_files $uri /index.php$request_uri;
        # Optional: Don't log access to other assets
        access_log off;
    }
}</pre>

> **note2self**: I had to comment out 'add_header X-Frame-Options "SAMEORIGIN";'.

> see- [#8550](https://github.com/nextcloud/server/issues/8550) | [#8207](https://github.com/nextcloud/server/issues/8207)

Save the file and exit vi.

Now test the Nginx configuration to ensure that there are no error,s- Then restart the service.

`nginx -t`

`systemctl restart nginx`

<pre>[root@localhost ~]# nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
[root@localhost ~]# systemctl restart nginx
[root@localhost ~]#
</pre>

# Configure SELinux Nextcloud
In this tutorial, we will leave SELinux on in enforcing mode, so we need a new package SELinux management tools to configure SELinux for Nextcloud.

Install the SELinux management tools with this command.

`yum -y install policycoreutils-python`

If the package is unavailable use the yum command to help you to find the necessary packages for getting semanage command.

 `yum whatprovides semanage`

<pre>[root@localhost ~]# yum whatprovides semanage
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
 * base: mirror.atlantic.net
 * epel: reflector.westga.edu
 * extras: mirror.atlantic.net
 * updates: mirror.atlantic.net
 * webtatic: us-east.repo.webtatic.com
policycoreutils-python-2.5-22.el7.x86_64 : SELinux policy core python utilities
Repo        : base
Matched from:
Filename    : /usr/sbin/semanage



policycoreutils-python-2.5-22.el7.x86_64 : SELinux policy core python utilities
Repo        : @base
Matched from:
Filename    : /usr/sbin/semanage



[root@localhost ~]#
</pre>

Then execute the commands below as root user to allow Nextcloud to run under SELinux. Remember to change the Nextcloud directory in case you use a different directory.

`semanage fcontext -a -t httpd_sys_rw_content_t '/usr/share/nginx/html/nextcloud/data(/.*)?'`

`semanage fcontext -a -t httpd_sys_rw_content_t '/usr/share/nginx/html/nextcloud/config(/.*)?'`

`semanage fcontext -a -t httpd_sys_rw_content_t '/usr/share/nginx/html/nextcloud/apps(/.*)?'`

`semanage fcontext -a -t httpd_sys_rw_content_t '/usr/share/nginx/html/nextcloud/assets(/.*)?'`

`semanage fcontext -a -t httpd_sys_rw_content_t '/usr/share/nginx/html/nextcloud/.htaccess'`

`semanage fcontext -a -t httpd_sys_rw_content_t '/usr/share/nginx/html/nextcloud/.user.ini'`


`restorecon -Rv '/usr/share/nginx/html/nextcloud/'`

## Firewalld
Next, I will stop, disable and remove the firewalld service. You can chose to use firewalld if you want. I like using a bash script with iptables rules.

Firewalld settings

`firewall-cmd --zone=public --add-port=http/tcp --permanent`

`firewall-cmd --zone=public --add-port=https/tcp --permanent`

`firewall-cmd --reload`

To remove firewalld and use iptables.

`systemctl stop firewalld`

`systemctl disable firewalld`

<pre>
[root@localhost ~]# systemctl stop firewalld
[root@localhost ~]# systemctl disable firewalld
Removed symlink /etc/systemd/system/basic.target.wants/firewalld.service.
Removed symlink /etc/systemd/system/dbus-org.fedoraproject.FirewallD1.service.
</pre>
Remove firewalld

`yum remove firewalld -y`

<pre>
[root@localhost ~]# yum remove firewalld -y

Results

Dependencies Resolved

================================================================================
 Package                 Arch       Version           Repository           Size
================================================================================
Removing:
 firewalld               noarch     0.3.9-14.el7      @centos-base_rbf    2.3 M

Transaction Summary
================================================================================
Remove  1 Package

Installed size: 2.3 M
</pre>
## iptables
Install iptables-services.

`yum install iptables-services -y`

<pre>
[root@centos-rpi3 ~]# yum install iptables-services

Loaded plugins: fastestmirror
base                                                     | 3.6 kB     00:00
extras                                                   | 2.9 kB     00:00
updates                                                  | 2.9 kB     00:00
(1/4): extras/7/armhfp/primary_db                          |  14 kB   00:00
(2/4): base/7/armhfp/group_gz                              | 154 kB   00:00
(3/4): updates/7/armhfp/primary_db                         | 1.0 MB   00:01
(4/4): base/7/armhfp/primary_db                            | 2.6 MB   00:03
Determining fastest mirrors
Resolving Dependencies
--> Running transaction check
---> Package iptables-services.armv7hl 0:1.4.21-16.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package                  Arch           Version              Repository   Size
================================================================================
Installing:
 iptables-services        armv7hl        1.4.21-16.el7        base         49 k

Transaction Summary
================================================================================
Install  1 Package

Total download size: 49 k
Installed size: 24 k
Is this ok [y/d/N]: y
Downloading packages:
warning: /var/cache/yum/armhfp/7/base/packages/iptables-services-1.4.21-16.el7.armv7hl.rpm: Header V4 RSA/SHA1 Signature, key ID 62505fe6: NOKEY
Public key for iptables-services-1.4.21-16.el7.armv7hl.rpm is not installed
iptables-services-1.4.21-16.el7.armv7hl.rpm                |  49 kB   00:00
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
Importing GPG key 0xF4A80EB5:
 Userid     : "CentOS-7 Key (CentOS 7 Official Signing Key) <security@centos.org>"
 Fingerprint: 6341 ab27 53d7 8a78 a7c2 7bb1 24c6 a8a7 f4a8 0eb5
 Package    : centos-userland-release-7-2.1511.el7.centos.0.4.armv7hl (@centos-base_rbf)
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
Is this ok [y/N]: y
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-SIG-AltArch-Arm32
Importing GPG key 0x62505FE6:
 Userid     : "CentOS AltArch SIG - Arm32 (https://wiki.centos.org/SpecialInterestGroup/AltArch/Arm32) <security@centos.org>"
 Fingerprint: 4d9e 39f1 499c a21d d289 77f8 cafe f11b 6250 5fe6
 Package    : centos-userland-release-7-2.1511.el7.centos.0.4.armv7hl (@centos-base_rbf)
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-SIG-AltArch-Arm32
Is this ok [y/N]: y
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : iptables-services-1.4.21-16.el7.armv7hl                      1/1
  Verifying  : iptables-services-1.4.21-16.el7.armv7hl                      1/1

Installed:
  iptables-services.armv7hl 0:1.4.21-16.el7

Complete!</pre>
Start and enable iptables

`systemctl start iptables`

`systemctl enable iptables`
<pre>
[root@localhost ~]# systemctl start iptables
[root@localhost ~]# systemctl enable iptables

Created symlink from /etc/systemd/system/basic.target.wants/iptables.service to /usr/lib/systemd/system/iptables.service.</pre>

## Firewall using iptables
Now that firewalld was ripped out and the iptables-services package was installed. I'm going to use a bash script with iptables rules.

**Make sure to add your ip addresses to the iptables config below so you don't get locked out of the server through SSH.**

Create file using vi.

`vi nextcloud.fw`
<pre>#!/bin/bash
#
##########
#
your_ipv4=55.55.55.55                     #change you ipv4 for ssh
your_ipv6_subnet=2001:5555:5555:5555      #change you ipv6 subnet for ssh
# 
#######################################################################
#      iptables rules
#######################################################################
#
# Flush current V4 polices
iptables -t nat -F
iptables -t mangle -F
iptables -F
iptables -X

# Set default chain policies
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT DROP

# Allow loopback on localhost
iptables -A INPUT -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT

# Allow on local network
iptables -A INPUT -s 192.168.0.1/24 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow incoming SSH
iptables -A INPUT -p tcp -s $your_ipv4 --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A INPUT -p tcp -s 192.168.0.1/24 --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow HTTPS for Nextcloud (default)
iptables -A INPUT -p tcp --dport 443 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A OUTPUT -p tcp --dport 443 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow HTTP for Nextcloud (default)
iptables -A INPUT -p tcp --dport 80 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A OUTPUT -p tcp --dport 80 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow STMP for Nextcloud
iptables -A INPUT -p tcp --dport 25 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A OUTPUT -p tcp --dport 25 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow MYSQL for Nextcloud
iptables -A INPUT -p tcp --dport 3306 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A OUTPUT -p tcp --dport 3306 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow cslistener for Nextcloud
iptables -A INPUT -p tcp --dport 9000 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A OUTPUT -p tcp --dport 9000 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow established sessions to receive traffic
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables -A OUTPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables -A FORWARD -m state --state RELATED,ESTABLISHED -j ACCEPT

# Drop null packets
iptables -I INPUT -p tcp --tcp-flags ALL NONE -j DROP

# DROP syn-flood packets
iptables -I INPUT -p tcp ! --syn -m state --state NEW -j DROP

# DROP XMAS packets
iptables -I INPUT -p tcp --tcp-flags ALL ALL -j DROP

##########################

# Save Changes
service iptables save

# Service
systemctl restart iptables
systemctl status iptables

#######################################################################
#      ip6tables rules
#######################################################################
#
# Flush current V6 polices
ip6tables -t nat -F
ip6tables -t mangle -F
ip6tables -F
ip6tables -X

# Set default chain policies IPv6
ip6tables -P INPUT DROP
ip6tables -P FORWARD DROP
ip6tables -P OUTPUT DROP

# Accept local loopback
ip6tables -A INPUT -i lo -j ACCEPT
ip6tables -A OUTPUT -o lo -j ACCEPT

# Chain for preventing SSH brute-force attacks.
# Permits 10 new connections within 5 minutes from a single host then drops 
# incoming connections from that host. Beyond a burst of 100 connections we 
# log at up 1 attempt per second to prevent filling of logs.
ip6tables -N SSHBRUTE
ip6tables -A SSHBRUTE -m recent --name SSH --set
ip6tables -A SSHBRUTE -m recent --name SSH --update --seconds 300 --hitcount 10 -m limit --limit 1/second --limit-burst 100 -j LOG --log-prefix "ip6tables[SSH-brute]: "
ip6tables -A SSHBRUTE -m recent --name SSH --update --seconds 300 --hitcount 10 -j DROP
ip6tables -A SSHBRUTE -j ACCEPT

# Chain for preventing ping flooding - up to 6 pings per second from a single 
# source, again with log limiting. Also prevents us from ICMP REPLY flooding 
# some victim when replying to ICMP ECHO from a spoofed source.
ip6tables -N ICMPFLOOD
ip6tables -A ICMPFLOOD -m recent --set --name ICMP --rsource
ip6tables -A ICMPFLOOD -m recent --update --seconds 1 --hitcount 6 --name ICMP --rsource --rttl -m limit --limit 1/sec --limit-burst 1 -j LOG --log-prefix "ip6tables[ICMP-flood]: "
ip6tables -A ICMPFLOOD -m recent --update --seconds 1 --hitcount 6 --name ICMP --rsource --rttl -j DROP
ip6tables -A ICMPFLOOD -j ACCEPT

# Permit needed ICMP packet types for IPv6 per RFC 4890.
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 1   -j ACCEPT
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 2   -j ACCEPT
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 3   -j ACCEPT
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 4   -j ACCEPT
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 133 -j ACCEPT
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 134 -j ACCEPT
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 135 -j ACCEPT
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 136 -j ACCEPT
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 137 -j ACCEPT
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 141 -j ACCEPT
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 142 -j ACCEPT
ip6tables -A INPUT -s fe80::/10 -p ipv6-icmp --icmpv6-type 130 -j ACCEPT
ip6tables -A INPUT -s fe80::/10 -p ipv6-icmp --icmpv6-type 131 -j ACCEPT
ip6tables -A INPUT -s fe80::/10 -p ipv6-icmp --icmpv6-type 132 -j ACCEPT
ip6tables -A INPUT -s fe80::/10 -p ipv6-icmp --icmpv6-type 143 -j ACCEPT
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 148 -j ACCEPT
ip6tables -A INPUT              -p ipv6-icmp --icmpv6-type 149 -j ACCEPT
ip6tables -A INPUT -s fe80::/10 -p ipv6-icmp --icmpv6-type 151 -j ACCEPT
ip6tables -A INPUT -s fe80::/10 -p ipv6-icmp --icmpv6-type 152 -j ACCEPT
ip6tables -A INPUT -s fe80::/10 -p ipv6-icmp --icmpv6-type 153 -j ACCEPT

# Permit IMCP echo requests (ping) and use ICMPFLOOD chain for preventing ping 
# flooding.
ip6tables -A INPUT -p ipv6-icmp --icmpv6-type 128 -j ICMPFLOOD

# Allow link local addresses
ip6tables -A INPUT -s fe80::/10 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow incoming SSH
ip6tables -A INPUT -p tcp -s $your_ipv6_subnet::/56 -m tcp --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT
ip6tables -A INPUT -p tcp --dport 22 --syn -m conntrack --ctstate NEW -j SSHBRUTE

# Allow HTTPS for Nextcloud (default)
ip6tables -A INPUT -p tcp --dport 443 -m state --state NEW,ESTABLISHED -j ACCEPT
ip6tables -A OUTPUT -p tcp --dport 443 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow HTTP for Nextcloud (default)
ip6tables -A INPUT -p tcp --dport 80 -m state --state NEW,ESTABLISHED -j ACCEPT
ip6tables -A OUTPUT -p tcp --dport 80 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow STMP for Nextcloud
#ip6tables -A INPUT -p tcp --dport 25 -m state --state NEW,ESTABLISHED -j ACCEPT
ip6tables -A OUTPUT -p tcp --dport 25 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow MYSQL for Nextcloud
#ip6tables -A INPUT -p tcp --dport 3306 -m state --state NEW,ESTABLISHED -j ACCEPT
ip6tables -A OUTPUT -p tcp --dport 3306 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow cslistener for Nextcloud
ip6tables -A INPUT -p tcp --dport 9000 -m state --state NEW,ESTABLISHED -j ACCEPT
#ip6tables -A OUTPUT -p tcp --dport 9000 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow established sessions to receive traffic
ip6tables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
ip6tables -A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
ip6tables -A OUTPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
ip6tables -A FORWARD -m state --state RELATED,ESTABLISHED -j ACCEPT

# Drop non-conforming packets, such as malformed headers, etc.
ip6tables -A INPUT -m conntrack --ctstate INVALID -j DROP

# Drop null packets
ip6tables -I INPUT -p tcp --tcp-flags ALL NONE -j DROP

# DROP syn-flood packets
ip6tables -I INPUT -p tcp ! --syn -m state --state NEW -j DROP

# DROP XMAS packets
ip6tables -I INPUT -p tcp --tcp-flags ALL ALL -j DROP

# Block remote packets claiming to be from a loopback address.
ip6tables -A INPUT -s ::1/128 ! -i lo -j DROP

###########################

# Save Changes
service ip6tables save

# Service
systemctl restart ip6tables
systemctl status ip6tables

#######################################################################
#      End of rules
#######################################################################</pre>

Make the file executable.

`chmod +x nextcloud.fw`

Execute by:

`./nextcloud.fw`

All the server configuration is done.

# Nextcloud Installation Wizard
Open a web browser and type in your Nextcloud domain name, you will be redirected to the secure https connection. I used a local IP so mine is: 192.168.0.38. Local IP or external IP will be be directed to a unsecured connection.

`https://192.168.0.38`

Type in your desired admin user name and password, configure the database for MySQL/MarianDB then type in your database credentials.

In my example your credentials would be:
<pre> 
username = nextclouduser
password = nextclouduser@
database = nextcloud_db
host = localhost</pre>

The Nextcloud Admin Dashboard (File Manager) should appear.

Nextcloud has been installed with Nginx, PHP7-FPM, and MariaDB on a CentOS 7 Server.

## To change the domain after setup or need to make changes to the config.php
If you want to change the domain name (I.e. 192.168.0.38) after set up you need to change it in two locations.

`vi /usr/share/nginx/html/nextcloud/config/config.php`

And again in the nextcloud.conf we set up earlier.

`vi /etc/nginx/conf.d/nextcloud.conf`

## Security and setup warnings.

If you get error <pre>The PHP OPcache is not properly configured. 
For better performance it is recommended to use the following settings in the php.ini:
opcache.enable=1
opcache.enable_cli=1
opcache.interned_strings_buffer=8
opcache.max_accelerated_files=10000
opcache.memory_consumption=128
opcache.save_comments=1
opcache.revalidate_freq=1</pre>

Change OPcache settings by:

`vi /etc/php.d/10-opcache.ini`

If you get error <pre>No memory cache has been configured. To enhance performance, please configure a memcache, 
if available</pre> 
This error can be ignored. It's only viable if hosting Nextcloud with a vast amount of people connecting.

You can configure  memcache by:

`pecl install apcu`

After APCu’s installed, enable the extension by creating a configuration file for it.

`vi /etc/opt/remi/php71/php.d/20-apcu.ini`

<pre>; APCu php extension
extension=apcu.so</pre>













