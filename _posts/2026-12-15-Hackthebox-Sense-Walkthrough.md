---
title: "Hackthebox Sense Walkthrough"
description: "Hackthebox Sense Walkthrough"
date: 2026-12-15 19:18:44 +0530
categories: [Walkthrough]
tags: [hackthebox,Sense,Walkthrough,FreeBSD,pfSense]
image :
    path : /assets/img/sense/banner.png
---

- Sense is an Easy Level Machine running `pfSense` ( which is based on FreeBSD ) . we find a leftover notes file that leaks a username , log in with a default password , and then abuse a known pfSense command injection to get a root shell .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we start with the nmap scan

![](/assets/img/sense/20250615080945.png)

![](/assets/img/sense/20250615080956.png)

- the box is running a web server on `443` (https) and port `80` just redirects to it . opening the https page gives us a `pfSense` login panel . pfSense is a FreeBSD based firewall/router distribution .

![](/assets/img/sense/20250615090904.png)

- i don't have creds yet so i do a directory brute force , and importantly i add text extensions like `.txt` to the wordlist . this uncovers a couple of interesting files , a `changelog.txt` and a `system-users.txt` .

![](/assets/img/sense/20250615092057.png)

- the `system-users.txt` is basically a leftover support note . it mentions the company username and says the password is still the default pfSense password . putting that together gives us

```
rohit:pfsense
```

![](/assets/img/sense/20250615093041.png)

## <span style="color: DarkSalmon;"><b># Foothold</b></span>
-----

- i use `rohit:pfsense` on the login panel and i am into the pfSense admin dashboard . the dashboard also tells me the exact version , `2.1.3` .

![](/assets/img/sense/20250615093127.png)

![](/assets/img/sense/20250615093236.png)

![](/assets/img/sense/20250615093224.png)

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- pfSense `2.1.3` is vulnerable to an authenticated command injection in `status_rrd_graph_img.php` (`CVE-2014-4688`) . since the pfSense web stack runs as root , code execution here means we are instantly root , there is no separate privilege escalation step .

- i grab the public exploit , point it at the target with my `rohit:pfsense` creds and my listener details , and run it

![](/assets/img/sense/20250615093613.png)

![](/assets/img/sense/20250615093723.png)

- and i catch a reverse shell straight as `root` . both flags are on the box

```
8721327cc232073b40d27d9c17e7348b - user.txt
d08c32a5d4f8c8b10e76eb51a69f1a86 - root.txt
```

![](/assets/img/sense/20250615093752.png)

![](/assets/img/sense/20260213235550.png)

- and that's Sense done . the whole box comes down to brute forcing for that leftover `.txt` notes file , using the default pfSense creds , and a known command injection that lands you as root because pfSense runs everything as root .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
