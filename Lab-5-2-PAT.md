## Port Address Translation

- First we are going to want to define our internal/external interfaces\

`(config)#interface _*insert internal interface name here*_`\
`(config-if)#ip nat inside`\
`(config-if)#exit`\
`(config)#interface _*insert external interface name here*_`\
`(config-if)#ip nat outside`\
`(config-if)#exit`

 - We need to make an address pool (this one is called 'test') for the public addresses that our internal clients can use.

`R1(config)#ip nat pool *insert name of pool* *start address pool range address* *end address pool range address* netmask *insert netmask*`

 - We only want to allow IP's from our internal 192.168.X subnet to use our NAT public addresses, so below we will create an access list.

`R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255`

 - Below we define overload IP's for our PAT. 

`R1(config)#ip nat inside source list 1 pool test overload`
