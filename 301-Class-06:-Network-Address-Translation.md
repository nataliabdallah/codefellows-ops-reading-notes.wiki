[102 OPS](https://github.com/codefellows/seattle-ops-102d10) | [Home](https://github.com/nataliabdallah/102-reading-notes/wiki) | [README.md](https://github.com/nataliabdallah/102-reading-notes#readme) | [Portfolio](https://github.com/nataliabdallah) | [←](https://github.com/nataliabdallah/codefellows-ops-reading-notes/wiki/301-Class-05:-VPN-Tunnel) | [→](https://github.com/nataliabdallah/codefellows-ops-reading-notes/wiki/301-Class-07:-Web-Server-Deployment)

Reading
[Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)

# What is the main purpose for implementing NAT on a network?
To give multiple devices with different private IP addresses a single public address.
# At what layer of the OSI model does NAT happen?
Layer 3
# What happens to packets when NAT runs out of addresses in the pool of available IPs?
the packets will be dropped, and ICMP: host unreachable message will be sent
# What disadvantage does using NAT pose for routers?
routers now have to tamper with port numbers which is Layer 3 where originally, a router shouldn't have to because it's Layer 2
<br>
Videos
[Network Address Translation (NAT)](https://www.professormesser.com/network-plus/n10-007/network-address-translation-3/)
[Common Network Types](https://www.professormesser.com/network-plus/n10-007/common-network-types/)
[IPv4 and IPv6 Addressing](https://www.professormesser.com/network-plus/n10-007/ipv4-and-ipv6-addressing/)