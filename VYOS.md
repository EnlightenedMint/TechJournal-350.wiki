**_Configure->commit->save->exit_**

### User Mngmt
Change password/Create user:

`set system login user [uname] authentication plaintext-password [pass]`

***

### Setting Hostname:
`set system host-name HOSTNAME`

***
### Config Int
Set Desc:
`set interfaces ethernet ethX description DESCRIPTION`

Set IP:
`set interfaces ethernet ethX address IPADDRESS/MASK`

NAT Conf:

`set nat source rule 10 description "DESCRIPTION"`

`set nat source rule 10 outbound-interface ethX`

`set nat source rule 10 source address IP-ADDRESS/CIDR`

`set nat source rule 10 translation address masquerade`
***
### Gateway + DNS:
Route:
`set protocols static route 0.0.0.0/0 next-hop ROUTER_IP`

DNS: `set system name-server DNS_IP`

***

### SSH:
Enable SSH:

`set service ssh listen-address [IP for interface]`

Create keypair (do on rw01):

`ssh-keygen -t rsa`

Add public key to vyos allowed keys:

`ssh-copy-id -i [keylocation] [login]@[IPADDR]`


***
### Logs collection:
`set system syslog host [LogIPADDR] facility authpriv level info`