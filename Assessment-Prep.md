Several systems in your current environment will be removed the day before the assessment, first thing in the morning.  These include:
* rw01
* fw01
* web01

***

For the assessment, you will be given a 3 zone network to configure that consists of:
* traveler.  A WAN based road warrior user running Windows 10. (this replaces the linux rw01)
* edge01.  A vyOS Firewall with three interfaces (WAN, DMZ, LAN).  You will need to add an interface using vCenter. (this replaces fw01)
* nginx01.  A DMZ based nginx web server running Ubuntu (this replaces web01 and apache)
* dhcp01.  A LAN based dhcp server running Ubuntu

***
Hints: 

*     You do not need to work serially through this assessment, it is the end result that matters. If you are waiting for a reboot on traveler, then start configuring your other servers.
*     Work on things that are worth more points first!
*     Get all communications working BEFORE creating zones and locking down the firewalls. It's terribly difficult to debug both services and network firewalls at the same time.
*     Make sure to link your firewalls to the appropriate From and To zones.
*     Make sure you have the correct netmask on all Linux systems.
*     --permanent flag on centos firewall configurations, reload after change.
*     Restart any service if you touch a configuration file (network, nginx, rsyslog, etc…). systemctl restart [service]
*     Make sure you include the appropriate vsphere label on all deliverables where your name is not obvious in the console.
*     Check every VM's network settings to make sure they are on the correct segment.
*     Don't forget to look at /var/log/messages to debug firewall issues.
*     Do not try to use the default gateway address 10.0.17.2 as your WAN interface IP address as this will cause problems for other students and might be embarrassing.

***
NGINX:
```
set firewall name DMZ-to-WAN rule 20 action accept
set firewall name DMZ-to-WAN rule 20 description "allow nginx to web"
set firewall name DMZ-to-WAN rule 20 source address 172.16.50.5
```
LAN2DMZ
```
set firewall name LAN-to-DMZ default-action-drop
set firewall name LAN-to-DMZ enable-default-log
set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 description "allow LAN nginx"
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.5
set firewall name LAN-to-DMZ rule 10 destination port 80
set firewall name LAN-to-DMZ rule 10 protocol tcp
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 description "allow mgmt to nginx"
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.5
set firewall name LAN-to-DMZ rule 20 destination port 22
set firewall name LAN-to-DMZ rule 20 protocol tcp
set firewall name LAN-to-DMZ rule 20 source address 172.16.200.11
set firewall name LAN-to-DMZ rule 30 action accept
set firewall name LAN-to-DMZ rule 30 description "allow ping from nginx to log"
set firewall name LAN-to-DMZ rule 30 destination address 172.16.50.5
set firewall name LAN-to-DMZ rule 30 protocol icmp
set firewall name LAN-to-DMZ rule 30 source address 172.16.200.10
```

NETPLAN: /etc/netplan/00-installer.....
```
network:
   ethernets:
     ens160:
      dhcp4: false
      addresses: [172.16.50.5/29]
      gateway4: 172.16.50.2
      nameservers:
               addresses: [172.16.50.2]
    version: 2
```
Sudo Netplan apply -> /etc/cloud/cloud.cfg (preserve_hostname = true) -> /etc/hosts (change host name) -> `sudo hostnamectl set-hostname nginx01-bryan`

sudo adduser bryan -> usermod -aG sudo + adm

Nginx set:

sudo apt update -> apt install nginx

sudo ufw app list -> sudo ufw allow 'Nginx HTTP' -> sudo ufw status -> sudo ufw enable

sudo systemctl status nginx -> vi /var/www/html/index.html -> restart nginx

`auth,authpriv.*@172.16.200.10:1514;RSYSLOG_SyslogProtocol23Format` >> /etc/rsyslog.d/sec350.conf -> restart syslog

DHCP: 
```
You can also practice this on jump, just move it to LAN, change the IP to something else and see if you can get wks01 to use dhcp services for IP, Netmask, Gateway and DNS settings.  Make sure to reset wks01 to static.  Research how to configure the DHCP server to log to local syslog and then adjust your local rsyslog configuration to send DHCP lease information to graylog on UDP/1514.
```
Netplan: address 172.16.150.5 gateway + nameserver = 172.16.150.2 +++ Do above steps min Nginx

DHCP:

sudo apt update -> install isc-dhcp-server

/etc/dhcp/dhcp.conf

```
option domain-name "bryan.local";
option domain-name-servers 172.16.200.11;

default-lease-time 600;
max-lease-time 7200;

subnet 172.16.150.0 netmask 255.255.255.0
range .150.100 .150.150
option routers .150.2;

```

/etc/default/isc-dhcp-server = ens160 ++ v4

Add `log-facility local0;` to earlier config

`local0.*,auth,authpriv.*@172.16.200.10:1514;RYSYLOG_SyslogProtocol23Format` >> etc/rsyslog.d/sec350.conf

sudo systemctl restart syslog

Traveler (Win):

Check for ssh with "SSH"

Create pair w/ ssh-keygen -b 4096 -> `C:\Users\USER/.ssh/id_rsa.pub` -> Copy then transfer w/ PuTTY (/home/bryan/.ssh/authorized_keys)

Clearing fWALL config:
```
configure
load /opt/vyatta/etc/config.boot.default
commit
Save

```

```
# to save and load a backup config file
Save backup_1
Load /config/backup_1
```