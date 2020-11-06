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

##  Configuring Extended Cisco ACL:
`Router> enable`\
`Router# configure terminal`\
`Router(config)# access-list *insert number higher than 100* remark *description of ACL*`\
`Router(config)# access-list *insert number higher than 100* *permit/deny* *tcp/udp/icmp* *network address* *wildcard mask* any *eq 80*`\
`Router(config)# access-list *insert number higher than 100* *permit/deny* *tcp/udp/icmp* *source network address* *source wildcard mask* *destination network address* *destination subnet mask*`\
`Router(config)# interface *insert desired interface*`\
`Router(config)# ip access-group *insert predefined # ID of ACL* in`