---
title: "Hackthebox Valentine Walkthrough"
description: "Hackthebox Valentine Walkthrough"
date: 2026-12-18 20:55:29 +0530
categories: [Walkthrough]
tags: [hackthebox,Valentine,Walkthrough,Linux]
image :
    path : /assets/img/valentine/banner.png
---

- Valentine is a Linux Easy Level Machine built around the famous `Heartbleed` vulnerability (`CVE-2014-0160`) . we leak memory over TLS to recover a password , use it to decrypt an SSH key we find on the web server , and then get root through a leftover `tmux` session running as root .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we start with the nmap scan

```
â”Œâ”€â”€(kaliã‰¿kali)-[~]
â””â”€$ nmap -sC -sV -p- 10.10.10.79 --min-rate=2000
PORT    STATE SERVICE  VERSION
22/tcp  open  ssh      OpenSSH 5.9p1 Debian 5ubuntu1.10
80/tcp  open  http     Apache httpd 2.2.22 ((Ubuntu))
443/tcp open  ssl/http Apache httpd 2.2.22 ((Ubuntu))
| ssl-cert: Subject: commonName=valentine.htb
```

![](/assets/img/valentine/20250620104307.png)

![](/assets/img/valentine/20250620104317.png)

- ssh , http and https . the SSL certificate on 443 already looks old (2018) which is a hint towards an outdated OpenSSL . i do some directory brute forcing and find a `/dev/` directory with a listing .

![](/assets/img/valentine/20250620120505.png)

![](/assets/img/valentine/20250620115655.png)

- inside `/dev/` there are two interesting files , `hype_key` and `notes.txt` . the `hype_key` is a long hex blob which , when decoded from hex , turns out to be an encrypted RSA private key .

![](/assets/img/valentine/20250620120927.png)

![](/assets/img/valentine/20250620120936.png)

![](/assets/img/valentine/20250620120958.png)

![](/assets/img/valentine/20250620121018.png)

- so we have an encrypted SSH key but we still need the passphrase to use it .

```
-----BEGIN RSA PRIVATE KEY-----
Proc-Type: 4,ENCRYPTED
DEK-Info: AES-128-CBC,AEB88C140F69BF2074788DE24AE48D46
...
-----END RSA PRIVATE KEY-----
```

## <span style="color: DarkSalmon;"><b># Exploitation â€” Heartbleed</b></span>
-----

- i run a vuln scan on the SSL service and it confirms the box is vulnerable to `Heartbleed` , `CCS Injection` and `POODLE` . Heartbleed is the one we want , it lets us read chunks of server memory .

![](/assets/img/valentine/20250620122622.png)

![](/assets/img/valentine/20250620122246.png)

![](/assets/img/valentine/20250620122303.png)

![](/assets/img/valentine/20250620122316.png)

- i use a Heartbleed exploit to dump memory from the https service a few times , and in one of the leaked chunks there is a base64 string . decoding it gives the passphrase for the key .

![](/assets/img/valentine/20250621072317.png)

![](/assets/img/valentine/20250621073925.png)

![](/assets/img/valentine/20250621073844.png)

![](/assets/img/valentine/20250621073909.png)

![](/assets/img/valentine/20250621073949.png)

![](/assets/img/valentine/20250621074007.png)

![](/assets/img/valentine/20250621074021.png)

![](/assets/img/valentine/20250621074050.png)

![](/assets/img/valentine/20250621074113.png)

```
echo "aGVhcnRibGVlZGJlbGlldmV0aGVoeXBlCg==" | base64 -d                        
heartbleedbelievethehype
```

## <span style="color: DarkSalmon;"><b># Foothold</b></span>
-----

- now i decrypt the RSA key with that passphrase and use it to SSH in as the user `hype`

```
openssl rsa -in id_rsa -out decrypted_key 
# passphrase : heartbleedbelievethehype
chmod 600 decrypted_key
ssh -i decrypted_key hype@10.10.10.79
```

![](/assets/img/valentine/20250621074409.png)

![](/assets/img/valentine/20250621074420.png)

- on a modern kali the old key type can be refused , so i add `-oPubkeyAcceptedAlgorithms=+ssh-rsa` to the ssh command and i am in as `hype` . the user flag is in the home directory .

![](/assets/img/valentine/20250621074609.png)

```
hype@Valentine:~$ cat user.txt 
7a2508d32dc430974a566ad66bd91a62
```

## <span style="color: DarkSalmon;"><b># Privilege Escalation</b></span>
-----

- i run linpeas and the kernel is a very old `3.2.0-23` , which is vulnerable to `DirtyCOW` , so that is one valid path to root . but the cleaner intended way is a leftover `tmux` session .

![](/assets/img/valentine/20250621074856.png)

- there is a root owned `tmux` socket sitting at `/.devs/dev_sess` , and a process running `tmux -S /.devs/dev_sess` as root . since hype can access that socket , i just attach to the existing root session

```
tmux -S /.devs/dev_sess
```

![](/assets/img/valentine/20250621075447.png)

![](/assets/img/valentine/20250621075507.png)

![](/assets/img/valentine/20250621075709.png)

- and i am dropped straight into a root shell . grab the root flag

```
root@Valentine:~# cat root.txt 
cfd10d2c2afea63b5906beffae6263cf
```

- and that's Valentine owned . a classic box for learning Heartbleed , and a nice reminder to always look for stray `tmux`/`screen` sockets owned by root .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
