---
title: "Hackthebox ChatterBox Walkthrough"
description: "Hackthebox ChatterBox Walkthrough"
date: 2026-11-16 13:11:22 +0530
categories: [Walkthrough]
tags: [hackthebox,ChatterBox,Walkthrough,Windows]
image :
    path : /assets/img/chatterbox/banner.png
---

- ChatterBox is a Windows Medium Level Machine . it runs the AChat chat server which has a classic buffer overflow , that gives a shell as a low-priv user , and then the admin password sits in cleartext in the autologon registry keys .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- the box is quiet on the usual ports , the interesting service is AChat listening on high UDP/TCP ports . AChat has a well-known stack buffer overflow with a public exploit , i just need to patch in my own shellcode / listener .

![](/assets/img/chatterbox/20251106222113.png)
![](/assets/img/chatterbox/20251106222159.png)
![](/assets/img/chatterbox/20251106222306.png)
![](/assets/img/chatterbox/20251106222337.png)

## <span style="color: DarkSalmon;"><b># Foothold</b></span>
-----

- i generate the right shellcode for the exploit , fire it , and catch a shell as `alfred` . the user flag is on his desktop .

```
C:\Windows\system32> whoami
chatterbox\alfred
C:\Users\Alfred\Desktop> type user.txt
```

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- i check the Winlogon registry key , which often holds autologon credentials in plaintext .

```
C:\Windows\system32> reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"
    DefaultUserName    REG_SZ    Alfred
    AutoAdminLogon     REG_SZ    1
    DefaultPassword    REG_SZ    Welcome1!
```

- `Welcome1!` is right there . alfred can't read root directly ( the flag's permissions are locked down ) , but password reuse is the key : the Administrator account uses the same password . i just psexec in with it .

```
$ impacket-psexec administrator:'Welcome1!'@10.129.64.193
C:\Windows\system32> whoami
nt authority\system
C:\Users\Administrator\Desktop> type root.txt
```

- ChatterBox done . a textbook Windows buffer overflow for the foothold and a plaintext autologon password reused on the admin account for root . worth doing by hand at least once to practice the overflow .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, I’d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
