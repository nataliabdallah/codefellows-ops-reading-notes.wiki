[Home](https://github.com/nataliabdallah/102-reading-notes/wiki) | [README.md](https://github.com/nataliabdallah/102-reading-notes#readme) | [Portfolio](https://github.com/nataliabdallah) | [←](https://github.com/nataliabdallah/codefellows-ops-reading-notes/wiki/401-Class-13:-Reconstructing-a-Cloud-Attack-with-Splunk) | [→](https://github.com/nataliabdallah/codefellows-ops-reading-notes/wiki/401-Class-16:-Cloud-Identity-and-Access-Management-(IAM)-with-AWS)


Reading
[The Pros and Cons of Network Intrusion Detection Systems](https://blog.rapid7.com/2017/01/11/the-pros-cons-of-intrusion-detection-systems/)

# List 2 differences between firewalls and an IDS?

An Intrusion Detection System (IDS), notifies and alerts that something is happening VS. A firewall will prevent it from happening

IDS cannot process Encrypted packets, so no notification will be sent out if intruder uses encrypted packets to slip into the network

# Under what circumstances would you choose a network-based IDS over a host-based IDS?

NIDS are best if you control the network, but to add an extra layer of awareness, Host based IDS are necessary when it's a specific device you need to secure.

# Name 3 major drawbacks of a NIDS?
1. They only notify, but don't have some procedure in place to handle the situations it is notifying about
2. IP Packets can still be Faked (the network address can still be spoofed)
3. It can be crashed by protocol analyzer bugs and invalid data, (like putting something over a regular security camera) 


Videos

[Network Intrusion Detection and Prevention - CompTIA Security+ SY0-501 - 2.1](https://www.youtube.com/watch?v=hEgWPWIuq_s&ab_channel=ProfessorMesser)