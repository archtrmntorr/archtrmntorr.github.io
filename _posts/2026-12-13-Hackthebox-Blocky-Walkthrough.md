---
title: "Hackthebox Blocky Walkthrough"
description: "Hackthebox Blocky Walkthrough"
date: 2026-12-13 20:09:58 +0530
categories: [Walkthrough]
tags: [hackthebox,Blocky,Walkthrough,Linux]
image :
    path : /assets/img/blocky/banner.png
---

- Blocky is a Linux Easy Level Machine themed around Minecraft . the dev left some java plugin files on the web server which contain a hardcoded database password , and that same password has been reused for the `notch` user's SSH login , who happens to have full `sudo` rights .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we start with the nmap scan

```
â”Œâ”€â”€(kaliã‰¿kali)-[~/Desktop/HTB/Blocky]
â””â”€$ nmap -sC -sV -p- 10.10.10.37 --min-rate=1500
PORT      STATE  SERVICE   VERSION
21/tcp    open   ftp       ProFTPD 1.3.5a
22/tcp    open   ssh       OpenSSH 7.2p2 Ubuntu 4ubuntu2.2
80/tcp    open   http      Apache httpd 2.4.18
|_http-title: Did not follow redirect to http://blocky.htb
25565/tcp open   minecraft Minecraft 1.11.2
```

- ftp , ssh , http and a Minecraft server on `25565` . the http title redirects to `blocky.htb` so i add that to my `/etc/hosts` .

```
10.10.10.37 blocky.htb
```

![](/assets/img/blocky/20250612055524.png)

![](/assets/img/blocky/20250612055533.png)

- the website is a WordPress blog talking about a Minecraft server . a directory brute force reveals `/phpmyadmin` and more importantly a `/plugin` directory .

![](/assets/img/blocky/20250612061121.png)

![](/assets/img/blocky/20250612063632.png)

![](/assets/img/blocky/20250612063651.png)

## <span style="color: DarkSalmon;"><b># Foothold</b></span>
-----

- inside `/plugin/files` there are two java archive files , `BlockyCore.jar` and `griefprevention...jar` . i download `BlockyCore.jar` and decompile it ( jars are just zip files with class files , easy to decompile ) .

![](/assets/img/blocky/20250612063806.png)

![](/assets/img/blocky/20250612064257.png)

- and inside the decompiled `BlockyCore` class there are hardcoded database credentials

```
public String sqlHost = "localhost";
public String sqlUser = "root";
public String sqlPass = "8YsqfCTnvxAUeduzjNSXe22";
```

- i can use these in phpmyadmin to log into the database and look at the wordpress `wp_users` table , which gives me the user `notch` and his password hash .

![](/assets/img/blocky/20250612065236.png)

![](/assets/img/blocky/20250612065327.png)

- but honestly the simplest thing to try is password reuse . `notch` is the name of Minecraft's creator and the box is Minecraft themed , so i just try that database password `8YsqfCTnvxAUeduzjNSXe22` as the SSH password for `notch` .

![](/assets/img/blocky/20250612070406.png)

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- and it works , i am logged in as `notch` over SSH . i grab the user flag and run `sudo -l`

![](/assets/img/blocky/20250612070534.png)

![](/assets/img/blocky/20250612070546.png)

```
notch@Blocky:~$ sudo -l
User notch may run the following commands on Blocky:
    (ALL : ALL) ALL
notch@Blocky:~$ sudo su
root@Blocky:~# cat /root/root.txt
69f99eabc02c562cf6b67c91b7a00b46
```

- `notch` can run anything as root , so `sudo su` and we are done . Blocky is all about hunting for hardcoded secrets in files and then trying password reuse , a super common real-world mistake .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
