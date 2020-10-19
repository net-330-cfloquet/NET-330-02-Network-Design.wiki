## Adding OSPF to Multiple Router Networks:
### I've added an example picture below with the commands associated:

![packet tracer example](https://i.stack.imgur.com/mgeBd.png)

Syntax: 

### Router0: 
`Router0(config)#router ospf 1`
`Router0(config-router)#network 192.168.2.0 0.0.0.255 area 0`
`Router0(config-router)#network 192.168.4.0 0.0.0.3 area 0`