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

The first thing we are going to do is update CentOS to make sure all packages are up to date.

`yum -y upgrade`

Next we're going to create a user in order to help protect our server. In my example my user will be "whoami". Then we will set a password for the new user.

`useradd whoami`

`passwd whoami`

Now we're going to give our new user sudo privileges.

`visudo`

If you receive the error message: <pre>-bash: visudo: command not found</pre>

`yum install sudo`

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

`wget https://github.com/SoftEtherVPN/SoftEtherVPN_Stable/releases/download/v4.29-9680-rtm/softether-vpnserver-v4.29-9680-rtm-2019.02.28-linux-x64-64bit.tar.gz`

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

CD out of the folder.

`cd`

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
TAP_ADDR=192.168.30.1
TAP_INTERFACE=tap_soft

     test -x $DAEMON || exit 0
     case "$1" in
     start)
     $DAEMON start
     touch $LOCK
     sleep 3
#####################################################
#       Push IPv4 to TAP_INTERFACE.                      
#####################################################
#
# Assign $TAP_ADDR to our tap interface
/sbin/ifconfig $TAP_INTERFACE $TAP_ADDR
#
#####################################################
#             End of push.                                         
#####################################################
     sleep 4
     service dnsmasq start
;;
     stop)
     $DAEMON stop
     rm $LOCK
;;
restart)
     $DAEMON stop
     sleep 3
     $DAEMON start
     sleep 3
######################################################
#       Push IPv4 to TAP_INTERFACE.                       
######################################################
#
# Assign $TAP_ADDR to our tap interface
/sbin/ifconfig $TAP_INTERFACE $TAP_ADDR
#
######################################################
#               End of push.                                        
######################################################
     sleep 4
     service dnsmasq restart
;;
*)
     echo "Usage: $0 {start|stop|restart}"
     exit 1
     esac
exit 0
</pre>

Now create directory /var/lock/subsys (the directory may already exist).

`mkdir /var/lock/subsys`

Change access permissions to the init script.

`chmod 755 /etc/init.d/vpnserver`

Before I start SoftEther VPN server, I block it from calling home with it's built in DDNS function to prevent it from giving up information about my server.

`iptables -A OUTPUT -m state --state RELATED,ESTABLISHED -j ACCEPT`

`iptables -A OUTPUT -j REJECT`

Now we're ready to start & stop the VPN server in order to create the vpn_server.config so we can disable the built in DDnsClient.

`/etc/init.d/vpnserver start`

Let it start, then stop it by:

`/etc/init.d/vpnserver stop`

Now go into the vpn_server.config to disable the DDnsClient.

`vi /usr/local/vpnserver/vpn_server.config`

In the declare DDnsClient section change bool Disabled from false to true like the example below.

<pre> declare DDnsClient
        {
                bool Disabled true</pre>

Delete the iptables rules we used to block outgoing traffic.

`iptables -D OUTPUT -j REJECT`

`iptables -D OUTPUT -m state --state RELATED,ESTABLISHED -j ACCEPT`

Now we're ready to start the VPN server.

`/etc/init.d/vpnserver`


Don't be alarmed by the errors:
SIOCSIFADDR: No such device
tap_soft: unknown interface: No such device
dnsmasq: unrecognized service

We haven't created a tap interface or installed dnsmasq yet.

And activate the VPN service by:

`chkconfig --add vpnserver`

CD out of the folder.

`cd`

Now install dnsmasq, our dhcp server for the tap_interface we will be using.

`yum install dnsmasq -y`

I like to use itables so will will remove firewalld and installing iptables-services.

`systemctl disable firewalld`

`systemctl stop firewalld`

`yum remove firewalld -y`

`yum install iptables-services -y`

`systemctl enable iptables`

Now change dnsmasq.conf to dnsmasq.backup.

`cd /etc`

`mv dnsmasq.conf /etc/dnsmasq.backup`

Then back out of /etc

`cd`

Then we will load our dnsmasq.conf

`vi /etc/dnsmasq.conf`


Copay and paste the script below to the file.
<pre>##################################################################################
# SoftEther VPN server dnsmasq.conf
################################################################################## Interface Settings

# If you want dnsmasq to listen for DHCP and DNS requests only on
# specified interfaces (and the loopback) give the name of the
# interface (eg eth0) here.
# Repeat the line for more than one interface.
interface=tap_soft

# If you want dnsmasq to really bind only the interfaces it is listening on,
# uncomment this option. About the only time you may need this is when
# running another nameserver on the same machine.
bind-interfaces

################################################################################## Options

# Uncomment this to enable the integrated DHCP server, you need
# to supply the range of addresses available for lease and optionally
# a lease time. If you have more than one network, you will need to
# repeat this for each network on which you want to supply DHCP
# service.
dhcp-range=192.168.30.10,192.168.30.255,12h

# Override the default route supplied by dnsmasq, which assumes the
# router is the same machine as the one running dnsmasq.
dhcp-option=3,192.168.30.1

# If you don't want dnsmasq to poll /etc/resolv.conf or other resolv
# files for changes and re-read them then uncomment this.
no-poll

# If you don't want dnsmasq to read /etc/resolv.conf or any other
# file, getting its servers from this file instead (see below), then
# uncomment this.
no-resolv

# Disable re-use of the DHCP servername and filename fields as
# extra option space. This makes extra space available in the
# DHCP packet for options but can, rarely, confuse old or broken
# clients. This flag forces "simple and safe" behavior to avoid
# problems in such a case.
dhcp-no-override

# Never forward addresses in the non-routed address spaces.
bogus-priv

################################################################################## External DNS Servers

# Use this DNS servers for incoming DNS requests = Cloudflare
server=1.1.1.1
server=1.0.0.1

#########################################

################################################################################## Client DNS Servers

# Let's send these DNS Servers to clients.
# The first IP is the IPv4 address that are already assigned to the tap_soft

# Set IPv4 DNS server for client machines
dhcp-option=option:dns-server,192.168.30.1,1.1.1.1

#########################################</pre>

Next enable ipv4 forwarding and if your not going to be running a dual stack disable IPv6 in systcl.conf 

`vi /etc/sysctl.conf`

Add the forwarding setting below to the file.
<pre>net.ipv4.ip_forward = 1
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
</pre>

Load the changes in ect/sysctl.conf with

`sysctl -p`

Enable and start dnsmasq

`systemctl enable dnsmasq`

`systemctl start dnsmasq`

I strongly suggest changing your nameservers to use Cloudflare DNS.

This can be done by

`vi /etc/resolv.conf`

<pre>nameserver 1.1.1.1
nameserver 1.0.0.1</pre>

If you'd like to prevent the vpn server from creating logs and logging IP addresses you can block root write access to the log folders by changing attributes and making them imitable.

Make sure you are in /usr/local/vpnserver

`cd /usr/local/vpnserver`

`chattr +i server_log`

`chattr +i packet_log` 

`chattr +i security_log`

If you receive the error message: <pre>-bash: chattr: command not found</pre>

This will install chattr

`yum install e2fsprogs`


## Change SSH Port & Disable root login

`vi /etc/ssh/sshd_config`

Scroll down to **#port: 22**
Uncomment and change to desired port number between 1024 and 32,767

Change **AddressFamily all** from “all” to “inet” in sshd_config and uncomment :
`AddressFamily inet`

Scroll down to **#permitrootlogin yes**
Uncomment and change to no
`permitrootlogin no`

Now restart sshd to apply changes.

`service sshd restart`

### Creating and using SSH keys:
To generate a set of RSA keys, launch the PuTTYgen utility. RSA is a cryptosystem for public-key encryption. On the PuTTYgen Key Generator screen, make sure the "SSH-2 RSA" option is selected, then click the “Generate” button, and move your mouse around the area, as instructed on the screen. This will generate some randomness and will take a few seconds to complete, as seen in the progress bar. Once complete, you will see a generated public/private key pair. In the "Key comment:" field you can enter any server name you like to help you identify the generated key pair. Click the "Save public key," choose location to save it, name the file as you like ( [*] public_key )and click "Save." On the PuTTY Key Generator screen, click the "Save private key" On the "PuTTYgen Warning" window, click "Yes." Choose the location to save the filename the file as you like, and click "Save." The location of the files can be the same, but ensure that only you have access to it and that you do not lose the keys. Next, right click in the text field beneath, "Public key for pasting into OpenSSH authorized_keys file:" and choose "Select All." Right click again and choose "Copy." Now, you will save your copied public key log to the CentOS server. Open the terminal and at the command prompt type:

**As sudo user (whoami)**

`su whoami`

Then cd out of /root

`cd`

 *DO NOT do these commands below using sudo or as root user.

`mkdir ~/.ssh`

` chmod 0700 ~/.ssh`

`touch ~/.ssh/authorized_keys`

`chmod 0644 ~/.ssh/authorized_keys`

`vi ~/.ssh/authorized_keys`

On the editor screen, press the Insert ( i ) key and right click your mouse to paste the copied public key. Press the Esc. key, type :wq and press Enter to save the file and exit.

To configure the PuTTY profile in your Windows PC, open the PuTTY utility. In the "Hostname (or IP address)" field enter your server's IP address. 

In the "Port" field, enter your custom port configured earlier.  

Make sure the "Connection type:" is SSH. 

In the "Category:" section on the left pane under “Connection,” choose "**Data**." 

In the "**Auto-login username**" field, enter the username you created.  

Go to the "**Category**:" section in the left pane and under “**Connection**,” expand "**SSH**." 

Under "**SSH**," highlight "**Auth**" to access the Options controlling SSH authentication screen.

In the "Authentication parameters" section click the "**Browse**..." button and browse to the location where your private key file is stored. Choose it and click "Open." 

In the "Category:" section in the left pane, highlight "**Session**," and enter a chosen name for the profile in the "Saved Sessions" field and click “Save.” Choose the newly saved profile, and click "Open" to connect to your server using the SSH key pair.


## Firewall using iptables
If you followed my CentOS 7 Minimal guide so far, firewalld was ripped out and the iptables-services package was installed. Configure the IP addresses and firewall for your network.

From the root directory

`sudo su`

Create file, `vi softether.fw`

***Make sure you change lines** <pre># Allow incoming SSH</pre> To your IP address and ssh port or you will lock yourself out of your server.

<pre># NAT using Local Bridge</pre>

To your VPS IP address to forward VPN traffic.

### copy and paste the iptables script to softether.fw and make appropriate changes.

<pre>
#!/bin/bash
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

# Allow ping and ICMP error returns
#iptables -A INPUT -p icmp -m state --state NEW --icmp-type 8 -j ACCEPT
#iptables -A INPUT -p icmp -m state --state ESTABLISHED,RELATED -j ACCEPT
#iptables -A OUTPUT -p icmp -j ACCEPT

# Allow forwarding traffic from tap interface only
iptables -A FORWARD -i tap_soft -o venet0 -s 192.168.30.1/24 -j ACCEPT

# Allow traffic on tap interface
iptables -A INPUT -i tap_soft -s 192.168.30.1/24 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A OUTPUT -o tap_soft -s 192.168.30.1/24 -m state --state NEW -j ACCEPT

# Allow incoming SSH
# 192.168.30.1/24 = Local Bridge & SoftEther VPN Clients (dnsmasq)
# 92.178.16.26 = SoftEther VPN Server's network interface (Local IP if behind NAT or Public IP of VPS)
iptables -A INPUT -i venet0 -p tcp -s 192.168.30.1/24 --dport 19780 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A INPUT -i venet0 -p tcp -s 92.178.16.26 --dport 19780 -m state --state NEW,ESTABLISHED -j ACCEPT


# Allow incoming HTTPS for SoftEther (default)
iptables -A INPUT -i venet0 -p tcp --dport 443 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow incoming OpenVPN
#iptables -A INPUT -i venet0 -p udp --dport 1194 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow incoming IPsec
#iptables -A INPUT -i venet0 -p udp --dport 500 -m state --state NEW,ESTABLISHED -j ACCEPT
#iptables -A INPUT -i venet0 -p udp --dport 4500 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow incoming Network Speed tool
#iptables -A INPUT -i venet0 -p tcp --dport 9821 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow outgoing DNS
iptables -A OUTPUT -o tap_soft -s 192.168.30.1/24 -p tcp --dport 53 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A OUTPUT -o tap_soft -s 192.168.30.1/24 -p udp --dport 53 -m state --state NEW,ESTABLISHED -j ACCEPT

# Allow incoming DNS & DHCP (dnsmasq)
iptables -A INPUT -i tap_soft -p udp --dport 67 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A INPUT -i tap_soft -p tcp --sport 53 -m state --state ESTABLISHED -j ACCEPT
iptables -A INPUT -i tap_soft -p udp --sport 53 -m state --state ESTABLISHED -j ACCEPT


# Allow established sessions to receive traffic
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Drop null packets
iptables -I INPUT -p tcp --tcp-flags ALL NONE -j DROP

# Drop syn-flood packets
iptables -I INPUT -p tcp ! --syn -m state --state NEW -j DROP

# Drop XMAS packets
iptables -I INPUT -p tcp --tcp-flags ALL ALL -j DROP

# Drop ping and ICMP requests
iptables -A INPUT --proto icmp -j DROP

# Block remote packets claiming to be from a loopback address.
iptables -A INPUT ! -i lo -s 127.0.0.0/8 -j REJECT

# NAT using Local Bridge
# 192.168.30.0/24 = Local Bridge & SoftEther VPN Clients (dnsmasq)
# 192.168.0.12 = SoftEther VPN Server's network interface (Local IP if behind NAT or Public IP of VPS)
iptables -t nat -A POSTROUTING -s 192.168.30.0/24 -j SNAT --to-source 192.168.0.12

##########################

# Save Changes
service iptables save

# Service
service iptables restart

#######################################################################
#      End of rules
#######################################################################

#######################################################################
#      ip6tables rules
#######################################################################
#
# Flush current V6 polices
ip6tables -t nat -F
ip6tables -t mangle -F
ip6tables -F
ip6tables -X

# Set default chain policies
ip6tables -P INPUT DROP
ip6tables -P FORWARD DROP
ip6tables -P OUTPUT DROP

###########################

# Save Changes
service ip6tables save

# Service
service ip6tables restart

#######################################################################
#      End of rules
#######################################################################</pre>

Make softether.fw executable.

`chmod +x softether.fw`

Make a default iptables script from updating, troubleshooting ect...

`vi default.fw`

<pre>
 #!/bin/bash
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
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT

##########################

# Save Changes
service iptables save

# Service
service iptables restart</pre>

Make default.fw executable.

`chmod +x default.fw`

To run your iptables script `./softether.fw` or `./default.fw`

Make sure you don't lock yourself out of the server with your rules. I recommend opening up another ssh session to test them before closing your session after running the script.

Restart the VPN server.

`service vpnserver restart`

If you get error message:

<pre>/etc/init.d/vpnserver: line 49: /sbin/ifconfig: No such file or directory</pre>

Install net-tools.

`yum install net-tools -y`

### Ensuring Security by Limiting Administration Connection Sources

In order to prevent unauthorized users from connecting to the VPN Server and performing administration tasks, the VPN Server is protected by two passwords, one for connection to the entire VPN Server Administration Mode and the other for connection to individual Virtual Hub Administration Mode. However, password protection alone may not always be sufficient to protect against unauthorized administration access. For this reason, access can be limited to those administration connection sources with a pre-designated IP address.

By creating a text file named [adminip.txt] on the directory on which the VPN Server is installed (the directory containing the vpnserver executable files) and performing a suitable description on said text file, it is possible to set IP addresses which permit access to the entire VPN Server or to each of the Virtual Hubs from the Server Administration Manager or vpncmd utility.

Create the [adminip.txt] file on the same directory as the vpnserver program. Rewriting of this file is recognized by the vpnserver in real time so the VPN Server does not have to be re-launched after setting up the file or rewriting its contents (the set contents are automatically reflected).
When an adminip.txt file does not exist, the IP addresses of administration connection sources are not filtered so administration access is permitted for all IP addresses (no adminip.txt file exists in default).

### How to Write adminip.txt Files
The adminip.txt file should contain one rule per line. When end of a line starts with # or //, the line is treated as a comment and is ignored. When an adminip.txt file exists, all source IP addresses are denied administration access in default. Write the source IP addresses for which administration access is to be granted in the adminip.txt file, with one IP address to each line.

`cd /usr/local/vpnserver`

`vi adminip.txt`

<pre> #################################
##   SoftEther VPN adminip.txt         
#################################
##  Admin
####################
#
192.168.30.0/24
941.55.19.717
####################         
##  Virtual Hubs
####################
#
*  DEFAULT</pre>







 














