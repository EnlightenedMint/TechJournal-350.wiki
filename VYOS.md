**_Configure->commit->save->exit_**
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