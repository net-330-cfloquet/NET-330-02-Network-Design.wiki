## Commands for Setting NAT Interfaces

- Set the internal network address translation interface\
`(config)# interface _*insert router interface*_`\
`(config-if)# ip nat inside`\
`(config-if)# exit`

- Set the external NAT interface\
`(config)# interface _*insert router interface*_`\
`(config-if)# ip nat outside`\
`(config-if)# exit`

## Commands for Configuring Static NAT

`(config-if)# ip nat inside source static _*actual IP of destination* *translated address*_`

Example: (target address is 192.168.45.5, translated address is 10.10.10.7)

`(config-if)# ip nat inside source static 192.168.45.5 10.10.10.7`





