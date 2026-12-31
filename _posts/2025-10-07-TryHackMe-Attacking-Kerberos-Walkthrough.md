---
title: "TryHackMe Attacking Kerberos Walkthrough"
description: "TryHackMe Machine Walkthrough"
date: 2025-10-07 00:00:00 +0530
categories: [Walkthrough]
tags: [TryHackMe,Attacking Kerberos,Walkthrough,Windows,ActiveDirectory]
image :
    path : /assets/img/attackingkerberos/banner.png
---

- Attacking Kerberos is a Windows Active Directory room on TryHackMe that walks through the main ways we abuse Kerberos , from enumerating valid usernames to Kerberoasting , AS-REP roasting , and finally forging a golden ticket with mimikatz . this is a write up of the key steps i took on the CONTROLLER.local domain .

| Name       | Attacking Kerberos |
| ---------- | ------------------ |
| Level      | Medium             |
| Technology | Windows            |
| Platform   | Tryhackme          |

So let's start .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
---------
- the first thing Kerberos lets us do without any credentials is validate usernames , because the KDC responds differently for valid and invalid accounts . i used kerbrute to enumerate the domain users against the domain controller .

```bash
./kerbrute userenum --dc CONTROLLER.local -d CONTROLLER.local User.txt
```

```
[+] VALID USERNAME:  admin1@CONTROLLER.local
[+] VALID USERNAME:  administrator@CONTROLLER.local
[+] VALID USERNAME:  httpservice@CONTROLLER.local
[+] VALID USERNAME:  sqlservice@CONTROLLER.local
[+] VALID USERNAME:  user1@CONTROLLER.local
...
Done! Tested 100 usernames (10 valid) in 3.904 seconds
```

- the room gives us administrator access to the box so we can work with the Kerberos attack tooling ( mimikatz and Rubeus are already in the Downloads folder ) . i connected in and pointed the host file at the domain controller .

```
echo 10.10.188.62 CONTROLLER.local >> C:\Windows\System32\drivers\etc\hosts
```

## <span style="color: DarkSalmon;"><b># Kerberoasting</b></span>
---------
- Kerberoasting targets service accounts . any domain user can request a service ticket ( TGS ) for an account that has a Service Principal Name , and part of that ticket is encrypted with the service account's password hash , so we can crack it offline . i used Rubeus to harvest the roastable tickets , then cracked them with hashcat using mode `13100` ( Kerberos 5 TGS-REP ) .

```bash
hashcat -m 13100 -a 0 hash.txt Pass.txt -O
```

![](/assets/img/attackingkerberos/20241015203758.png)

## <span style="color: DarkSalmon;"><b># AS-REP Roasting</b></span>
---------
- AS-REP roasting is the sibling attack , and it works against accounts that have "do not require Kerberos pre-authentication" set . for those accounts the KDC will hand back an AS-REP encrypted with the user's password , which we can also crack offline . that one uses hashcat mode `18200` .

```bash
hashcat -m 18200 -a 0 hash2.txt Pass.txt -O
```

![](/assets/img/attackingkerberos/20241015204201.png)

## <span style="color: DarkSalmon;"><b># Golden Ticket</b></span>
---------
- the final and most powerful step is forging a golden ticket . with mimikatz i dumped the hash of the `krbtgt` account , which is the key used to sign every ticket in the domain . anyone who has the krbtgt hash can mint tickets for any user , including a Domain Admin , that the whole domain will trust .

```
mimikatz # lsadump::lsa /inject /name:krbtgt
mimikatz # kerberos::golden /user:Administrator /domain:controller.local /sid:<domain SID> /krbtgt:<krbtgt hash> /id:500 /ptt
```

- i also used `sekurlsa::logonpasswords` to pull cached credentials out of memory , which on a parent / child domain setup can expose accounts like `corpmngr` and their NTLM hashes .

```
mimikatz # sekurlsa::logonpasswords
 * Username : corpmngr
 * Domain   : CHILD
 * NTLM     : <redacted>
```

- with a golden ticket loaded into the session , i had full domain admin style access across the environment . Attacking Kerberos is a fantastic room for actually understanding why Kerberos attacks are so devastating , the krbtgt hash is effectively the keys to the kingdom .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, I’d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
