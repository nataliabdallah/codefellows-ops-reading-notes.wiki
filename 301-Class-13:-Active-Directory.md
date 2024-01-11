[102 OPS](https://github.com/codefellows/seattle-ops-102d10) | [Home](https://github.com/nataliabdallah/102-reading-notes/wiki) | [README.md](https://github.com/nataliabdallah/102-reading-notes#readme) | [Portfolio](https://github.com/nataliabdallah) | [←](https://github.com/nataliabdallah/codefellows-ops-reading-notes/wiki/301-Class-12:-Domain-Controller) | [→](https://github.com/nataliabdallah/codefellows-ops-reading-notes/wiki/301-Class-14:-Group-Policy)

Reading
# [What is Active Directory?](https://www.cyberark.com/what-is/active-directory/)
It's an identity management service for Windows Domain Networks
# What exactly is “Active Directory” and are the key services it provides?
The Key services:
1. AD DS - Active Directory Domain Services - Manages users and resources
2. AD LDS - Active Directory Lightweight Directory Services - low-overhead version of AD DS for directory enabled applications
3. AD CS - Active Directory Certificate Services - for issuing and managing digital security certificates
4. AD FS - Active Directory Federation Services - For sharing identity and access management information across organizations and enterprises (controlling access permissions to documents, workbooks, presentations, etc.)
5. AD RMS - Active Directory Rights management Services - For info right management 
# What are the differences between a domain, forest, and tree in Active Directory?
A domain is a collection of users and devices that share the same Active Directory, A tree is a collection of domains and a forest is a collection of trees. The forest serves as a security boundary for an enterprise network. The forest isn't part of a namespace. like corp.globex.com
# How can objects (e.g. users, devices) within a domain be grouped?
To make it simple for admin, users and devices can be grouped into OUs - organizational Units - to mirror geographical structures and add group policies to these groups.
# Explain the benefits of Active Directory, as you would to a family member.
Active Directory is like a big palm pilot. Makes it easy for the boss to add remove people. Only the right people can access certain things. Keeps everything safe, Makes sure only 1 password is used instead of thousands. 
Videos
[DHCP Overview](https://www.professormesser.com/network-plus/n10-008/n10-008-video/dhcp-overview-n10-008/)
[Configuring DHCP](https://www.professormesser.com/network-plus/n10-008/n10-008-video/configuring-dhcp-n10-008/)