<!---
Begin with a statement addressing why this topic matters as it relates to what you are studying in this module.
--->
# Network Address Translation

[Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)
1. What is the main purpose for implementing NAT on a network?
    - The main purpose of NAT network is to allow multiple devices to access the internet through a single public address. The translation of a private IP address to a public IP adress is required to achieve this. 
2. At what layer of the OSI model does NAT happen?
    - Layer 3 the Network layer.
3. What happens to packets when NAT runs out of addresses in the pool of available IPs?
    - When no address is left in the pool configured then the packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent. 
4. What disadvantage does using NAT pose for routers?
    - Translation results in switching path delays
    - Certain applications will not function while NAT is enabled
    - Complicated tunneling protocols such as IPsec
    - For the router: The router being a network layer device, should not tamper with port numbers (transport layer) but it has to do so beacuse of NAT.

#
[Network Address Translation (NAT)](https://www.professormesser.com/network-plus/n10-007/network-address-translation-3/)
[Common Network Types](https://www.professormesser.com/network-plus/n10-007/common-network-types/)
[IPv4 and IPv6 Addressing](https://www.professormesser.com/network-plus/n10-007/ipv4-and-ipv6-addressing/)
