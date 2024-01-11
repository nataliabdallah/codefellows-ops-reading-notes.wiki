[102 OPS](https://github.com/codefellows/seattle-ops-102d10) | [Home](https://github.com/nataliabdallah/102-reading-notes/wiki) | [README.md](https://github.com/nataliabdallah/102-reading-notes#readme) | [Portfolio](https://github.com/nataliabdallah) | [←](https://github.com/nataliabdallah/codefellows-ops-reading-notes/wiki/301-Class-01:-Network-Traffic-Analysis-with-Wireshark) | [→](https://github.com/nataliabdallah/codefellows-ops-reading-notes/wiki/301-Class-03:-Network-Segmentation)

Reading
For Lecture & Lab
# [What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques/)

A program that checks network ports to see if they are
1. open
2. closed
3. or filtered

# What is a port? Describe it with an analogy that would help a family member understand.

A port is just as the name states, like when you have all the ports in a country by the bodies of water for example that surround America. These ports are where ships come in to deliver cargo and pick up cargo to be shipped to the ports of other countries. It is an access point that allows to go into a determined group that is somewhat closed off.
![modern-isometric-icon-or-infographic-element-representing-low-poly-cargo-port-with-cranes-loading-containers-on-the-container-ship-trucks-forklifts-vector](https://github.com/nataliabdallah/codefellows-ops-reading-notes/assets/143548087/9631cddb-c5e3-4daf-9e52-2da3d3ee18c5)

# What does a port scanner send to a port to check the current status?

It sends a request to connect to a port either TCP or UDP, and it records the response.
of the three possible port scanning responses

# When a port scanner sends a request to connect, what are the three possible responses? Describe them.
1. Open
2. Closed
3. filtered/dropped/blocked
<br>
Port Scanning Techniques: (Used by hackers)<br>
1. Ping Scan - ICMP packets are sent and wait for response<br>
2. TCP Half Open - also called: syn scan - a fast scan that requests an Acknowledgment packet from the receiver (the flirt)<br>
3. TCP Connect - Completes the process TCP Half Open started (full circle)<br>
4. UDP - Slower than TCP scan, used to send payload to the receiver (DNS Request), (the sweet talker)<br>
5. Stealth Scanning - Quiet and not obvious, (the peeping tom)

# What is the difference between TCP and UDP?
The main difference is TCP requires confirmation the packet was received.
<br>
UDP does not required confirmation. That's why UDP is used for gaming, streaming, etc. Becaue its faster
Also: UDP scans are slower

<brk>

[Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)

# List and describe the ports used for the following:
<br>
+ Telnet  - TCP Port 23 - allows you to connect to a device remotely, but you can see passwords being inputted through this port so it's not used
<br>
SSH - TCP Port 22 - a more secure way to access a device remotely because it is encrypted- ssh stands fore "Secure Shell"
<br>
DNS - UDP Port 53 - but it will also use TCP Port 53 for large data transfers (Domain Name System) When you type in a website name on your Internet Browser, you are utilizing DNS Port 53 to do it, to get to the website.
<br>
SMTP - TCP Port 25 / Encrypted form of SMTP uses TLS: TCP Port 587 - This is used to send mail. Specifically to send. Not to receive. That's what IMAP and POP3 are for. (think of it like going to the post office to receive and read your mail when you utilize POP3, and IMAP allows you to delete an email, and all inboxes will have the email deleted as well.
<br>
HTTP- TCP Port 80 - hyper text transfer protocol, is what is used inside websites once you established connection using PORT 53 (DNS), what takes place on the site is Port 80 (HTTP is not encrypted) it is a basic plot of land
<br>
HTTPS- TCP Port 443 Hyper Text Transfer Protocol Secure is the same as HTTP but it uses encrypted communication, so its a castle with fortifications that has improved over the years the kind of material used (started out with SSL: Secure Socket Layer, to newer servers use TLS: Transport Layer Security)
<br>
RDP- TCP Port 3389- makes the most sense when trying to understand Ports, because when you connect to this port, you have access to the computer you just established that connected port with, which is a really good direct way of understanding what happens every time you use a port.
<br>
Ping- No Port is assigned to a ping: Ping uses ICMP packets and ICMP does not use port numbers (but there is such a thing as a TCP Ping: where instead of a 3-way TCP Handshake, only the first 2 steps are performed, and the delay between is measured)
<br>


![qrcode_www google com](https://github.com/nataliabdallah/codefellows-ops-reading-notes/assets/143548087/8eb49006-4214-4854-b3ce-ee78f7e0d1e9)


