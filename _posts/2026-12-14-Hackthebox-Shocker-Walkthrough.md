---
title: "Hackthebox Shocker Walkthrough"
description: "Hackthebox Shocker Walkthrough"
date: 2026-12-14 22:33:21 +0530
categories: [Walkthrough]
tags: [hackthebox,Shocker,Walkthrough,Linux]
image :
    path : /assets/img/shocker/banner.png
---

- Shocker is a Linux Easy Level Machine and the name is a huge hint . it's based on the famous `Shellshock` vulnerability (`CVE-2014-6271`) in a CGI script , and after getting a shell we find a `sudo` misconfiguration on `perl` that gives us root instantly .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we start with the nmap scan

```
â”Œâ”€â”€(kaliã‰¿kali)-[~/Desktop]
â””â”€$ nmap -sC -sV -p- 10.10.10.56 --min-rate=2500
Nmap scan report for 10.10.10.56
Host is up (0.25s latency).
PORT     STATE SERVICE VERSION
80/tcp   open  http    Apache httpd 2.4.18 ((Ubuntu))
|_http-title: Site doesn't have a title (text/html).
2222/tcp open  ssh     OpenSSH 7.2p2 Ubuntu 4ubuntu2.2 (Ubuntu Linux; protocol 2.0)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

![](/assets/img/shocker/20250615071916.png)

- so we have apache on port `80` and ssh on a non standard port `2222` . let's look at the web page

![](/assets/img/shocker/20250615071934.png)

![](/assets/img/shocker/20250615072136.png)

- just a `Don't Bug Me!` image and nothing else . no functionality , no links . so i go for directory brute forcing . a normal brute forcing on the root doesn't give much , but the box name is `Shocker` so the obvious thing to check is the `/cgi-bin` directory because that is where CGI scripts live and that is what Shellshock abuses .

```
â”Œâ”€â”€(kaliã‰¿kali)-[~/Desktop/HTB/Shocker]
â””â”€$ feroxbuster --url http://10.10.10.56/cgi-bin -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x .cgi,.pl,.sh -t 60
```

![](/assets/img/shocker/20250615074538.png)

![](/assets/img/shocker/20250615074709.png)

- i add the extensions `.sh` , `.cgi` , `.pl` to the brute force and it finds `user.sh` inside `/cgi-bin` . when i request it , it just returns the output of the `uptime` command , which confirms it's a shell script being executed server side through CGI .

![](/assets/img/shocker/20250615074729.png)

## <span style="color: DarkSalmon;"><b># Exploitation</b></span>
-----

- a CGI script executed by bash is the textbook condition for `Shellshock` (`CVE-2014-6271`) . the idea is that bash mishandles a specially crafted environment variable , so if we send our payload inside a header like `User-Agent` , the part after the function definition gets executed as a command on the server .

- i use the metasploit module `exploit/multi/http/apache_mod_cgi_bash_env_exec` , set the `TARGETURI` to `/cgi-bin/user.sh` , set `rhosts` and my `lhost` , and run it .

![](/assets/img/shocker/20250615080402.png)

![](/assets/img/shocker/20250615080425.png)

![](/assets/img/shocker/20250615080443.png)

![](/assets/img/shocker/20250615080457.png)

- and i get a meterpreter session back as the user `shelly` .

![](/assets/img/shocker/20250615080511.png)

![](/assets/img/shocker/20250615080528.png)

![](/assets/img/shocker/20250615080539.png)

- i drop into a shell , upgrade it with python , and grab the user flag from shelly's home directory .

![](/assets/img/shocker/20250615080558.png)

![](/assets/img/shocker/20250615080636.png)

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- first thing i always check after getting a shell is `sudo -l` , and here it pays off immediately

```
shelly@Shocker:~$ sudo -l 
User shelly may run the following commands on Shocker:
    (root) NOPASSWD: /usr/bin/perl
```

- shelly can run `perl` as root without a password . that is an instant win , i just spawn a shell through perl

```
shelly@Shocker:~$ sudo perl -e 'exec "/bin/sh";'
# whoami
root
# cat /root/root.txt
0abb65445ec7815a2f469bcb3d0ffbd9
```

- and we are root . Shocker is a great box to understand Shellshock and why `sudo -l` should always be your first move after landing a shell .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
