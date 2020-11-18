## Setting up & Configuring IPv6 on Cisco Routers

* First we need to define the general prefix within the global config:\
`R1(config)# ipv6 general-prefix *nameOfPrefix* XX:XX:XX:XX::/64`

* Now we need to configure the internal interface of the router to use IPv6:
* Notice how we assigned the network prefix above, and assigned the host section below:\
`R1(config)# interface *name of internal interface*`\
`R1(config-if)# ipv6 address *nameOfPrefix* ::0:0:0:1/64`
* Unfortunately, Cisco does not route IPv6 between directly connected interfaces by default, so lets enable that from the global config:\
`R1(config)# ipv6 unicast-routing`
