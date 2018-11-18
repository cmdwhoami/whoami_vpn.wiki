# SoftEther VPN Server on remote CentOS 7 VPS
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

## Part 1: Installing SoftEther on the remote Virtual Private Server

Open up putty and enter the IP address provided by your VPS provider, leave port as 22, and click open.

Log in as root and enter your password.






