[Home](https://github.com/nataliabdallah/102-reading-notes/wiki) | [README.md](https://github.com/nataliabdallah/102-reading-notes#readme) | [Portfolio](https://github.com/nataliabdallah) | [←](https://github.com/nataliabdallah/codefellows-ops-reading-notes/wiki/401-Class-39:-SQLi-with-Burp-Suite,-WebGoat) | [→](https://github.com/nataliabdallah/codefellows-ops-reading-notes/wiki/401-Class-42:-Pass-the-Hash-with-Mimikatz)

Reading
[What is Mimikatz?](https://www.varonis.com/blog/what-is-mimikatz/)

# Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.
<img width="721" alt="Screenshot 2024-03-05 at 1 40 12 PM" src="https://github.com/nataliabdallah/codefellows-ops-reading-notes/assets/143548087/196518b9-3b2c-4baa-99d4-0d2f5b10d664">
1. Pass-the-hash: you don't even need the password, you just need the hash string to have access.
2. Pass-the-ticket: Very similar to pass-the-hash, except Microsoft stores their passwords in something called a ticket vs hash. So you pass a Kerberos ticket vs a hash to have access.


# What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.

<img width="713" alt="Screenshot 2024-03-05 at 1 45 06 PM" src="https://github.com/nataliabdallah/codefellows-ops-reading-notes/assets/143548087/15fb607b-e674-405f-8934-ee7ecfd29750">

1. By using the principle of least privilege, then you can mitigate an attacker having access to systems
2. Turning off debugging privileges would fall under the same principle and is necessary since Mimikatz can exploit this debugging privilege.