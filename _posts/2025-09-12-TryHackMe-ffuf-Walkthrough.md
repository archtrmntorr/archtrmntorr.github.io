---
title: "TryHackMe ffuf Walkthrough"
description: "TryHackMe Machine Walkthrough"
date: 2025-09-12 00:00:00 +0530
categories: [Walkthrough]
tags: [TryHackMe,ffuf,Walkthrough,Web]
image :
    path : /assets/img/ffuf/banner.png
---

- ffuf is a learning room on TryHackMe that teaches one of the most useful tools in web hacking . ffuf stands for "Fuzz Faster U Fool" , and it is used for directory and file discovery , parameter fuzzing , virtual host enumeration and even brute forcing login forms . this is a short write up of the key commands i used to work through the room .

| Name       | ffuf      |
| ---------- | --------- |
| Level      | Easy      |
| Technology | Web       |
| Platform   | Tryhackme |

So let's start .

## <span style="color: DarkSalmon;"><b># The Basics</b></span>
---------
- the two options you always use are `-u` for the URL and `-w` for the wordlist . the keyword `FUZZ` tells ffuf where to inject each wordlist entry .

```bash
ffuf -u http://10.10.117.90/FUZZ -w /usr/share/wordlists/SecLists/Discovery/Web-Content/big.txt
```

- you can also rename the keyword by appending `:KEYWORD` to the wordlist , which is handy when fuzzing multiple positions .

```bash
ffuf -u http://10.10.117.90/NORAJ -w /usr/share/wordlists/SecLists/Discovery/Web-Content/big.txt:NORAJ
```

## <span style="color: DarkSalmon;"><b># Finding Pages and Directories</b></span>
---------
- you can fuzz for files with specific extensions using `-e` , which is great for hunting `.php` , `.txt` , `.bak` and similar .

```bash
ffuf -u http://10.10.117.90/FUZZ -w .../raft-medium-words-lowercase.txt -e .php,.txt
```

- or fuzz the extension itself against a known file name .

```bash
ffuf -u http://10.10.117.90/indexFUZZ -w .../web-extensions.txt
```

## <span style="color: DarkSalmon;"><b># Using Filters and Matchers</b></span>
---------
- the real power of ffuf is in cutting out the noise . `-fc` filters out status codes ( for example hiding every 403 ) , while `-mc` matches only the codes you care about .

```bash
ffuf -u http://10.10.117.90/FUZZ -w .../raft-medium-files-lowercase.txt -fc 403
ffuf -u http://10.10.117.90/FUZZ -w .../raft-medium-files-lowercase.txt -mc 200
```

- you can also filter by response size with `-fs` ( for example `-fs 0` to drop empty responses ) , and use a regex filter `-fr` to drop the false positives from dotfiles without hiding real 403s .

```bash
ffuf -u http://10.10.117.90/FUZZ -w .../raft-medium-files-lowercase.txt -fr '/\..*'
```

## <span style="color: DarkSalmon;"><b># Fuzzing Parameters and Logins</b></span>
---------
- because `FUZZ` can go anywhere , you can discover GET parameters , and even pipe in a generated wordlist of values with `-w -` .

```bash
ffuf -u 'http://10.10.175.181/?FUZZ=1' -c -w .../burp-parameter-names.txt -fw 39
seq 0 255 | ffuf -u 'http://10.10.175.181/?id=FUZZ' -c -w - -fw 33
```

- ffuf also works as a login brute forcer by fuzzing a POST body , filtering on the failed login response size .

```bash
ffuf -u http://10.10.175.181/login/ -c -w .../hak5.txt -X POST -d 'uname=Dummy&passwd=FUZZ&submit=Submit' -fs 1435 -H 'Content-Type: application/x-www-form-urlencoded'
```

## <span style="color: DarkSalmon;"><b># vHosts, Proxies and Output</b></span>
---------
- for virtual host and subdomain discovery you fuzz the `Host` header and filter empty responses .

```bash
ffuf -u http://mydomain.com -c -w .../subdomains-top1million-5000.txt -H 'Host: FUZZ.mydomain.com' -fs 0
```

- you can route all ( or only matched ) traffic through Burp with `-x` / `-replay-proxy` , ignore wordlist comments with `-ic` , and save a clean report with `-of` .

```bash
ffuf -u http://10.10.175.181/FUZZ -c -w .../common.txt -replay-proxy http://127.0.0.1:8080
ffuf -u http://10.10.117.90/FUZZ -w .../big.txt -of md -o ffuf.md
```

- and that covers the ffuf room . it is one of those tools that pays back the time you spend learning its filters many times over , because clean fuzzing output is the difference between finding the hidden endpoint and drowning in 403s .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, I’d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
