### Debugging (See also Traffic analysis)

#### Linux
`ethtool eth0` Show the ethernet status (replaces mii-diag)  
`ethtool -s eth0 speed 100 duplex full` Force 100Mbit Full duplex  
`ethtool -s eth0 autoneg off` Disable auto negotiation  
`ethtool -p eth1` Blink the ethernet led - very useful when supported  
`ip link show` Display all interfaces on Linux (similar to ifconfig)  
`ip link set eth0 up` Bring device up (or down). Same as "ifconfig eth0 up"  
`ip addr show` Display all IP addresses on Linux (similar to ifconfig)  
`ip neigh show` Similar to arp -a

#### Other OSes
`ifconfig fxp0` Check the "media" field on FreeBSD  
`arp -a` Check the router (or host) ARP entry (all OS)  
`ping cb.vu` The first thing to try...  
`traceroute cb.vu` Print the route path to destination  
`ifconfig fxp0 media 100baseTX mediaopt full-duplex` 100Mbit full duplex (FreeBSD)  
`netstat -s` System-wide statistics for each network protocol

Additional commands which are not always installed per default but easy to find:
`arping 192.168.16.254` Ping on ethernet layer  
`tcptraceroute -f 5 cb.vu` uses tcp instead of icmp to trace through firewalls

### Routing

#### Print routing table
`route -n`  
`ip route`  
`netstat -rn` Linux, BSD and UNIX  
`route print` Windows

#### Add and delete a route
`route add -net 192.168.20.0 netmask 255.255.255.0 gw 192.168.16.254`  
`ip route add 192.168.20.0/24 via 192.168.16.254` same as above with ip route  
`route add -net 192.168.20.0 netmask 255.255.255.0 dev eth0`  
`route add default gw 192.168.51.254`  
`ip route add default via 192.168.51.254 dev eth0`  
`route delete -net 192.168.20.0 netmask 255.255.255.0`

### Configure additional IP addresses

`ifconfig eth0 192.168.50.254 netmask 255.255.255.0` First IP  
`ifconfig eth0:0 192.168.51.254 netmask 255.255.255.0` Second IP  
`ip addr add 192.168.50.254/24 dev eth0` Equivalent ip commands  
`ip link set dev eth0 up` Activate eth0 network interface  
`ip addr add 192.168.51.254/24 dev eth0 label eth0:1`  
`ip link ls dev eth0` Get info on eth0  
`ip addr del 1.2.3.4/32 dev eth0` Remove an IP  
`ip addr flush dev eth0` Remove all addresses

### Change MAC address
Normally you have to bring the interface down before the change.  
```
ifconfig eth0 down
ifconfig eth0 hw ether 00:01:02:03:04:05
```

### Ports in use
Listening open ports:  
`netstat -an | grep LISTEN`  
`lsof -i` Linux list all Internet connections  
`socklist` Linux display list of open sockets  
`netstat -anp --udp --tcp | grep LISTEN`  
`netstat -tup` List active connections to/from system (Linux)  
`netstat -tupl` List listening ports from system (Linux)

