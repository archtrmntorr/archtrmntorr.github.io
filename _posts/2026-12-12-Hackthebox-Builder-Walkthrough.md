---
title: "Hackthebox Builder Walkthrough"
description: "Hackthebox Builder Walkthrough"
date: 2026-12-12 09:14:00 +0530
categories: [Walkthrough]
tags: [hackthebox,Builder,Walkthrough,Linux]
image :
    path : /assets/img/builder/banner.png
---

- Builder is a Linux Medium Level Machine . it runs a Jenkins vulnerable to the CVE-2024-23897 arbitrary file read , which i use to pull a user's bcrypt hash and crack it , then decrypt a stored SSH credential from inside Jenkins to get root's key .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- nmap shows SSH and Jenkins .

```
$ nmap -sC -sV -p- 10.129.230.220 --min-rate=5000 -oN builder.nmap

22/tcp   open  ssh     OpenSSH 8.9p1 Ubuntu
8080/tcp open  http    Jetty 10.0.18
|_http-title: Dashboard [Jenkins]
```

- the Jenkins version is affected by `CVE-2024-23897` : the CLI parses an `@file` argument and will read arbitrary files one line at a time .

![](/assets/img/builder/20260110151150.png)
![](/assets/img/builder/20260110151246.png)
![](/assets/img/builder/20260110151325.png)
![](/assets/img/builder/20260110151312.png)

## <span style="color: DarkSalmon;"><b># Foothold</b></span>
-----

- i use a ready exploit that wraps the CLI file read into a shell . first i confirm it by reading `/etc/passwd` , then i grab the Jenkins user flag and the files i'll need for privesc .

![](/assets/img/builder/20260110154328.png)
![](/assets/img/builder/20260110154630.png)
![](/assets/img/builder/20260110154730.png)

```
$ python3 jenkins_fileread.py -u http://10.129.230.220:8080/
file> /var/jenkins_home/user.txt
file> /var/jenkins_home/users/jennifer_12108429903186576833/config.xml
<passwordHash>#jbcrypt:$2a$10$UwR7BpEH.ccfpi1tv6w/XuBtS44S7oUpR2JYiobqxcDQJeN/L4l1a</passwordHash>
```

![](/assets/img/builder/20260110160642.png)
![](/assets/img/builder/20260110161323.png)

- jennifer's password is a bcrypt hash . hashcat in `-m 3200` mode cracks it fast .

![](/assets/img/builder/20260110161759.png)
![](/assets/img/builder/20260110162224.png)
![](/assets/img/builder/20260110162235.png)

```
$ hashcat -m 3200 hash.txt rockyou.txt
...:princess
```

- `jennifer : princess` logs into Jenkins as an admin .

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- the file read already gave me `credentials.xml` ( an encrypted SSH key for root ) , plus `master.key` and `hudson.util.Secret` . with those three i can decrypt the credential offline , but the cleanest path as admin is the Groovy script console , which decrypts stored secrets for me .

![](/assets/img/builder/20260110165646.png)
![](/assets/img/builder/20260110171420.png)
![](/assets/img/builder/20260110171712.png)
![](/assets/img/builder/20260110171946.png)

```
http://10.129.230.220:8080/manage/script
```

- running the decrypt snippet in the console prints root's private SSH key in plaintext .

![](/assets/img/builder/20260110172853.png)
![](/assets/img/builder/20260110172903.png)

- i save it and SSH in as root .

```
$ ssh root@10.129.230.220 -i id_rsa
root@builder:~# cat root.txt
```

- Builder done . the Jenkins `CVE-2024-23897` file read is the whole box : it leaked a crackable bcrypt hash for the login , and the admin console then decrypted the stored root SSH credential . a great lesson in how much Jenkins keeps lying around on disk .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, I’d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
