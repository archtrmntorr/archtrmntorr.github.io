---
title: "TryHackMe MD2PDF Walkthrough"
description: "TryHackMe Machine Walkthrough"
date: 2025-08-03 00:00:00 +0530
categories: [Walkthrough]
tags: [TryHackMe,MD2PDF,Walkthrough,Linux]
image :
    path : /assets/img/md2pdf/banner.png
---

- MD2PDF is a short Easy room on TryHackMe built around a markdown to PDF converter . the trick is a Server Side Request Forgery : the converter happily renders HTML , so we can make it fetch an admin page that is only reachable from localhost and leak the flag inside our generated PDF .

| Name       | MD2PDF    |
| ---------- | --------- |
| Level      | Easy      |
| Technology | Linux     |
| Platform   | Tryhackme |

So let's start .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
---------
- the nmap scan shows SSH on 22 , the MD2PDF web app on 80 , and the same app again on 5000 .

```bash
nmap -sC -sV -p- 10.10.0.24 --min-rate=1000
```

```
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 8.2p1 Ubuntu
80/tcp   open  http    MD2PDF
5000/tcp open  http    MD2PDF
```

- the app gives us a text area where we type markdown and click convert , and it hands back a PDF . the front end javascript shows it POSTs our markdown to a `/convert` endpoint and opens the resulting blob .

![](/assets/img/md2pdf/20241021135011.png)

```javascript
$("#convert").click(function () {
  const data = new FormData()
  data.append("md", editor.getValue())
  fetch("/convert", { method: "POST", body: data })
    .then((response) => response.blob())
    .then((data) => window.open(URL.createObjectURL(data)))
})
```

## <span style="color: DarkSalmon;"><b># Exploitation</b></span>
---------
- since the converter renders HTML as part of turning markdown into a PDF , it is a great candidate for SSRF . anything that makes the server side renderer fetch a URL for us is interesting . first i confirmed it would pull in remote resources .

![](/assets/img/md2pdf/20241021141311.png)

- the real target is the `/admin` page , which is not accessible directly from the outside . but the renderer runs on the server itself , so from its point of view `localhost` is fair game . i dropped an `<iframe>` pointing at the internal admin page into the markdown .

```html
<iframe src="http://localhost:5000/admin"></iframe>
```

![](/assets/img/md2pdf/20241021142026.png)

- when the server rendered my markdown to a PDF , it fetched that internal admin page for me and embedded its contents , flag and all , straight into the document . that is the whole room , a clean little demonstration of how an HTML / markdown renderer can be turned into an SSRF primitive to reach services that are only bound to localhost .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, I’d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
