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
Router> enable
Router# configure terminal
Router1(config)# access-list 101 remark This ACL is to control the outbound router traffic.
Router1(config)# access-list 101 permit tcp 192.168.8.0 0.0.0.255 any eq 80
Router1(config)# access-list 101 permit tcp 192.168.8.0 0.0.0.255 any eq 443
Router1(config)# end