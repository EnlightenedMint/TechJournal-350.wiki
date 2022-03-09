### 5.1 Firewall logging
FW01:
Accessing FW from MGMT
```
configure
delete service ssh listen-address 0.0.0.0
set service ssh listen-address 172.16.150.2
set service log level verbose
commit
save
show service ssh
```
Logging FW denied:

FW01 ssh from MGMT
`logger -n  172.16.200.10 -P 1514 -t testfromfw01 message in a bottle`

In browser, 172.16.200.10:9000 to reach graylog

FW01 ssh from MGMT:
```
configure
show system syslog host
!!If info here, delete!!
delete system syslog host
set system syslog host 172.16.200.10
set system syslog host 172.16.200.10 facility kern level debug
set system syslog host 172.16.200.10 format octet-counted
set system syslog host 172.16.200.10 port 1514
commit
save
show system syslog host
sudo systemctl restart rsyslog
```

FW-MGMT:

>Make sure that fw-mgmt is only listening for SSH on MGMT int
```
configure
delete service ssh listen-address 0.0.0.0
set service ssh listen-address 172.16.150.2
set service log level verbose
commit
save
show service ssh
configure
show system syslog host
!!If info here, delete!!
delete system syslog host
set system syslog host 172.16.200.10
set system syslog host 172.16.200.10 facility kern level debug
set system syslog host 172.16.200.10 format octet-counted
set system syslog host 172.16.200.10 port 1514
commit
save
show system syslog host
sudo systemctl restart rsyslog
```

Allowing Management Traffic
Allow ssh from your mgmt01 box to the web server.  Be specific on source and destination ip addresses. 

fw-mgmt:
```
configure
set firewall name MGMT-to-DMZ rule 10 action accept
set firewall name MGMT-to-DMZ rule 10 source address 172.16.200.11
set firewall name MGMT-to-DMZ rule 10 destination address 172.16.50.3
set firewall name MGMT-to-DMZ rule 10 destination port 22
set firewall name MGMT-to-DMZ rule 10 protocol tcp
commit
save
show firewall name MGMT-to-DMZ rule 10
set firewall name DMZ-to-MGMT rule 1 action accept
set firewall name DMZ-to-MGMT rule 1 state established enable
commit
save
```

FW01:
```
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.3
set firewall name LAN-to-DMZ rule 20 source address 172.16.200.11
set firewall name LAN-to-DMZ rule 20 destination port 22
set firewall name LAN-to-DMZ rule 20 protocol tcp
commit
save
```

Allowing Network Time Protocol:

Create a DMZ-TO-WAN rule that allows web01 to connect to 123/udp, ensure that established connections are allowed back in again via the WAN-TO-DMZ rule.
FWMGMT
```
set firewall name DMZ-to-WAN rule 10 action accept
set firewall name DMZ-to-WAN rule 10 description "allow web01 to 123/udp"
set firewall name DMZ-to-WAN rule 10 destination address 172.16.50.3
set firewall name DMZ-to-WAN rule 10 destination port 123
set firewall name DMZ-to-WAN rule 10 protocol udp
set firewall name WAN-to-DMZ rule 1 action accept
set firewall name WAN-to-DMZ rule 1 state established enable
commit
save
```
WEB01: 
```
systemctl restart chronyd
sudo chronyc sources
```
***
### 5.2 Windows logging
Windows Time
MGMT01 - PSHELL ADMIN:
```
w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org
net stop w32time
net start w32time
w32tm /resync
w32tm /query /source
```
