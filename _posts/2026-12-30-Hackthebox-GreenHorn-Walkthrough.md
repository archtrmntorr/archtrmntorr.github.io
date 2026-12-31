---
title: "Hackthebox GreenHorn Walkthrough"
description: "Hackthebox GreenHorn Walkthrough"
date: 2026-12-30 21:52:09 +0530
categories: [Walkthrough]
tags: [hackthebox,GreenHorn,Walkthrough,Linux]
image :
    path : /assets/img/greenhorn/banner.png
---

- GreenHorn is a Linux Easy Level Machine . we find the site's source code sitting in a public Gitea repository , crack the leaked admin hash , use a Pluck CMS RCE for a foothold , and then recover a root password that was "hidden" behind pixelation in a PDF .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we start with the nmap scan

```
â””â”€$ nmap -sC -sV -p- 10.10.11.25 --min-rate=1000
PORT     STATE SERVICE VERSION
22/tcp   open  ssh
80/tcp   open  http
3000/tcp open  ppp     (Gitea)
```

![](/assets/img/greenhorn/20240729140818.png)

- port `80` is a website running Pluck CMS (`greenhorn.htb`) and port `3000` is a Gitea instance . the website loads pages through a `?file=` parameter , and i can see two users referenced , "Mr. Green" and `admin` . there is also a Pluck login at `/login.php` .

```
http://greenhorn.htb/?file=welcome-to-greenhorn
```

![](/assets/img/greenhorn/20240729141041.png)

![](/assets/img/greenhorn/20240729141146.png)

![](/assets/img/greenhorn/20240729141225.png)

## <span style="color: DarkSalmon;"><b># Foothold</b></span>
-----

- the Gitea on port `3000` is the key . it hosts a public repository for the GreenHorn site , and if you dig through the source code there is the Pluck admin password hash stored in the config .

![](/assets/img/greenhorn/20240729141913.png)

![](/assets/img/greenhorn/20240729142013.png)

![](/assets/img/greenhorn/20240729142134.png)

```php
<?php
$ww = 'd5443aef1b64544f3685bf112f6c405218c573c7279a831b1fe9612e3a4d770486743c5580556c0d838b51749de15530f87fb793afdcc689b6b39024d7790163';
?>
```

- that is a SHA-512 hash . i throw it at hashcat (mode 1700) with rockyou and it cracks almost instantly to `iloveyou1` .

![](/assets/img/greenhorn/20240729165010.png)

![](/assets/img/greenhorn/20240729165030.png)

- i log into the Pluck admin panel with that password . Pluck `4.7.18` has an authenticated RCE where you can install a "module" as a zip file , so i zip up a PHP shell as a module , install it , and browse to it to get a reverse shell as `www-data` .

![](/assets/img/greenhorn/20240729165535.png)

![](/assets/img/greenhorn/20240729165807.png)

![](/assets/img/greenhorn/20240729165842.png)

![](/assets/img/greenhorn/20240729165904.png)

![](/assets/img/greenhorn/20240729170035.png)

```
$ rlwrap nc -nvlp 1234
```

![](/assets/img/greenhorn/20240729170121.png)

![](/assets/img/greenhorn/20240729170153.png)

![](/assets/img/greenhorn/20240729172224.png)

- that same password `iloveyou1` was reused for the system user `junior` , so i SSH in as junior and grab the user flag .

```
â””â”€$ ssh junior@10.10.11.25
junior@greenhorn:~$ cat user.txt
```

## <span style="color: DarkSalmon;"><b># Privilege Escalation â€” depixelation</b></span>
-----

- in junior's home directory there is a PDF , `Using OpenVAS.pdf` . opening it , there is a root password in it , but it has been "censored" with pixelation . the thing is , pixelation is reversible , because it is a deterministic blur of the original pixels .

- i extract the pixelated image from the PDF (pdfimages / pdftoppm) and then use the `Depix` tool against it . Depix matches the pixelated blocks against a De Bruijn sequence render to reconstruct the original characters , and out comes the root password .

```
â””â”€$ python3 depix.py -p pixelated.png -s searchimages/debruijn.png -o output.png
```

- with the recovered password i simply `su` to root and read the final flag .

```
junior@greenhorn:~$ su root
root@greenhorn:~# cat /root/root.txt
```

- and that's GreenHorn owned . leaking source (and secrets) through a public Gitea repo is very realistic , and the depixelation step is a genuinely cool party trick , never trust pixelation to hide text .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
