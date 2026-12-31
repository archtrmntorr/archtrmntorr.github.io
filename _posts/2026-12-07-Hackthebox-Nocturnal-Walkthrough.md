---
title: "Hackthebox Nocturnal Walkthrough"
description: "Hackthebox Nocturnal Walkthrough"
date: 2026-12-07 19:42:51 +0530
categories: [Walkthrough]
tags: [hackthebox,Nocturnal,Walkthrough,Linux]
image :
    path : /assets/img/nocturnal/banner.png
---

- Nocturnal is a Linux Easy Level Machine . we use an IDOR in a file sharing app to steal another user's temporary password , get command execution through the admin panel's backup feature , crack a database hash to move to a real user , and then exploit an authenticated ISPConfig RCE for root .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we start with the nmap scan

![](/assets/img/nocturnal/20250415142028.png)

![](/assets/img/nocturnal/20250415141138.png)

- ssh and http . the web app on `nocturnal.htb` lets you register an account and upload files , and then view them through `view.php?username=<user>&file=<file>` .

![](/assets/img/nocturnal/20250415141218.png)

![](/assets/img/nocturnal/20250415141229.png)

![](/assets/img/nocturnal/20250415144308.png)

![](/assets/img/nocturnal/20250415141306.png)

## <span style="color: DarkSalmon;"><b># Foothold â€” IDOR</b></span>
-----

- the `username` parameter in `view.php` is the weak point . it is an IDOR : by changing the username i can list and view files that belong to other users , not just my own .

```
http://nocturnal.htb/view.php?username=amanda&file=shell.php.pdf
```

![](/assets/img/nocturnal/20250415141511.png)

![](/assets/img/nocturnal/20250415141700.png)

![](/assets/img/nocturnal/20250415141816.png)

- enumerating usernames this way i find `admin` , `amanda` , `kash` and `tobias` . amanda has an uploaded document , and reading it reveals a temporary password set by the IT team .

![](/assets/img/nocturnal/20250415142052.png)

![](/assets/img/nocturnal/20250415142259.png)

![](/assets/img/nocturnal/20250415142430.png)

![](/assets/img/nocturnal/20250415142543.png)

![](/assets/img/nocturnal/20250415142602.png)

![](/assets/img/nocturnal/20250415142629.png)

```
Nocturnal has set the following temporary password for you: arHkG7HAI68X8s1J
```

- that password logs me in as `amanda` , and amanda has access to an admin panel .

![](/assets/img/nocturnal/20250415143401.png)

![](/assets/img/nocturnal/20250415143453.png)

![](/assets/img/nocturnal/20250415143533.png)

![](/assets/img/nocturnal/20250415143624.png)

![](/assets/img/nocturnal/20250415143840.png)

```
amanda:arHkG7HAI68X8s1J
```

![](/assets/img/nocturnal/20250415144233.png)

![](/assets/img/nocturnal/20250415144551.png)

## <span style="color: DarkSalmon;"><b># Command Injection to a shell</b></span>
-----

- the admin panel (`admin.php`) has a backup feature that bundles the site into a password protected zip . the problem is that the password you supply is passed straight into the shell command that builds the zip , with no sanitisation , so i can inject my own command .

![](/assets/img/nocturnal/20250415152451.png)

![](/assets/img/nocturnal/20250415152819.png)

![](/assets/img/nocturnal/20250415153316.png)

```
http://nocturnal.htb/backups/backup_2025-04-15.zip
```

- i inject a reverse shell into the password parameter and catch a shell as `www-data` .

![](/assets/img/nocturnal/20250415153633.png)

- with a shell i read the application's SQLite database , which holds the user password hashes .

```
../nocturnal_database/nocturnal_database.db
```

- i pull out the hashes and crack `tobias`'s MD5 , then SSH in as tobias to grab the user flag .

```
www-data@nocturnal:/$ sqlite3 nocturnal_database.db 'select * from users;'
...
â””â”€$ ssh tobias@nocturnal.htb
tobias@nocturnal:~$ cat user.txt
```

## <span style="color: DarkSalmon;"><b># Privilege Escalation â€” ISPConfig RCE</b></span>
-----

- enumerating as tobias , there is an ISPConfig instance bound to localhost on port `8080` . i forward it over SSH and log in with tobias's credentials . the version running is vulnerable to `CVE-2023-46818` , an authenticated PHP code injection in the language file editor .

```
â””â”€$ ssh -L 8080:127.0.0.1:8080 tobias@nocturnal.htb
```

- ISPConfig runs as root , so the code injection gives me a root shell directly . i run the public exploit against the forwarded port and read the final flag .

```
â””â”€$ python3 CVE-2023-46818.py http://127.0.0.1:8080/ admin <password>
ispconfig# id
uid=0(root) gid=0(root)
ispconfig# cat /root/root.txt
```

- and that's Nocturnal rooted . the IDOR to leak a password , the unsanitised backup command , and a real-world ISPConfig CVE make this a really well-rounded easy box .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
