---
title: "Hackthebox Mirai Walkthrough"
description: "Hackthebox Mirai Walkthrough"
date: 2026-12-12 21:47:39 +0530
categories: [Walkthrough]
tags: [hackthebox,Mirai,Walkthrough,Linux]
image :
    path : /assets/img/mirai/banner.png
---

- Mirai is a Linux Easy Level Machine based on a `Raspberry Pi` running `Pi-hole` . the foothold is just the default Raspberry Pi credentials , and the twist is in the root flag which has been "deleted" and we have to recover it from a USB device .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we start with the nmap scan

```
â”Œâ”€â”€(kaliã‰¿kali)-[~/Desktop/HTB/Mirai]
â””â”€$ nmap -sC -sV -p- 10.10.10.48 --min-rate=1500
Nmap scan report for 10.10.10.48
Host is up (0.24s latency).
PORT      STATE SERVICE VERSION
22/tcp    open  ssh     OpenSSH 6.7p1 Debian 5+deb8u3 (protocol 2.0)
53/tcp    open  domain  dnsmasq 2.76
80/tcp    open  http    lighttpd 1.4.35
1824/tcp  open  upnp    Platinum UPnP 1.0.5.13
32400/tcp open  http    Plex Media Server httpd
32469/tcp open  upnp    Platinum UPnP 1.0.5.13
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

- a bunch of ports , `dnsmasq` on 53 , `lighttpd` on 80 , and `Plex` on 32400 . the combination of dnsmasq + lighttpd is a strong sign of `Pi-hole` , which runs on a Raspberry Pi . browsing the web root gives a 404 but the response header confirms it .

```
HTTP/1.1 404 Not Found
X-Pi-hole: A black hole for Internet advertisements.
Server: lighttpd/1.4.35
```

![](/assets/img/mirai/20250612111849.png)

- going to `/admin` gives us the Pi-hole admin dashboard . so this is definitely a Raspberry Pi device .

![](/assets/img/mirai/20250612111814.png)

## <span style="color: DarkSalmon;"><b># Foothold</b></span>
-----

- the big well known fact about Raspberry Pi is that the default login is `pi:raspberry` . since ssh is open , i just try those default credentials over ssh

```
ssh pi@10.10.10.48
# password : raspberry
```

![](/assets/img/mirai/20250612112355.png)

- and we are in as the `pi` user . the user flag is sitting right there in the home directory .

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- on a default Raspberry Pi the `pi` user can run everything as root through sudo , and here it is no different . `sudo -l` shows `(ALL : ALL) ALL` , so becoming root is just

```
pi@raspberrypi:~ $ sudo su
root@raspberrypi:~#
```

![](/assets/img/mirai/20250612114708.png)

![](/assets/img/mirai/20250612114721.png)

- but when i go to read `root.txt` , instead of the flag i get a message saying the original flag was lost because it was stored on a USB stick that someone removed .

![](/assets/img/mirai/20250612114734.png)

![](/assets/img/mirai/20250612114751.png)

- so the flag is "deleted" but not really gone . a deleted file still lives on the raw device until it's overwritten . i find the USB device mounted at `/media/usbstick` and look at the underlying block device `/dev/sdb` . reading the raw device with `strings` or `cat` recovers the leftover content of the deleted file .

```
root@raspberrypi:~# cat /dev/sdb
...
Damnit! Sorry man I accidentally deleted your files off the USB stick.
Do you know if there is any way to get them back?
-James
3d3e483143ff12ec505d026fa13e020b
```

![](/assets/img/mirai/20250612114834.png)

![](/assets/img/mirai/20250612114901.png)

![](/assets/img/mirai/20250612114932.png)

- and there is the root flag `3d3e483143ff12ec505d026fa13e020b` recovered straight from the raw device . Mirai is a fun box , default creds for the foothold and a little bit of digital forensics for the root flag .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
