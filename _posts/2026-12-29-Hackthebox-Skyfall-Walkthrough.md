---
title: "Hackthebox Skyfall Walkthrough"
description: "Hackthebox Skyfall Walkthrough"
date: 2026-12-29 20:17:36 +0530
categories: [Walkthrough]
tags: [hackthebox,Skyfall,Walkthrough,Linux]
image :
    path : /assets/img/skyfall/banner.png
---

- Skyfall is a Linux Hard Level Machine and a really nice chain . we bypass a 403 to leak a hidden MinIO endpoint , abuse `CVE-2023-28432` to dump its root credentials , pull a HashiCorp Vault token out of a backup , use Vault's SSH one-time-password engine to log in , and finally abuse a `sudo` vault-unseal tool whose debug log leaks the Vault master token for root .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
-----

- First we save the box to our hosts file as `skyfall.htb` and run the nmap scan .

```
â””â”€$ nmap -sC -sV -p- 10.10.11.254 --min-rate=1000
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu
80/tcp open  http    nginx 1.18.0 (Ubuntu)
|_http-title: Skyfall - Introducing Sky Storage!
```

![](/assets/img/skyfall/20240527110526.png)

![](/assets/img/skyfall/20240527110615.png)

- the main site is "Sky Storage" . on hard and insane boxes the interesting target is usually a subdomain , and sure enough there is one referenced in the home page source . i add it to my hosts file and browse to it , it has a login page .

![](/assets/img/skyfall/20240527110738.png)

![](/assets/img/skyfall/20240527111152.png)

- on the contact / about pages i find three users .

![](/assets/img/skyfall/20240527111417.png)

```
jbond@skyfall.htb      askyy@skyfall.htb      btanner@skyfall.htb
```

![](/assets/img/skyfall/20240527111818.png)

![](/assets/img/skyfall/20240527112019.png)

## <span style="color: DarkSalmon;"><b># Foothold â€” 403 bypass to MinIO</b></span>
-----

- after trying some common things i notice we can log in as `guest:guest` , just like the site hints . i fire up Burp to look at the traffic , set my scope , and explore the authenticated app . there is a Files upload feature and a bunch of "beta" features we can't reach yet .

![](/assets/img/skyfall/20240527112400.png)

![](/assets/img/skyfall/20240527112557.png)

![](/assets/img/skyfall/20240527113149.png)

![](/assets/img/skyfall/20240527113439.png)

![](/assets/img/skyfall/20240527113555.png)

![](/assets/img/skyfall/20240527113910.png)

![](/assets/img/skyfall/20240527115245.png)

- visiting `/metrics` returns a `403 Forbidden` , which is always worth poking at with 403 bypass tricks (`%2e` , newline injection , etc.) . using a 403 bypass i get the endpoint to respond , and it leaks another subdomain , the MinIO backend .

![](/assets/img/skyfall/20240527125010.png)

```
http://prd23-s3-backend.skyfall.htb/minio/v2/metrics/cluster
```

- that MinIO version is vulnerable to `CVE-2023-28432` , an information disclosure that dumps the environment variables , including the MinIO root credentials .

![](/assets/img/skyfall/20240527125517.png)

![](/assets/img/skyfall/20240527133602.png)

```
python3 poc.py prd23-s3-backend.skyfall.htb --raw 
...
"MINIO_ROOT_USER": "5GrE1B2YGGyZzNHZaIww",
"MINIO_ROOT_PASSWORD": "GkpjkmiVmpFuL2d3oRx0",
```

## <span style="color: DarkSalmon;"><b># Getting a user â€” Vault SSH OTP</b></span>
-----

- i grab the MinIO client `mc` , add the backend as an alias with those credentials , and connect .

```
./mc alias set kminio http://prd23-s3-backend.skyfall.htb 5GrE1B2YGGyZzNHZaIww GkpjkmiVmpFuL2d3oRx0
```

![](/assets/img/skyfall/20240527140602.png)

- listing the buckets there are some `.tar.gz` backups , so i download all the versions i can see and review them . one of them contains a `.bashrc` that exports a HashiCorp Vault address and token .

![](/assets/img/skyfall/20240527163521.png)

![](/assets/img/skyfall/20240527163616.png)

![](/assets/img/skyfall/20240527163730.png)

```
export VAULT_API_ADDR="http://prd23-vault-internal.skyfall.htb"
export VAULT_TOKEN="hvs.CAESIJ...<redacted vault token>..."
```

- Vault's SSH secrets engine can generate a one-time password to log into a host . i download the `vault` client , set the environment variables , log in with the token , check my capabilities , and request an OTP for the `askyy` account . that OTP logs me in over SSH and gives me the user flag .

![](/assets/img/skyfall/20240527164441.png)

![](/assets/img/skyfall/20240527165013.png)

![](/assets/img/skyfall/20240527165137.png)

## <span style="color: DarkSalmon;"><b># Privilege Escalation â€” vault-unseal debug log</b></span>
-----

- as `askyy` i check `sudo -l` and find i can run `/root/vault/vault-unseal` as root .

![](/assets/img/skyfall/20240527165344.png)

```
askyy@skyfall:~$ sudo /root/vault/vault-unseal -c /etc/vault-unseal.yaml -vd
[+] Reading: /etc/vault-unseal.yaml
[+] Found Vault node: http://prd23-vault-internal.skyfall.htb
[+] Vault sealed: false
```

- reading the tool's help , it supports a debug log file . that is the key , because the debug log writes out the full config , and the config contains the Vault **master token** . i run it with debug logging and read the log .

```
askyy@skyfall:~$ cat debug.log 
2024/27/05 Master token found in config: hvs.<redacted vault master token>
```

- with the master token i have full control of Vault . i set my environment to use it , log in , and read the secrets that let me authenticate as root (the root SSH OTP / credentials) .

![](/assets/img/skyfall/20240527170025.png)

![](/assets/img/skyfall/20240527170137.png)

![](/assets/img/skyfall/20240527170225.png)

- and we are root , grabbing the final flag . Skyfall is a brilliant box for learning cloud-ish tooling , the MinIO disclosure , and how a seemingly harmless debug flag on a privileged tool can hand you the keys to everything .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, Iâ€™d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
