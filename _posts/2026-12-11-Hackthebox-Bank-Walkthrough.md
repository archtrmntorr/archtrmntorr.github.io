---
title: "Hackthebox Bank Walkthrough"
description: "Hackthebox Bank Walkthrough"
date: 2026-12-11 23:12:05 +0530
categories: [Walkthrough]
tags: [hackthebox,Bank,Walkthrough,Linux]
image :
    path : /assets/img/bank/banner.png
---

- Bank is a Linux Easy Level Machine . we find a leaked credentials file in a directory full of "encrypted" account files , use the support upload to drop a PHP shell disguised as a `.htb` file , and then escalate through a world writable `/etc/passwd` .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we start with the nmap scan

```
â”Œâ”€â”€(kaliã‰¿kali)-[~]
â””â”€$ nmap -sC -sV -p- 10.10.10.29 --min-rate=1500
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 6.6.1p1 Ubuntu
53/tcp open  domain  ISC BIND 9.9.5-3ubuntu0.14
80/tcp open  http    Apache httpd 2.4.7 ((Ubuntu))
|_http-title: Apache2 Ubuntu Default Page: It works
```

![](/assets/img/bank/20250610175812.png)

![](/assets/img/bank/20250610175823.png)

- ssh , DNS , and an http server that only shows the default Apache page . the presence of DNS on port `53` is the clue , the real site is served on a virtual host . i guess / enumerate the domain `bank.htb` and add it to my hosts file , and now i get a proper login page .

![](/assets/img/bank/20250611182114.png)

![](/assets/img/bank/20250611182126.png)

![](/assets/img/bank/20250611182239.png)

- i run a directory brute force against `bank.htb` and find some interesting folders , including `/uploads` , `/inc` and `/balance-transfer` .

![](/assets/img/bank/20250611111402.png)

![](/assets/img/bank/20250611114519.png)

```
/uploads              (Status: 301)
/inc                  (Status: 301)
/balance-transfer     (Status: 301)
```

## <span style="color: DarkSalmon;"><b># Foothold</b></span>
-----

- `/balance-transfer` is a directory full of `.acc` files that all look like encrypted blobs of the same size . i sort them by size , and one file is much smaller than the rest . that one has an "ERR ENCRYPT FAILED" header and the account details in plaintext .

![](/assets/img/bank/20250611114920.png)

![](/assets/img/bank/20250611114809.png)

![](/assets/img/bank/20250611115120.png)

![](/assets/img/bank/20250611115133.png)

![](/assets/img/bank/20250611184933.png)

![](/assets/img/bank/20250611184959.png)

![](/assets/img/bank/20250611203139.png)

![](/assets/img/bank/20250611204324.png)

```
+=================+
| HTB Bank Report |
+=================+
===UserAccount===
Email: chris@bank.htb
Password: !##HTBB4nkP4ssw0rd!##
===UserAccount===
```

- i log into the bank application with `chris@bank.htb:!##HTBB4nkP4ssw0rd!##` . in the support section there is a file upload .

![](/assets/img/bank/20250611204416.png)

![](/assets/img/bank/20250611204457.png)

![](/assets/img/bank/20250611204530.png)

![](/assets/img/bank/20250611204645.png)

![](/assets/img/bank/20250611204802.png)

![](/assets/img/bank/20250611204921.png)

- intercepting the upload in Burp and looking at the source , there is a comment telling us that files with a `.htb` extension are executed as PHP (a little note the developer left in) . so i upload my PHP reverse shell renamed to `shell.htb` , browse to it in `/uploads` , and catch a shell as `www-data` .

![](/assets/img/bank/20250611205119.png)

![](/assets/img/bank/20250611205421.png)

![](/assets/img/bank/20250611205442.png)

![](/assets/img/bank/20250611205531.png)

![](/assets/img/bank/20250611205633.png)

![](/assets/img/bank/20250611205724.png)

```
www-data@bank:/home/chris$ cat user.txt
b7ce97b05fec309d7951d6356418118c
```

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- enumerating the system , `/etc/passwd` turns out to be world writable . that is game over , because i can just add my own entry with UID 0 and a password hash i control .

![](/assets/img/bank/20250611210012.png)

![](/assets/img/bank/20250611210506.png)

![](/assets/img/bank/20250611212006.png)

![](/assets/img/bank/20250611212036.png)

- i generate a password hash with `openssl passwd` and append a root-level user to `/etc/passwd` , then `su` into it .

```
archtrmntor:$1$tCKwrBES$ItjZRAvT48md2iyDaCAWy/:0:0:we-are-root:/root:/bin/bash
```

```
root@bank:~# cat /root/root.txt
0fc957d8255b7adbf5f2bb1d5f357444
```

![](/assets/img/bank/20250611211959.png)

- and that's Bank done . the "find the odd file out by size" step is a fun bit of enumeration , and a writable `/etc/passwd` is about as clean a privesc as it gets . (there is also an intended path via a SUID `emergency` binary , but the passwd route is quicker .)

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
