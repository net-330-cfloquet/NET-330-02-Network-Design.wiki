### Week of 9/14-9/18

## How to create pools

- Creating pools is as easy as going into the DHCP server you've added and going to services>DHCP before filling out the specific scope/gateway/dns settings prior to adding that specific ip pool. 

## Working with serverPool

- Serverpool is our default pool for addresses in Cisco, it cannot be removed, because then we would not have any address pool to allocate IP leases from. 

## Assigning ip helper addresses
- DHCP relay is a valuable asset for anyone working with several different subnets/routers within their infrastructure. It allows for one central DHCP server to still be the one to assign and lease IP addresses despite having many different broadcast domains on your network. Assigning ip-helper addresses is done by:\
`(config) interface vlan *insert vlan number*`\
`(config-if) ip-helper address *insert ip of DHCP server*`

## Any issues you encountered
 - I had some issues getting the workstations to actually request and obtain IP leases, but the use of ipconfig /release and /renew solved those problems quickly. 
 - My main issue was getting clients to be able to ping different subnets and VLANS
 - I was able to resolve this issue by typing the following commands on the central router:\
`Switch> enable`\
`Switch# config terminal`\
`Switch(config) ip routing`
