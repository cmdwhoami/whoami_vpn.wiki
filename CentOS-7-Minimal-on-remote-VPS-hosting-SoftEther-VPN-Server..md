# SoftEther VPN Server on remote CentOS 7 VPS

## Introduction
The purpose of this Wiki is to describe how to install SoftEther VPN Server on CentOS 7 Minimal on a remote Virtual Private Server and set up SoftEther to tunnel IPv4 in order to use the remote IP address of the VPS. SoftEther VPN is an open source VPN solution that can be used for a secure remote access VPN.

## Server Requirements 
OpenVZ Linux VPS (the smallest plan will do the job). I.e. 

* 1 CPU Core Allocation.
* 128MB Dedicated RAM
* 10GB Secured Disk Space
* 500GB Bandwidth
* 1 IPv4 Address
* 30 IPv6 Addresses
* 100Mbps Port Speed

You will also want the ability to enable TUN/TAP to use the bridged method. Enabling TUN/TAP is usually accomplished through the Solus Control panel. If there isn't an option in Solus you may need to open a support ticket and ask to have it enabled. If enabling TUN/TAP is not possible you can enable Secure NAT in SoftEther Server Manager instead of bridging to TAP interface. The bridged method gives better performance, a MTU of 1500, and makes the VPN connection look exactly like a wired Ethernet connection to VPN detection sites or any other websites you may be trying to deceive.

## Software Requirements
* [Putty](https://www.putty.org/) SSH client
* [SoftEther Server Manager](https://www.softether-download.com/en.aspx?product=softether)
* [SoftEther Client](https://www.softether-download.com/en.aspx?product=softether)

This configuration consists of two main parts. The first is installing SoftEther on the VPS via SSH using Putty. The Second will be configuring SoftEther using SoftEther Server Manager.

## Part 1: Setting up the remote Virtual Private Server and installing SoftEther.

Open up putty and enter the IP address provided by your VPS provider, leave port as 22, and click open.

Log in as root and enter your password.

The first thing we are going to do is update CentOS to make sure all out packages are up to date.

`yum -y update`

Next we're going to create a user in order to help protect our server. In my example my user will be "whoami". Then we will set a password for the new user.

`usradd whoami`

`passwd whoami`

Now we're going to give our new user sudo privileges.

`visudo`

Scroll down until you see:
<pre>## The COMMANDS section may have other options added to it.
##
## Allow root to run any commands anywhere
root    ALL=(ALL)       ALL</pre>

Scroll down to the line under: root ALL=(ALL) ALL and add your user like I do below.
<pre>## The COMMANDS section may have other options added to it.
##
##Allow root to run any commands anywhere
root    ALL=(ALL)       ALL
whoami    ALL=(ALL)       ALL</pre>

## Installing SoftEther
### Requirements
* gcc software
* binutils software
* tar, gzip or other software for extracting package files
* chkconfig system utility
* cat, cp or other basic file operation utility
* libc (glibc) library
* zlib library
* openssl library
* readline library
* ncurses library
* pthread library
* wget
* make
* which

To meet the requirements above, execute the command below to the install the packages and their dependencies.

`yum install gcc zlib-devel openssl-devel readline-devel ncurses-devel wget which make -y`

Now we are ready to download SoftEther using wget. Go to [SoftEther's Download page](https://www.softether-download.com/en.aspx?product=softether) and copy and past the download link of the latest RTM version of SoftEther VPN Server for Linux (64bit).

`wget https://github.com/SoftEtherVPN/SoftEtherVPN_Stable/releases/download/v4.25-9656-rtm/softether-vpnserver-v4.25-9656-rtm-2018.01.15-linux-x64-64bit.tar.gz`

Now we need to compile SoftEther from source.

Extract the files.

`tar xzvf softether-vpnserver*`

CD into the folder.

`cd vpnserver`

Make.

`make`

CD out of the folder.

`cd`

Move the vpnserver folder to /usr/local

`mv vpnserver /usr/local`

CD back into the vpnserver folder.

`cd /usr/local/vpnserver`

Change access permissions to the files.

`chmod 600 *`

`chmod 700 vpnserver`

`chmod 700 vpncmd`

Next we're going to create a init script to start the SoftEther at boot.

`vi /etc/init.d/vpnserver`

Copy and paste the script below into the file.
<pre>#!/bin/sh
### BEGIN INIT INFO
# Provides:          vpnserver
# Required-Start:    $network $remote_fs
# Required-Stop:     $network $remote_fs
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: SoftEther VPN Server
### END INIT INFO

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

Now create directory /var/lock/subsys (the directory may already exist).

`mkdir /var/lock/subsys`

Change access permissions to the init script.

`chmod 755 /etc/init.d/vpnserver`

If you'd like to prevent the vpn server from creating logs and logging IP addresses you can block root write access to the log folders by changing attributes and making them imitable.

Make sure you are in /usr/local/vpnserver

`cd /usr/local/vpnserver`

`chattr +i server_log`

`chattr +i packet_log` 

`chattr +i security_log`

Now we're ready to start the VPN server.

`/etc/init.d/vpnserver start`

And activate the VPN service.

`chkconfig --add vpnserver`









 














