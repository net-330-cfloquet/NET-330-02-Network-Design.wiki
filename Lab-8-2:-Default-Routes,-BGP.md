### Adding a Default Route to Router:
Router(config)# ip route *destination network address* *destination netmask* *destination ip address*

### Sharing/Distributing Routing information via OSPF:
Router(config)#router ospf 1
Router(config-router)#default-information originate always