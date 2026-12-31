---
title: "Hackthebox Help Walkthrough"
description: "Hackthebox Help Walkthrough"
date: 2026-12-28 22:48:14 +0530
categories: [Walkthrough]
tags: [hackthebox,Help,Walkthrough,Linux]
image :
    path : /assets/img/help/banner.png
---

- Help is a Linux Easy Level Machine . we pull credentials out of a GraphQL API running on Node , abuse a HelpDeskZ arbitrary file upload to get a shell , and then finish with a kernel exploit for root .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we start with the nmap scan

```
â”Œâ”€â”€(kaliã‰¿kali)-[~/Desktop/HTB/Help]
â””â”€$ nmap -sC -sV -p- 10.10.10.121 --min-rate=4000
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 7.2p2 Ubuntu
80/tcp   open  http    Apache httpd 2.4.18
3000/tcp open  http    Node.js Express framework
```

![](/assets/img/help/20250701121433.png)

![](/assets/img/help/20250701121441.png)

- port `80` hosts a HelpDeskZ installation (once i add `help.htb` to my hosts file) , and port `3000` is a Node.js Express app . the Express app is the more interesting one to start with .

## <span style="color: DarkSalmon;"><b># The GraphQL API</b></span>
-----

- hitting the Express app on `3000` just returns a small JSON message . the trick is that a cached `If-None-Match` header makes it reply `304 Not Modified` , so removing that header gives us the real response , which tells us it is an "Express js query language" , i.e. GraphQL .

![](/assets/img/help/20250701210015.png)

![](/assets/img/help/20250701210151.png)

![](/assets/img/help/20250701210439.png)

![](/assets/img/help/20250701210500.png)

- once i realise it is GraphQL i can introspect the schema and query the `user` type . that dumps the stored credentials .

![](/assets/img/help/20250702155836.png)

![](/assets/img/help/20250702160009.png)

![](/assets/img/help/20250702160041.png)

![](/assets/img/help/20250702160053.png)

![](/assets/img/help/20250702160103.png)

![](/assets/img/help/20250702160132.png)

```
helpme@helpme.com:godhelpmeplz
```

![](/assets/img/help/20250702160405.png)

![](/assets/img/help/20250702160418.png)

## <span style="color: DarkSalmon;"><b># Foothold â€” HelpDeskZ upload</b></span>
-----

- those credentials get me into the HelpDeskZ app on port `80` . HelpDeskZ `<= 1.0.2` has a well known unauthenticated arbitrary file upload vulnerability . when you submit a ticket with an attachment , the server renames the uploaded file to `md5(filename + time)` but still keeps the original extension logic weak , so a PHP file is stored and we can predict its name based on the upload timestamp .

![](/assets/img/help/20250702160607.png)

![](/assets/img/help/20250702160645.png)

- i use the public exploit script which uploads a PHP shell and then brute forces the `md5(time)` filename in `/support/uploads/tickets/` to find and trigger it .

```
â””â”€$ python exploit.py http://help.htb/support/uploads/tickets/ cmd.php
```

![](/assets/img/help/20250703102308.png)

- that lands me a shell as `www-data` , and from there i can read the user flag out of the home directory .

```
www-data@help:/$ cat /home/help/user.txt
```

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- this is an old Ubuntu 16.04 box running kernel `4.4.0` , which is vulnerable to the `CVE-2017-16995` eBPF local privilege escalation . i compile the exploit (`45010.c`) on the target , run it , and get a root shell .

```
www-data@help:/tmp$ gcc 45010.c -o exp
www-data@help:/tmp$ ./exp
# whoami
root
# cat /root/root.txt
```

- and that's Help rooted . the GraphQL enumeration is the standout part of this box , it is a great introduction to attacking GraphQL APIs , and the HelpDeskZ upload plus a classic kernel exploit round it out .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
