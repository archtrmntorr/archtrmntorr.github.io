---
title: "Hackthebox Grandpa Walkthrough"
description: "Hackthebox Grandpa Walkthrough"
date: 2026-12-09 20:31:12 +0530
categories: [Walkthrough]
tags: [hackthebox,Grandpa,Walkthrough,Windows]
image :
    path : /assets/img/grandpa/banner.png
---

- Grandpa is a Windows Easy Level Machine. It's one of those old boxes running `IIS 6.0` which is vulnerable to the classic `CVE-2017-7269` WebDAV buffer overflow, and after getting a shell as a low priv service account we just use a local exploit to get `SYSTEM`.

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we start with the nmap scan

```
â”Œâ”€â”€(kaliã‰¿kali)-[~/Desktop/HTB/Grandpa]
â””â”€$ nmap -sC -sV -p- 10.10.10.14 --min-rate=1500     
Starting Nmap 7.95 ( https://nmap.org ) at 2025-06-10 06:10 EDT
Nmap scan report for 10.10.10.14
Host is up (0.27s latency).
Not shown: 65534 filtered tcp ports (no-response)
PORT   STATE SERVICE VERSION
80/tcp open  http    Microsoft IIS httpd 6.0
|_http-server-header: Microsoft-IIS/6.0
| http-webdav-scan: 
|   Allowed Methods: OPTIONS, TRACE, GET, HEAD, COPY, PROPFIND, SEARCH, LOCK, UNLOCK
|   Server Type: Microsoft-IIS/6.0
|_http-title: Under Construction
| http-methods: 
|_  Potentially risky methods: TRACE COPY PROPFIND SEARCH LOCK UNLOCK DELETE PUT MOVE MKCOL PROPPATCH
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

![](/assets/img/grandpa/20250610132057.png)

- so only one port open here, port 80 running `Microsoft IIS httpd 6.0`. two things instantly catch my eye , the version `IIS 6.0` which is super old , and the `WebDAV` methods enabled like `PROPFIND` , `COPY` , `MOVE` , `PUT` etc .

![](/assets/img/grandpa/20250610132206.png)

- let's look at the web page on port 80

![](/assets/img/grandpa/20250610154104.png)

- nothing here just a default `Under Construction` IIS page , no functionality at all . so the whole thing is gonna be about that `IIS 6.0` version .

## <span style="color: DarkSalmon;"><b># Exploitation</b></span>
-----

- a quick google search for `IIS 6.0 exploit` instantly points to `CVE-2017-7269` , the `ScStoragePathFromUrl` WebDAV buffer overflow . metasploit already has a module for it so let me just fire up `msfconsole` and search for it .

![](/assets/img/grandpa/20250610154406.png)

- here it is `exploit/windows/iis/iis_webdav_scstoragepathfromurl` . i select the module and set the required options ( just the `rhosts` and my `lhost` as `tun0` ) .

![](/assets/img/grandpa/20250610154416.png)

![](/assets/img/grandpa/20250610154805.png)

- then i run the `exploit` and i get a meterpreter session back

![](/assets/img/grandpa/20250610154815.png)

- but the shell i got is running as `NT AUTHORITY\NETWORK SERVICE` which is a low privileged service account , and the process it landed in is a bit unstable ( `rundll32.exe` ) so it can die any second . so first thing i do is migrate into a more stable process , i list the processes and migrate into `davcdata.exe` .

![](/assets/img/grandpa/20250610162215.png)

- now my session is stable . let's go for the privilege escalation .

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- as i am `NETWORK SERVICE` i run the `local_exploit_suggester` to see which local exploits this old windows box is vulnerable to .

![](/assets/img/grandpa/20250610162244.png)

![](/assets/img/grandpa/20250610162254.png)

- it spits out a bunch of them , this is Windows Server 2003 so basically every old kernel exploit works . i go with `exploit/windows/local/ms14_070_tcpip_ioctl` , set the session and my `lhost`/`lport` and run it .

![](/assets/img/grandpa/20250610162313.png)

- and boom , `Exploitation successful!` and a new meterpreter session as `NT AUTHORITY\SYSTEM` . we own the box now .

- let's grab both flags , `user.txt` from Harry's desktop and `root.txt` from the Administrator's desktop .

![](/assets/img/grandpa/20250610162325.png)

```
C:\Documents and Settings\Harry\Desktop>type user.txt
bdff5ec67c3cff017f2bedc146a5d869

C:\Documents and Settings\Administrator\Desktop>type root.txt
9359e905a2c35f861f6a57cecf28bb7b
```

![](/assets/img/grandpa/20250610162335.png)

- and that's Grandpa done . a really simple old box , the whole thing is recognising that `IIS 6.0` is vulnerable to the WebDAV overflow , and then any ms kernel exploit gets you SYSTEM because the OS is ancient . Grandpa and Grandma are basically the same box , just the exploit entry point differs .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
