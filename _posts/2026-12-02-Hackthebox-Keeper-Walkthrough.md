---
title: "Hackthebox Keeper Walkthrough"
description: "Hackthebox Keeper Walkthrough"
date: 2026-12-02 09:14:45 +0530
categories: [Walkthrough]
tags: [hackthebox,Keeper,Walkthrough,Linux]
image :
    path : /assets/img/keeper/banner.png
---

- Keeper is a Linux Easy Level Machine . a Request Tracker instance with default creds leaks a user's default password , and then a KeePass memory dump vulnerable to CVE-2023-32784 gives me the master password , inside which is the root SSH key .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- nmap .

```
$ nmap -sC -sV -p- 10.129.229.41 --min-rate=5000 -oN keeper.nmap

22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu
80/tcp open  http    nginx 1.18.0 (Ubuntu)
```

- just ssh and http . the web root points me at `tickets.keeper.htb` , so into the hosts file it goes .

![](/assets/img/keeper/20251224193108.png)
![](/assets/img/keeper/20251224194317.png)

- the main page does nothing useful , but `tickets.keeper.htb/rt/` is a Request Tracker login . RT ships with well-known default credentials `root : password` , and those just work .

![](/assets/img/keeper/20251224194810.png)

```
http://tickets.keeper.htb/rt/
```

## <span style="color: DarkSalmon;"><b># Foothold</b></span>
-----

- inside RT i browse the users and find `lnorgaard` . the admin comment on the account notes that the initial password was set to `Welcome2023!` and never changed .

![](/assets/img/keeper/20251224195917.png)
![](/assets/img/keeper/20251224200411.png)

```
lnorgaard@keeper.htb
New user. Initial password set to Welcome2023!
```

- that password works for SSH as lnorgaard . the user flag is in the home directory , alongside a very interesting `RT30000.zip` .

```
$ ssh lnorgaard@10.129.229.41
lnorgaard@keeper:~$ ls
RT30000.zip  user.txt
```

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- i pull `RT30000.zip` back to my box . it contains a KeePass database `passcodes.kdbx` and a full process dump `KeePassDumpFull.dmp` . cracking the kdbx directly gets nowhere .

![](/assets/img/keeper/20251224201607.png)

- the dump is the key . KeePass 2.x before 2.54 is vulnerable to `CVE-2023-32784` : the master password can be recovered almost entirely from a memory dump , because each character leaves a recoverable artifact . there's a rust tool for exactly this .

```
https://github.com/JorianWoltjer/keepass-dump-extractor
```

- it recovers the master password with a couple of garbled characters , which i reason out as the Danish dessert `rødgrød med fløde` .

```
passcodes:$keepass$...:rødgrød med fløde
```

![](/assets/img/keeper/20251224204056.png)

- opening the kdbx with that master password reveals a note for the root account , and more importantly a PuTTY `.ppk` private key for root . the kdbx password itself doesn't log me in over SSH .

![](/assets/img/keeper/20251224204504.png)

- so i convert the PuTTY key to an OpenSSH key with puttygen and use it .

```
$ puttygen root.ppk -O private-openssh -o id_rsa
$ chmod 600 id_rsa
$ ssh root@10.129.229.41 -i id_rsa
root@keeper:~# cat /root/root.txt
```

- Keeper done . default RT creds for the foothold , then the headline KeePass dump CVE to recover the master password , and the stored PuTTY key gave root . a fun box that was very current when it dropped .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, I’d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
