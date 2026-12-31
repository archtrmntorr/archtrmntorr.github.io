---
title: "Hackthebox Curling Walkthrough"
description: "Hackthebox Curling Walkthrough"
date: 2026-12-25 22:21:55 +0530
categories: [Walkthrough]
tags: [hackthebox,Curling,Walkthrough,Linux]
image :
    path : /assets/img/curling/banner.png
---

- Curling is a Linux Easy Level Machine running Joomla . we find a hidden secret file that leaks the admin password , use the Joomla admin panel to get code execution , unpack a nested password backup to become a user , and then abuse a root cron job that runs `curl` to read the root flag .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we start with the nmap scan

```
â”Œâ”€â”€(kaliã‰¿kali)-[~/Desktop/HTB/Curling]
â””â”€$ nmap -sC -sV -p- 10.10.10.150 --min-rate=4000
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 7.6p1 Ubuntu
80/tcp open  http    Apache httpd 2.4.29 ((Ubuntu))
|   /administrator/manifests/files/joomla.xml: Joomla version 3.8.8
```

![](/assets/img/curling/20250629181747.png)

![](/assets/img/curling/20250629204016.png)

- the site is a Joomla 3.8.8 blog . looking at the page source there is an html comment pointing to a file called `secret.txt` . the contents of `secret.txt` are base64 , and decoding it gives a password .

![](/assets/img/curling/20250629205529.png)

![](/assets/img/curling/20250629205537.png)

![](/assets/img/curling/20250629210829.png)

![](/assets/img/curling/20250629211354.png)

```
Curling2018!
```

- the posts are authored by "Floris" , so i try `Floris:Curling2018!` on the Joomla administrator panel and i am in .

## <span style="color: DarkSalmon;"><b># Foothold</b></span>
-----

- with Joomla admin access , the easiest way to code execution is to edit a template file and drop PHP into it . i go to Templates , pick one , and add a small web shell to `error.php` .

![](/assets/img/curling/20250629210929.png)

![](/assets/img/curling/20250629211245.png)

![](/assets/img/curling/20250629211315.png)

![](/assets/img/curling/20250629211624.png)

![](/assets/img/curling/20250629211724.png)

- i hit the modified template page to trigger my reverse shell and upgrade the tty .

```
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

![](/assets/img/curling/20250629212211.png)

![](/assets/img/curling/20250629212204.png)

- now as `www-data` i hunt for credentials . in floris's home directory there is a `password_backup` file . it turns out to be a hex dump that , once converted , is a bzip2 inside a gzip inside another compression layer . peeling those layers off gives floris's password .

![](/assets/img/curling/20250629213315.png)

![](/assets/img/curling/20250629213402.png)

```
5d<wdCbdZu)|hChXll
```

- i `su` to floris (or SSH in) and grab the user flag .

![](/assets/img/curling/20250629213614.png)

```
floris@curling:~$ cat user.txt
7668eed74d4adefbd21025fe669074c8
```

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- in floris's home there is an `admin-area` folder with two files , `input` and `report` . the `input` file holds a url , and the `report` file keeps getting refreshed with the contents of whatever that url returns , which means a root process is running `curl` against it on a schedule .

```
floris@curling:~/admin-area$ cat input 
url = "http://127.0.0.1"
```

- since the curl is running as root , i can point it at a local file with the `file://` scheme and it will happily read root-owned files for me . i change the url to the root flag .

![](/assets/img/curling/20250629214015.png)

![](/assets/img/curling/20250629214050.png)

```
floris@curling:~/admin-area$ cat input 
url = "file:///root/root.txt"
floris@curling:~/admin-area$ cat report 
11eec033ab16457781ee141d38dc10f1
```

- and the next time the cron runs , the report file contains the root flag . from here you could just as easily read `/root/.ssh/` keys or write an SSH key to get a full root shell . Curling is a great lesson in chasing hidden files and in how a root `curl` can be turned into an arbitrary file read .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
