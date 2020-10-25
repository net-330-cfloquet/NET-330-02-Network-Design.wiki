## Adding OSPF to Multiple Router Networks:
### I've added an example picture below with the commands associated:

![packet tracer example](https://linuxtiwary.files.wordpress.com/2015/06/3-routers.png)

### OSPF Config Syntax: 
* Below the command to activate ospf for the router and give it a instance number, this number isn't important.\
`Router0(config)#router ospf *instance number*`
* We now need to add networks to be advertised by OSPF, add any networks connected to that router. 
* A couple things to note is that wildcard masks are basically inverse subnet masks, and ensure that the area number is identical across all of the routers if you want them to be able to communicate. \
`Router0(config-router)#network *network address* *wildcard mask* area *insert area number*`


### Router1: 
`Router1(config)#router ospf 1`\
`Router1(config-router)#network 1.0.0.0 0.0.0.255 area 0`\
`Router1(config-router)#network 2.0.0.0 0.0.0.255 area 0`

### Router2: 
`Router2(config)#router ospf 2`\
`Router2(config-router)#network 2.0.0.0 0.0.0.255 area 0`\
`Router2(config-router)#network 3.0.0.0 0.0.0.255 area 0`

### Router3: 
`Router3(config)#router ospf 2`\
`Router3(config-router)#network 3.0.0.0 0.0.0.255 area 0`\
`Router3(config-router)#network 4.0.0.0 0.0.0.255 area 0`

## Verification:\
* Lets verify our OSPF pools are being shared with the right neighbors by entering the following:
`Switch# sh ip ospf neighbor`