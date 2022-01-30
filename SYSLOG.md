### Config:

Allow ports: https://github.com/EnlightenedMint/TJ/wiki/Apache-Installation-and-Firewall-config

Receive via udp + tcp 514:
Uncomment:
`$ModLoad imudp`
`$UDPServerRun 514`
`$ModLoad imtcp`
`$TCPServerRun 514`

***

Client:

Create config file:

`sudo nano /etc/rsyslog.d/sec350.conf`

`user.notice @SYSLOGSERVERIP`

Restart syslog service