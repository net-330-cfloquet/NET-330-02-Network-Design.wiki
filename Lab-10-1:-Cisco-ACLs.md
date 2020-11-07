##  Configuring Standard Cisco ACL:
* First we need to get to global configuration\
`Router> enable`\
`Router# configure terminal`
* Create ACL: \
`Router(config)# ip access-list standard *desired_name_of_access_list* `
* Deny Target network:\
`Router(config-std-nacl)# deny *network_address* *wildcard_mask*`\
`Router(config-std-nacl)# permit any`\
`Router(config-std-nacl)# exit`
* Assign ACL to desired interface\
`Router(config)# interface *desired interface to control with ACL*`\
`Router(config-if)# ip access-group *ACL_name* *in/out depending on traffic filtering direction*`
* Check the config of your recently created ACL by exiting out to R# and issuing the following:\
`Router# show ip access-list`

##  Configuring Extended Cisco ACL (blocking WAN IP from LAN hosts):
* First we need to get to global configuration\
`Router> enable`\
`Router# configure terminal`\
* Create ACL:\
`Router(config)# ip access-list extended *name of ACL*`\
* Define source network and target ip address to block\
`Router(config-ext-nacl)# deny ip *source network add.* *source wildcard mask* host *target IP of host*`\
* Permit all other traffic\
`Router(config-ext-nacl)# permit *insert tcp/udp/icmp/ip* any any`\
`Router(config-ext-nacl)# exit`\
* Assign ACL to desired interface:\
`Router(config)# interface *insert outbound interface*`\
`Router(config)# ip access-group *name of ACL* out`

## Configure Extended Cisco ACL (Allow specific port to target IP address)
* First we need to create an extended access list to establish traffic controls. 
`Router(config)#ip access-list extended *name of ACL*`\
* We are first going to allow WWW traffic to our server, and block everything else\
`Router(config-ext-nacl)#permit tcp any host 192.168.20.201 eq www`\
`Router(config-ext-nacl)#deny ip any host 192.168.20.201 `
* Permit Regular Access to other hosts on the network: \
`Router(config-ext-nacl)#permit ip any host `\
`Router(config-ext-nacl)#exit`\
* Now we need to assign this ACL to the appropriate interface: \
`Router(config)#interface *outbound interface name*`\
`Router(config-if)#ip access-group *name of ACL* out`\
`Router(config-if)#exit`

## Removing/Deleting Existing ACLs
* Cisco can be very tricky with the order of commands entered into ACLs, so here's how to start fresh:
* First we need to remove the ACL from any interface that it has been attached to. 
`Router(config)#interface *target interface name*`\
`Router(config-if)#no ip access-group *name of ACL you want to remove* *in/out*`\
`Router(config-if)#exit`
* Now that we are back to global configuration mode we can simply remove the ACL:
`Router(config)#no ip access-list extended *name of ACL to remove*`\

## Troubleshooting and Roadbumps:
 - The only real trouble I had was actually finding the right order of things, and researching the correct syntax and order that would allow me to do what I wanted to. 