### Debugging (See also Traffic analysis)

#### Linux
```
# ethtool eth0                           # Show the ethernet status (replaces mii-diag)
# ethtool -s eth0 speed 100 duplex full  # Force 100Mbit Full duplex
# ethtool -s eth0 autoneg off            # Disable auto negotiation
# ethtool -p eth1                        # Blink the ethernet led - very useful when supported
# ip link show                           # Display all interfaces on Linux (similar to ifconfig)
# ip link set eth0 up                    # Bring device up (or down). Same as "ifconfig eth0 up"
# ip addr show                           # Display all IP addresses on Linux (similar to ifconfig)
# ip neigh show                          # Similar to arp -a
```

#### Other OSes
```
# ifconfig fxp0                                       # Check the "media" field on FreeBSD
# arp -a                                              # Check the router (or host) ARP entry (all OS)
# ping cb.vu                                          # The first thing to try...
# traceroute cb.vu                                    # Print the route path to destination
# ifconfig fxp0 media 100baseTX mediaopt full-duplex  # 100Mbit full duplex (FreeBSD)
# netstat -s                                          # System-wide statistics for each network protocol
```

Additional commands which are not always installed per default but easy to find:
```
# arping 192.168.16.254     # Ping on ethernet layer
# tcptraceroute -f 5 cb.vu  # uses tcp instead of icmp to trace through firewalls
```

### Routing

#### Print routing table
```
# ip route                  # Linux
# route -n                  # Linux
# netstat -rn               # Linux, BSD and UNIX
# route print               # Windows
```

#### Add and delete a route
```
# route add -net 192.168.20.0 netmask 255.255.255.0 gw 192.168.16.254
# ip route add 192.168.20.0/24 via 192.168.16.254       # same as above with ip route
# route add -net 192.168.20.0 netmask 255.255.255.0 dev eth0
# route add default gw 192.168.51.254
# ip route add default via 192.168.51.254 dev eth0      # same as above with ip route
# route delete -net 192.168.20.0 netmask 255.255.255.0
```

### Configure additional IP addresses

```
# ifconfig eth0 192.168.50.254 netmask 255.255.255.0       # First IP
# ifconfig eth0:0 192.168.51.254 netmask 255.255.255.0     # Second IP
# ip addr add 192.168.50.254/24 dev eth0                   # Equivalent ip commands
# ip link set dev eth0 up                                  # Activate eth0 network interface
# ip addr add 192.168.51.254/24 dev eth0 label eth0:1
# ip link ls dev eth0                                      # Get info on eth0
# ip addr del 1.2.3.4/32 dev eth0                          # Remove an IP
# ip addr flush dev eth0                                   # Remove all addresses
```

### Change MAC address
Normally you have to bring the interface down before the change.  
```
# ifconfig eth0 down
# ifconfig eth0 hw ether 00:01:02:03:04:05      # Linux
# ifconfig fxp0 link 00:01:02:03:04:05          # FreeBSD
# ifconfig hme0 ether 00:01:02:03:04:05         # Solaris
# sudo ifconfig en0 ether 00:01:02:03:04:05     # OS X Tiger, Snow Leopard LAN*
# sudo ifconfig en0 lladdr 00:01:02:03:04:05    # OS X Leopard
```

### Ports in use
Listening open ports:  
```
# netstat -an | grep LISTEN
# lsof -i                  # Linux list all Internet connections
# socklist                 # Linux display list of open sockets
# sockstat -4              # FreeBSD application listing
# netstat -anp --udp --tcp | grep LISTEN        # Linux
# netstat -tup             # List active connections to/from system (Linux)
# netstat -tupl            # List listening ports from system (Linux)
# netstat -ano             # Windows
```

### Firewall
Check if a firewall is running (typical configuration only):  
```
# iptables -L -n -v                  # For status
Open the iptables firewall
# iptables -P INPUT       ACCEPT     # Open everything
# iptables -P FORWARD     ACCEPT
# iptables -P OUTPUT      ACCEPT
# iptables -Z                        # Zero the packet and byte counters in all chains
# iptables -F                        # Flush all chains
# iptables -X                        # Delete all chains
```

### IP Forward for routing

Check and then enable IP forward with:  
```
# cat /proc/sys/net/ipv4/ip_forward  # Check IP forward 0=off, 1=on
# echo 1 > /proc/sys/net/ipv4/ip_forward
```
or edit /etc/sysctl.conf with:  
`net.ipv4.ip_forward = 1`

### NAT Network Address Translation

```
# iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE	# to activate NAT
# iptables -t nat -A PREROUTING -p tcp -d 78.31.70.238 --dport 20022 -j DNAT \
--to 192.168.16.44:22           # Port forward 20022 to internal IP port ssh
# iptables -t nat -A PREROUTING -p tcp -d 78.31.70.238 --dport 993:995 -j DNAT \
--to 192.168.16.254:993-995     # Port forward of range 993-995
# ip route flush cache
# iptables -L -t nat            # Check NAT status
```
Delete the port forward with -D instead of -A. The program netstat-nat is very useful to track connections (it uses `/proc/net/ip_conntrack` or `/proc/net/nf_conntrack`).  
`# netstat-nat -n                # show all connections with IPs`

### DNS

On Unix the DNS entries are valid for all interfaces and are stored in /etc/resolv.conf. The domain to which the host belongs is also stored in this file. A minimal configuration is:  
```
nameserver 78.31.70.238
search sleepyowl.net intern.lab
domain sleepyowl.net
```
Check the system domain name with:  
`# hostname -d                        # Same as dnsdomainname`

#### Forward queries
Dig is you friend to test the DNS settings. For example the public DNS server 213.133.105.2 ns.second-ns.de can be used for testing. See from which server the client receives the answer (simplified answer).  
```
# dig sleepyowl.net
sleepyowl.net.          600     IN      A       78.31.70.238
;; SERVER: 192.168.51.254#53(192.168.51.254)
```
The router 192.168.51.254 answered and the response is the A entry. Any entry can be queried and the DNS server can be selected with @:  
```
# dig MX google.com
# dig @127.0.0.1 NS sun.com          # To test the local server
# dig @204.97.212.10 NS MX heise.de  # Query an external server
# dig AXFR @ns1.xname.org cb.vu      # Get the full zone (zone transfer)
```
The program host is also powerful.  
```
# host -t MX cb.vu                   # Get the mail MX entry
# host -t NS -T sun.com              # Get the NS record over a TCP connection
# host -a sleepyowl.net              # Get everything
```

#### Reverse queries
Find the name belonging to an IP address (in-addr.arpa.). This can be done with `dig`, `host` and `nslookup`:
```
# dig -x 78.31.70.238
# host 78.31.70.238
# nslookup 78.31.70.238
```

#### /etc/hosts
Single hosts can be configured in the file /etc/hosts instead of running `named` locally to resolve the hostname queries. The format is simple, for example:  
`78.31.70.238   sleepyowl.net   sleepyowl`
The priority between hosts and a dns query, that is the name resolution order, can be configured in /etc/nsswitch.conf AND /etc/host.conf

### DHCP

Some distributions (SuSE) use dhcpcd as client. The default interface is eth0.  
```
# dhcpcd -n eth0           # Trigger a renew (does not always work)
# dhcpcd -k eth0           # release and shutdown
```
The lease with the full information is stored in:  
`/var/lib/dhcpcd/dhcpcd-eth0.info`

### Traffic analysis
Bmon is a small console bandwidth monitor and can display the flow on different interfaces.  

#### Sniff with tcpdump
```
# tcpdump -nl -i bge0 not port ssh and src \(192.168.16.121 or 192.168.16.54\)
# tcpdump -n -i eth1 net 192.168.16.121           # select to/from a single IP
# tcpdump -n -i eth1 net 192.168.16.0/24          # select traffic to/from a network
# tcpdump -l > dump && tail -f dump               # Buffered output
# tcpdump -i rl0 -w traffic.rl0                   # Write traffic headers in binary file
# tcpdump -i rl0 -s 0 -w traffic.rl0              # Write traffic + payload in binary file
# tcpdump -r traffic.rl0                          # Read from file (also for ethereal
# tcpdump port 80                                 # The two classic commands
# tcpdump host google.com
# tcpdump -i eth0 -X port \(110 or 143\)          # Check if pop or imap is secure
# tcpdump -n -i eth0 icmp                         # Only catch pings
# tcpdump -i eth0 -s 0 -A port 80 | grep GET      # -s 0 for full packet -A for ASCII
# timeout 60 tcpdump -n -i eth0 -w dump icmp &    # run for 60s and write output to a file
```
Additional important options:
-A     Print each packets in clear text (without header)
-X     Print packets in hex and ASCII
-l     Make stdout line buffered
-D     Print all interfaces available

#### Scan with nmap
Nmap is a port scanner with OS detection, it is usually installed on most distributions and is also available for Windows.  
```
# nmap cb.vu                   # scans all reserved TCP ports on the host
# nmap -sP 192.168.16.0/24     # Find out which IP are used and by which host on 0/24
# nmap -p 443 -PN 192.168.0.1  # scan for port 443 without ping
# nmap -sS -sV -O cb.vu        # Do a stealth SYN scan with version and OS detection
PORT      STATE  SERVICE             VERSION
22/tcp    open   ssh                 OpenSSH 3.8.1p1 FreeBSD-20060930 (protocol 2.0)
25/tcp    open   smtp                Sendmail smtpd 8.13.6/8.13.6
80/tcp    open   http                Apache httpd 2.0.59 ((FreeBSD) DAV/2 PHP/4.
[...]
Running: FreeBSD 5.X
Uptime 33.120 days (since Fri Aug 31 11:41:04 2007)
```
Other non standard but useful tools are hping (www.hping.org) an IP packet assembler/analyzer and fping (fping.sourceforge.net). fping can check multiple hosts in a round-robin fashion.

### Netcat
Netcat (nc) is better known as the "network Swiss Army Knife", it can manipulate, create or read/write TCP/IP connections. Here some useful examples, there are many more on the net.  
You might need to use the command `netcat` instead of `nc`. Also see the similar command socat.

#### File transfer
Copy a large folder over a raw tcp connection. The transfer is very quick (no protocol overhead) and you don't need to mess up with NFS or SMB or FTP or so, simply make the file available on the server, and get it from the client. Here 192.168.1.1 is the server IP address.  
```
server# tar -cf - -C VIDEO_TS . | nc -l -p 4444         # Serve tar folder on port 4444
client# nc 192.168.1.1 4444 | tar xpf - -C VIDEO_TS     # Pull the file on port 4444
server# cat largefile | nc -l 5678                      # Server a single file
client# nc 192.168.1.1 5678 > largefile                 # Pull the single file
server# dd if=/dev/da0 | nc -l 4444                     # Server partition image
client# nc 192.168.1.1 4444 | dd of=/dev/da0            # Pull partition to clone
client# nc 192.168.1.1 4444 | dd of=da0.img             # Pull partition to file
```

#### Other hacks

##### Remote shell
```
# nc -lp 4444 -e /bin/bash                        # Provide a remote shell (server backdoor)
# nc -lp 4444 -e cmd.exe                          # remote shell for Windows
```

#### Emergency web server
Serve a single file on port 80 in a loop.  
`# while true; do nc -l -p 80 < unixtoolbox.xhtml; done`

#### Chat
```
alice# nc -lp 4444
bob  # nc 192.168.1.1 4444
```

#### Copy files via network
```
# echo -n '' > /etc/ssh/sshd_config ; ssh -l username 10.0.0.1 "sudo cat /etc/ssh/sshd_config" | tee -a /etc/ssh/sshd_config
```