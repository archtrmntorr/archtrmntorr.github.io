---
title: "TryHackMe b3dr0ck Walkthrough"
description: "TryHackMe Machine Walkthrough"
date: 2025-09-02 00:00:00 +0530
categories: [Walkthrough]
tags: [TryHackMe,b3dr0ck,Walkthrough,Linux]
image :
    path : /assets/img/b3dr0ck/banner.png
---

- b3dr0ck is a Flintstones themed Linux box on TryHackMe built heavily around TLS and client certificates . we recover a client certificate and private key from a custom service , use them for mutual TLS authentication against another service to grab a password hint , crack it to log in , and finish with a sudo certutil misconfiguration .

| Name       | b3dr0ck   |
| ---------- | --------- |
| Level      | Medium    |
| Technology | Linux     |
| Platform   | Tryhackme |

So let's start .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
---------
- the full nmap scan shows SSH , a web server that redirects to HTTPS on 4040 , a custom `pichat` service on 9009 and a TLS service on 54321 .

```bash
nmap -sC -sV -p- 10.10.128.177 --min-rate=1000
```

```
22/tcp    open  ssh
80/tcp    open  http          (redirects to https://.../4040)
4040/tcp  open  ssl/http      Welcome to ABC
9009/tcp  open  pichat
54321/tcp open  ssl/unknown
```

- the web page on 4040 is in character , Barney talking about databases and something that is "from the toilet and OVER 9000" . the real action is on port 9009 , which is a text service . connecting with netcat and asking it for a "certificate" and an "ssh key" hands them straight over .

```bash
nc 10.10.128.177 9009 -v
```

```
What are you looking for? certificate
-----BEGIN CERTIFICATE-----
<redacted client certificate>
-----END CERTIFICATE-----

What are you looking for? ssh key
-----BEGIN RSA PRIVATE KEY-----
<redacted private key>
-----END RSA PRIVATE KEY-----
```

## <span style="color: DarkSalmon;"><b># Foothold</b></span>
---------
- the private key is passphrase protected , and a little guessing in theme gives `YabbaDabbaDo!` . armed with the client certificate and key , the TLS service on 54321 is a mutual TLS endpoint , so i connected to it presenting barney's certificate .

```bash
openssl s_client -connect 10.10.128.177:54321 -cert new.cert -key id_rsa
```

- it recognised me as Barney Rubble and offered a login / password hint service . asking for a `hint` returned an md5 hash of barney's password .

```
Welcome: 'Barney Rubble' is authorized.
b3dr0ck> hint
Password hint: d1ad7c0a3805955a35eb260dab4180dd (user = 'Barney Rubble')
```

- cracking that md5 gave me a usable password , and i logged in over SSH as barney .

![](/assets/img/b3dr0ck/20241021150837.png)

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
---------
- checking sudo rights ( the box even insults you when you fail ) , barney can run `certutil` as root .

```
User barney may run the following commands on b3dr0ck:
    (ALL : ALL) /usr/bin/certutil
```

- `certutil` here can be pointed at files on the system , and since we run it as root it will happily read and reveal protected files for us , including the certificates and keys for the other user and ultimately the root flag .

![](/assets/img/b3dr0ck/20241021151220.png)

- following the same certificate recovery trick for the `fred` user ( `fredcertificatepem` ) gives his hint and password too , but the sudo certutil path is what gets us full control of the box .

- b3dr0ck is a genuinely creative room , it forces you to actually work with client certificates and mutual TLS rather than the usual web app , and wraps it in a fun theme .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, I’d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
