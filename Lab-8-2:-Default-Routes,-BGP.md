### Adding a Default Route to Router:
`Router(config)# ip route *destination network address* *destination netmask* *destination ip address*`

### Sharing/Distributing Routing information via OSPF:
`Router(config)#router ospf 1`\
`Router(config-router)# default-information originate always`\
`Router(config-router)# exit`\
* Now lets go into the BGP config and advertise any & all of the routes within the local OSPF table.\ 
`Router(config)# router bgp *AS_Number_for_Router*`\
`Router(config-router)# redistribute ospf *instance number*`

### Configuring BGP:
* Similarly to OSPF, we need to first define the 'instance' for the router, which in most cases will be the AS #. \
`Router(config)# router bgp *AS_Number_for_Router*` \
`Router(config-router)# neighbor *ip_of_target router* remote-as *AS-number_of_target*`
* Now we need to advertise the networks that are connected to this AS. Do this each for each network!\
`Router(config-router)# network *X.X.X.0* mask *insert_subnet_mask*`

### Verifying BGP Configuration & Connection:
* The following command will return valuable information about your BGP peers as well as the status of those connections, if nothing shows up it means that something is improperly configured!\
`Router# sh ip bgp`
