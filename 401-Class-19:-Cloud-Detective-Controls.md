[Home](https://github.com/nataliabdallah/102-reading-notes/wiki) | [README.md](https://github.com/nataliabdallah/102-reading-notes#readme) | [Portfolio](https://github.com/nataliabdallah) | [←](https://github.com/nataliabdallah/codefellows-ops-reading-notes/wiki/401-Class-18:-Logging-and-Monitoring) | [→]()

Reading
[What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

Videos

[AWS re:Inforce 2019: Threat Detection on AWS: An Introduction to Amazon GuardDuty (FND216)](https://www.youtube.com/watch?v=czsuZXQvD8E&ab_channel=AmazonWebServices)

# What are some of the IoCs that GuardDuty can detect?
Indicators of Compromise (IoCs)- unusual resources launched, port scan performed, resource permissions discovery, bitcoin activity, etc
# What are some of the data sources which GuardDuty can use?
VPC flow Logs, Clout Trail Events, and DNS Logs
# How does GuardDuty use access behavior to spot potential malicious activity?
sites hosting hacker tools, cryptocurrency mining pools, 
detecting unusual out of the ordinary base line behavior. Unusual API activity, unusual logins
(The speaker warns about: after getting the service, don't start doing unusual things, because you're now putting it into the baseline model)

(Which basically is saying: it accesses a baseline and learns from the behavior. So, if your company is based off of doing unusual things, then no baseline can be made, and this won't work for you, and you're better off hiring someone to be more upclose and personal with your company)