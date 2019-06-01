# Using CentOS 7.5.1804 Minimal on the Raspberry PI 3 to host SoftEther VPN server and tunnel dual stack IPv4/IPv6.

Published: September 18, 2018

## Interduction
The purpose of this Wiki is to describe how to install CentOS 7 Minimal on the Raspberry PI 3 and set up SoftEther VPN Server to tunnel dual stack IPv4/IPv6. SoftEther VPN is an open source VPN solution that can be used for a secure client remote access VPN. It supports most portable devices and operating systems as well as emulating several other VPN servers such as OpenVPN, MS-SSTP and Cisco L2TP/IPsec.

## Purpose
This VPN server will is set up behind NAT on my LAN. Instead of allowing a 3rd party RDP like TeamViewer access to my network and data, I will be using the VPN connection to securely join my LAN in order to use TightVNC or Windows Remote Desktop which will only be allowed access to LAN. The VPN will also be use to encrypt all data in 256AES-SHA256 going through my cellular connection 24h/365d. 

## Raspberry PI 3
At the cost of $35 and an additional $20 to $30 in accessories the Pi3 is a steal for a server providing reasonably light-weight services or workloads.

## PI3 Specifications

* A 1.2GHz 64-bit quad-core ARMv8 CPU
* 802.11n Wireless LAN
* Bluetooth 4.1
* Bluetooth Low Energy (BLE)
* 1GB RAM
* 4 USB ports
* 40 GPIO pins
* Full HDMI port
* Ethernet port
* Combined 3.5mm audio jack and composite video
* Camera interface (CSI)
* Display interface (DSI)
* Micro SD card slot (now push-pull rather than push-push)
* VideoCore IV 3D graphics core

## Install CentOS 7
### General information
https://wiki.centos.org/SpecialInterestGroup/AltArch/Arm32/RaspberryPi3

***

Root Password

The default root password is centos.

***

### Media
Begin, by obtaining the CentOS media from:

http://mirror.centos.org/altarch/7/isos/armhfp

### Create
There are number of methods, I used Win32DiskImager.

https://sourceforge.net/projects/win32diskimager/

## README
There is a /README file that describes remaining steps to complete the Raspbery PI 3 setup including how to expand the root (/) partition to capacity of the media.
Follow the instructions to expand the root filesystem.

<pre> [root@localhost ~]# cat /root/README
== CentOS 7 userland ==

If you want to automatically resize your / partition, just type the following (as root user):`
rootfs-expand</pre> 
Expand the root partition
<pre>[root@localhost ~]# rootfs-expand
/dev/mmcblk0p3 /dev/mmcblk0 3
Extending partition 3 to max size ....
CHANGED: partition=3 start=2369536 old: size=2928640 end=5298176 new: size=28746719,end=31116255
Resizing ext4 filesystem ...
resize2fs 1.42.9 (28-Dec-2013)
Filesystem at /dev/mmcblk0p3 is mounted on /; on-line resizing required
old_desc_blocks = 1, new_desc_blocks = 2
The filesystem on /dev/mmcblk0p3 is now 3593339 blocks long.

Done.</pre>

## Services
Immediately after installation, execute `systemctl` and note the two failing services network and kdump. I did the following:

**network.service**

Executing `systemctl start network` resulted with an error: "Failed to start LSB: Bring up/down networking."
Executing `journalctl -xe` shows the error message "NetworkManager[282]: <info>  [1537447930.0009] audit: op="connection-activate" uuid="85810e29-e837-1d48-f5e7-9cd60d5a0ee4" name="System link" result="fail" reason="No suitable device found for this connection.

Executing `journalctl -u NetworkManager` produced a result "ifcfg-rh: new connection /etc/sysconfig/network-scripts/ifcfg-link (85810e29-e837-1d48-f5e7-9cd60d5a0ee4,"System link")"

The solution is to delete the "System link" ifcfg file by `rm /etc/sysconfig/network-scripts/ifcfg-link` and starting network.service by `service network start`.

**kdump.service**

Executing `systemctl start kdump` then `journalctl -xe` shows the message "Kdump not supported on this kernel." Disable the service by executing `systemctl disable kdump`.


## Disable Wifi/Bluetooth

There's no need for the wireless adapter or Bluetooth for this server. Disabling the devices will increase security and reduce electrical / heat.

<pre> [root@localhost ~]# vi /etc/modprobe.d/raspi-blklst.conf </pre>
Add
<pre>
#wifi
blacklist brcmfmac
blacklist brcmutil

#bt
blacklist btbcm
blacklist hci_uart</pre>
Since I have no intention of using wireless, disable the wpa_suplicant service using `systemctl disable wpa_supplicant.service`.

Reference: http://raspberrypi.stackexchange.com/questions/43720/disable-wifi-wlan0-on-pi-3#43721

## firewalld
I am not a fan of firewalld on CentOS Minimal installations, I prefer to work directly with a iptables in a bash script as you'll see later.

Stop and disable firewalld.
<pre>
[root@localhost ~]# systemctl stop firewalld
[root@localhost ~]# systemctl disable firewalld
Removed symlink /etc/systemd/system/basic.target.wants/firewalld.service.
Removed symlink /etc/systemd/system/dbus-org.fedoraproject.FirewallD1.service.
</pre>
Remove firewalld
<pre>
[root@centos-rpi3 ~]# yum remove firewalld -y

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
Enable iptables
<pre>
[root@localhost ~]# systemctl enable iptables

Created symlink from /etc/systemd/system/basic.target.wants/iptables.service to /usr/lib/systemd/system/iptables.service.</pre>

## Host Name
Use hostnamectl to set host name. (you can name the server what ever you want)
<pre>
[root@localhost ~]# hostnamectl set-hostname raspberrypi
[root@raspberrypi ~]# hostnamectl

   Static hostname: raspberrypi
         Icon name: computer
        Machine ID: c76851c595a149019a820533c3ccec08
           Boot ID: 9d54034c55c84cbda2f3dcf8f7f229e2
  Operating System: CentOS Linux 7 (Core)
       CPE OS Name: cpe:/o:centos:centos:7
            Kernel: Linux 4.1.19-v7
      Architecture: arm</pre>

## Update
Update the system and reboot.
<pre>
[root@raspberrypi ~]# yum update -y && reboot</pre>

## Add username
Add a user name to the server and a set password. This will end up helping secure your server later.
<pre>
[root@raspberrypi ~]# useradd |your_username| </pre>
<pre>
[root@raspberrypi ~]# passwd |your_username|
Changing password for user |your_username|.
New password:
Retype new password:
passwd: all authentication tokens updated successfully.</pre>

## Sudo privileges
Give your username sudo privileges.
<pre>
[root@raspberrypi ~]# visudo </pre>
Scroll down the config until you see 
<pre>
##
## Allow root to run any commands anywhere
root    ALL=(ALL)       ALL</pre>
Add your username and grant privileges.
<pre>
##
## Allow root to run any commands anywhere
root    ALL=(ALL)       ALL
your_username    ALL=(ALL)       ALL</pre>

# Installing SoftEther
## General information
https://www.softether.org/

## Install Requirements
After the base OS installation and configuration, install SoftEther VPN Server's build dependencies.

Requirements

* gcc software
* binutils software
* tar, gzip or other software for extracting package files
* chkconfig system utility
* cat, cp or other basic file operation utility
* EUC-JP, UTF-8 or other code page table for use in a Japanese language environment
* libc (glibc) library
* zlib library
* openssl library
* readline library
* ncurses library
* pthread library

To meet the requirements above, execute the command below to the install the packages and their dependencies.
<pre>
[root@raspberrypi ~]# yum install gcc zlib-devel openssl-devel readline-devel ncurses-devel wget which make -y </pre>
Results
<pre>
Dependencies Resolved

================================================================================
 Package                 Arch       Version                   Repository   Size
================================================================================
Installing:
 gcc                     x86_64     4.8.5-4.el7               base         16 M
 ncurses-devel           x86_64     5.9-13.20130511.el7       base        713 k
 openssl-devel           x86_64     1:1.0.1e-51.el7_2.5       updates     1.2 M
 readline-devel          x86_64     6.2-9.el7                 base        138 k
 zlib-devel              x86_64     1.2.7-15.el7              base         50 k
Installing for dependencies:
 cpp                     x86_64     4.8.5-4.el7               base        5.9 M
 glibc-devel             x86_64     2.17-106.el7_2.8          updates     1.0 M
 glibc-headers           x86_64     2.17-106.el7_2.8          updates     663 k
 kernel-headers          x86_64     3.10.0-327.28.2.el7       updates     3.2 M
 keyutils-libs-devel     x86_64     1.5.8-3.el7               base         37 k
 krb5-devel              x86_64     1.13.2-12.el7_2           updates     649 k
 libcom_err-devel        x86_64     1.42.9-7.el7              base         30 k
 libmpc                  x86_64     1.0.1-3.el7               base         51 k
 libselinux-devel        x86_64     2.2.2-6.el7               base        174 k
 libsepol-devel          x86_64     2.1.9-3.el7               base         71 k
 libverto-devel          x86_64     0.2.5-4.el7               base         12 k
 mpfr                    x86_64     3.1.1-4.el7               base        203 k
 pcre-devel              x86_64     8.32-15.el7_2.1           updates     479 k

Transaction Summary
================================================================================
Install  5 Packages (+13 Dependent packages)

Total download size: 31 M
Installed size: 67 M
Is this ok [y/d/N]:</pre>
## Firewall using iptables
If you followed my CentOS 7 Minimal guide so far, firewalld was ripped out and the iptables-services package was installed.
Configure the IP addresses for your network.

Create file, `vi softether.fw`
<pre>
#!/bin/bash
#
#######################################################################
#      IP Address config
#######################################################################
#
IPV4_LAN=192.168.0.1/24                            #Your LAN IPv4 subnet
IPV4_ADDR=55.55.55.55                              #Your public IPv4 address
IPV6_GLOBAL=2602:9001:3C8A:101::/56                #Your IPv6 global unicast subnet
IPV6_LINK=fe80::/64                                #Your IPv6 link local subnet (No need to change this one.)
#
#######################################################################
#      iptables rules
#######################################################################
# Flush current V4 polices
iptables -t nat -F
iptables -t mangle -F
iptables -F
iptables -X

# Set default chain policies
iptables -P OUTPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P INPUT DROP

# Drop null packets
iptables -I INPUT -p tcp --tcp-flags ALL NONE -j DROP

# DROP syn-flood packets
iptables -I INPUT -p tcp ! --syn -m state --state NEW -j DROP

# DROP XMAS packets
iptables -I INPUT -p tcp --tcp-flags ALL ALL -j DROP

# Accept on localhost
iptables -A INPUT -i lo -j ACCEPT

# Accept on local network
iptables -A INPUT -s $IPV4_LAN -j ACCEPT

# Accept incoming SSH
iptables -A INPUT -p tcp -s $IPV4_ADDR -m tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp -s $IPV4_LAN -m tcp --dport 22 -j ACCEPT

# Accept incoming HTTPS for SoftEther (default)
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Accept incoming OpenVPN
iptables -A INPUT -p udp --dport 1194 -j ACCEPT

# Accept incoming IPsec (optional)
#iptables -A INPUT -p udp --dport 500 -j ACCEPT
#iptables -A INPUT -p udp --dport 4500 -j ACCEPT

# Allow established sessions to receive traffic
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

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
ip6tables -A OUTPUT -j ACCEPT
ip6tables -A FORWARD -j ACCEPT
ip6tables -A INPUT -j DROP

# Drop null packets
ip6tables -I INPUT -p tcp --tcp-flags ALL NONE -j DROP

# DROP syn-flood packets
ip6tables -I INPUT -p tcp ! --syn -m state --state NEW -j DROP

# DROP XMAS packets
ip6tables -I INPUT -p tcp --tcp-flags ALL ALL -j DROP

# Accept on localhost
ip6tables -A INPUT -i lo -j ACCEPT

# Accept on local network
ip6tables -A INPUT -s $IPV6_GLOBAL -j ACCEPT

# Accept incoming SSH
ip6tables -A INPUT -p tcp -s $IPV6_GLOBAL -m tcp --dport 22 -j ACCEPT
ip6tables -A INPUT -p tcp -s $IPV6_LINK -m tcp --dport 22 -j ACCEPT

# Accept incoming HTTPS for SoftEther (default)
ip6tables -A INPUT -p tcp --dport 443 -j ACCEPT

# Accept incoming OpenVPN
ip6tables -A INPUT -p udp --dport 1194 -j ACCEPT

# Allow established sessions to receive traffic
ip6tables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Forwarding rules for IPv6
ip6tables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Save Changes
service ip6tables save

# Service
systemctl restart ip6tables
systemctl status ip6tables

#######################################################################
#      End of rules
#######################################################################</pre>
Set the file to executable using `chmod +x softether.fw` then execute `./softether.fw`.

## Install SoftEther VPN Server
Using a browser, go to http://www.softether-download.com/en.aspx and locate the version of the product to install. SoftEther VPN/SoftEther VPN Server/Linux/ARM EABI (32bit). Copy link location for the RTM version (not Beta) to download using wget.
<pre>
[root@raspberrypi ~]# wget https://www.softether-download.com/files/softether/v4.25-9656-rtm-2018.01.15-tree/Linux/SoftEther_VPN_Server/32bit_-_ARM_EABI/softether-vpnserver-v4.25-9656-rtm-2018.01.15-linux-arm_eabi-32bit.tar.gz </pre>
### Extract & Compile
Extract the archive using tar
<pre> 
[root@raspberrypi ~]# tar xzvf softether-vpnserver* </pre>
### Make or Compile SoftEther
<pre>
[root@raspberrypi ~]# cd vpnserver</pre>
<pre>
[root@raspberrypi vpnserver ~]# make
[root@raspberrypi vpnserver ~]cd</pre>
Move vpnserver to /usr/local
<pre>
[root@raspberrypi ~]# mv vpnserver /usr/local
[root@raspberrypi ~]# cd /usr/local/vpnserver</pre>
### Update file permissions
<pre>
[root@raspberrypi vpnserver ~]# chmod 600 *
[root@raspberrypi vpnserver ~]# chmod 700 vpnserver
[root@raspberrypi vpnserver ~]# chmod 700 vpncmd</pre>
## Create init Script
Create a init script to auto-start/stop SoftEther with `vi /etc/init.d/vpnserver`
<pre>#!/bin/sh
# chkconfig: 2345 99 01
# description: SoftEther VPN Server
DAEMON=/usr/local/vpnserver/vpnserver
LOCK=/var/lock/subsys/vpnserver
test -x $DAEMON || exit 0
case "$1" in
start)
$DAEMON start
touch $LOCK
;;
stop)
$DAEMON stop
rm $LOCK
;;
restart)
$DAEMON stop
sleep 3
$DAEMON start
;;
*)
echo "Usage: $0 {start|stop|restart}"
exit 1
esac
exit 0</pre>

Update file permissions
<pre>[root@raspberrypi vpnserver ~]# chmod 755 /etc/init.d/vpnserver</pre>
Start the VPN server
<pre>[root@raspberrypi vpnserver ~]# /etc/init.d/vpnserver start</pre>
Add VPN server to chkconfig to auto start on boot.
<pre>[root@raspberrypi vpnserver ~]# chkconfig --add vpnserver
[root@raspberrypi vpnserver ~]# cd</pre>

## Disable root ssh login
<pre>[root@raspberrypi ~]# vi /etc/ssh/sshd_config</pre>
Scroll down until you see Authentication
<pre># Authentication:

#LoginGraceTime 2m
#PermitRootLogin yes
#StrictModes yes
#MaxAuthTries 6
#MaxSessions 10</pre>
Uncomment and change PermitRootLogin to no
<pre>
# Authentication:

#LoginGraceTime 2m
PermitRootLogin no
#StrictModes yes
#MaxAuthTries 6
#MaxSessions 10</pre>
Then restart sshd with `service sshd restart`.
From here on out you have to login to ssh with the username and password you created.

## Monitor CPU/GPU temp of Raspberry Pi

### Raspberry Pi get temperature
Create a simple bash script called rpi-temp.sh to see both ARM CPU and GPU temperature of Raspberry Pi.

`[root@raspberrypi ~]# vi rpi-temp.sh`

    #!/bin/bash
    # Script: rpi-temp.sh
    # Purpose: Display the ARM CPU and GPU  temperature of Raspberry Pi 2/3 
    # -------------------------------------------------------
    cpu=$(</sys/class/thermal/thermal_zone0/temp)
    echo "$(date) @ $(hostname)"
    echo "-------------------------------------------"
    echo "GPU => $(/bin/vcgencmd measure_temp)"
    echo "CPU => $((cpu/1000))'C"

Save and close the file. 

Set permission:
`[root@raspberrypi ~]# chmod +x rpi-temp.sh`

Run to get temps:
`[root@raspberrypi ~]# ./rpi-temp.sh`

Sample outputs:
<pre>Sat Jun  1 18:35:44 UTC 2019 @ raspberrypi
-------------------------------------------
GPU => temp=54.8'C
CPU => 55'C
</pre>















