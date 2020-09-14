## Subnet Design (Packet Tracer) Notes:

### Commands to navigate different modes on a Cisco Switch/Router:

User Exec: default/first level of access

Privileged Exec: type 'enable' to gain access, exit to return to user exec

Global Config: type 'configure' from priv/user exec to access, exit or end to return to previous exec

Interface Config: type 'interface' to enter

### How you know what mode you are in: 

It will display a prompt such as "switch(config-if)" in the cli 

### Commands to create VLANS on switch

VLAN Config: in global config mode, enter 'vlan *vlan-id*'

### Setting access and trunk ports on switch

`interface *interfacename*/2`\
`(config-if)#switchport trunk encapsulation dot1q`\
`(config-if)#switchport mode trunk`

### Configure interfaces in "ranges":

`interface range FastEthernet 0/x-y`\

`switchport access vlan *vlan-id*`