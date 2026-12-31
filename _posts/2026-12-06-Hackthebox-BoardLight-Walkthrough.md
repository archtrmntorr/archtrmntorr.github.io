---
title: "Hackthebox BoardLight Walkthrough"
description: "Hackthebox BoardLight Walkthrough"
date: 2026-12-06 21:14:08 +0530
categories: [Walkthrough]
tags: [hackthebox,BoardLight,Walkthrough,Linux]
image :
    path : /assets/img/boardlight/banner.png
---

- BoardLight is a Linux Easy Level Machine. In short it's a `Dolibarr` RCE to get a foothold, some reused credentials from a config file, and then a classic `CVE-2022-37706` (enlightenment) local privilege escalation to root.

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we start with the basic nmap scan

`nmap 10.10.11.11`

```
 archtrmntor  nmap 10.10.11.11                     
Starting Nmap 7.94SVN ( https://nmap.org ) at 2024-05-26 06:04 IST
Nmap scan report for 10.10.11.11
Host is up (0.29s latency).
Not shown: 998 closed tcp ports (reset)
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http
```

- Let's do a more detailed nmap scan

`nmap -sC -sV -p- 10.10.11.11 --min-rate=1000`

```
archtrmntor  nmap -sC -sV -p- 10.10.11.11 --min-rate=1000 
Starting Nmap 7.94SVN ( https://nmap.org ) at 2024-05-26 06:05 IST
Nmap scan report for 10.10.11.11
Host is up (0.29s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.11 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   3072 06:2d:3b:85:10:59:ff:73:66:27:7f:0e:ae:03:ea:f4 (RSA)
|   256 59:03:dc:52:87:3a:35:99:34:44:74:33:78:31:35:fb (ECDSA)
|_  256 ab:13:38:e4:3e:e0:24:b4:69:38:a9:63:82:38:dd:f4 (ED25519)
80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
|_http-title: Site doesn't have a title (text/html; charset=UTF-8).
|_http-server-header: Apache/2.4.41 (Ubuntu)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

- i think because of the difficulty of this machine there might not be that much functionality involved. Here is the home page of the website

![](/assets/img/boardlight/20240526060643.png)

- i see a form type thing in the last section of the website, i fill it and found nothing much interesting

![](/assets/img/boardlight/20240526060830.png)

- wappalyzer does not give us much information either. Let's do some directory brute forcing using feroxbuster

`feroxbuster -u http://10.10.11.11/`

![](/assets/img/boardlight/20240526061821.png)

- i found some directories like `/images` , `/css` , `/js` and some endpoints like

```
/about.php
/contact.php
/do.php
/portfolio.php
```

- i found something in the source code

![](/assets/img/boardlight/20240526061301.png)

- i didn't edit this in my `/etc/hosts` earlier because when i go to the ip address it usually redirects me, this time it didn't, so now that i see it here let me just edit my `/etc/hosts`

![](/assets/img/boardlight/20240526061507.png)

- i also saw a keyword like owl carousel, i did a quick google search but found nothing interesting

![](/assets/img/boardlight/20240526062127.png)

- i found an endpoint named `portfolio.php` but it wasn't much interesting, got a 404 there

![](/assets/img/boardlight/20240526062108.png)

- on the website i did not find any username or other information, i looked at the source code, did directory brute forcing, and the only functionality i found is the `Request a call back`. So the next logical step is subdomain enumeration.

- i found a subdomain named `crm.board.htb` using subdomain brute forcing with puredns (you can use wfuzz for this too)

```
wfuzz -c -w /usr/share/seclists/Discovery/DNS/namelist.txt --hc 400,404,403 -H "Host: FUZZ.board.htb" -u http://board.htb -t 100 --hh 15949
```

![](/assets/img/boardlight/20240526100125.png)

## <span style="color: DarkSalmon;"><b># Foothold</b></span>
-----

- Here we go, here is the landing page with a login id/password form

![](/assets/img/boardlight/20240526071208.png)

- there is something named `Dolibarr 17.0.0`. Let's do a quick google search

![](/assets/img/boardlight/20240526071402.png)

- i just put `admin admin` and i got logged in as admin, just a coincidence. i was thinking of some type of SQL injection or something else, but it was straight forward

![](/assets/img/boardlight/20240526071634.png)

- Dolibarr 17.0.0 is vulnerable to an authenticated RCE (`CVE-2023-30253`). The trick is that it blocks the `<?php` tag, but you can bypass the filter by changing the case to `<?PHP`. So let's create a website / page and inject our payload there

![](/assets/img/boardlight/20240526085407.png)

- i tried some xss and sqlmap first but didn't get anything out of it, so i went back to the RCE path

![](/assets/img/boardlight/20240526093837.png)

- there is a feature called create website (that instantly made me think i could just edit the template and get a reverse shell). i set up my listener and triggered the page, and it worked and gave me the reverse shell

![](/assets/img/boardlight/20240526154208.png)

- and i upgrade my shell using the python 3 command, getting some closer to success

`python3 -c 'import pty; pty.spawn("/bin/bash")'`

- Let's go for the user as we are the `www-data` shell

![](/assets/img/boardlight/20240526154317.png)

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- i run linpeas and don't find anything much, so i go for manual testing and after about an hour i find out this file

`/var/www/html/crm.board.htb/htdocs/conf/conf.php`

- as i would have found this in 5 minutes but i just stepped back from the htdocs directory multiple times. Here i found some server credentials

![](/assets/img/boardlight/20240527052319.png)

```
$dolibarr_main_db_user='dolibarrowner';
$dolibarr_main_db_pass='serverfun2$2023!!'
```

- as i found the credentials i don't think of logging into the db, instead i think of reusing the password (kinda fishy but thoughts are thoughts :) ). i tried it against ssh for the user `larissa` and i got logged in. It is an easy machine, what could i have expected more

![](/assets/img/boardlight/20240527052420.png)

- after getting user access i run linpeas again to get more information, here i got some unusual binary named `enlightenment`

![](/assets/img/boardlight/20240527053556.png)

- i did a quick google search and found this repository

`https://github.com/MaherAzzouzi/CVE-2022-37706-LPE-exploit`

- after this it's straight forward, so i just make a python 3 server and upload the file. but the catch is getting the file, though wget gave me an error and it took me 30 minutes also, so definitely i use another option, curl

![](/assets/img/boardlight/20240527060509.png)

- i change the permission for execution, run the file and i got root. Kinda super straight forward after looking at it as a walkthrough but doing it on your own makes things more challenging, some hints can take you further, just learn from your mistakes :)

![](/assets/img/boardlight/20240527060529.png)

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
