##  Configuring Standard Cisco ACL:
`Router> enable`\
`Router# configure terminal`\
`Router(config)# ip access-list standard *desired_name_of_access_list* `\
`Router(config-std-nacl)# deny *network_address* *wildcard_mask*`\
`Router(config-std-nacl)# permit any`\
`Router(config-std-nacl)# exit`\
`Router(config)# interface *desired interface to control with ACL*`\
`Router(config-if)# ip access-group *ACL_name* *in/out depending on traffic filtering direction*`
* Check the config of your recently created ACL by exiting out to R# and issuing the following:\
`Router# show ip access-list`

##  Configuring Extended Cisco ACL (blocking WAN IP from LAN hosts):
`Router> enable`\
`Router# configure terminal`\
`Router(config)# ip access-list extended *name of ACL*`\
`Router(config-ext-nacl)# deny ip *source network add.* *source wildcard mask* host *target IP of host*`\
`Router(config-ext-nacl)# permit *insert tcp/udp/icmp/ip* any any`\
`Router(config-ext-nacl)# exit`\
`Router(config)# interface *insert outbound interface*`\
`Router(config)# ip access-group *name of ACL* out`