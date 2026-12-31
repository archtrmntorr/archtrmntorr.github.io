---
title: "TryHackMe Compiled Walkthrough"
description: "TryHackMe Machine Walkthrough"
date: 2025-07-14 00:00:00 +0530
categories: [Walkthrough]
tags: [TryHackMe,Compiled,Walkthrough,Linux]
image :
    path : /assets/img/compiled/banner.png
---

- Compiled is an Easy reverse engineering room on TryHackMe . we are handed a single binary that asks for a password , and our job is to pull it apart , understand the check logic , and feed it the exact input it wants . a nice little intro to static analysis with a decompiler .

| Name       | Compiled   |
| ---------- | ---------- |
| Level      | Easy       |
| Technology | Reversing  |
| Platform   | Tryhackme  |

So let's start .

## <span style="color: DarkSalmon;"><b># Enumeration</b></span>
---------
- the room gives us a binary to download . running it just asks for a password and exits , so we can not brute force our way through this , we need to look inside .

```bash
./Compiled-1688545393558.Compiled
Password: ^C
```

![](/assets/img/compiled/20241020081505.png)

- i loaded the binary into a decompiler to look at the `main` function and understand how the password check works .

![](/assets/img/compiled/20241020081837.png)

![](/assets/img/compiled/20241020081936.png)

## <span style="color: DarkSalmon;"><b># Analysis</b></span>
---------
- here is the decompiled `main` , and it tells us everything we need .

```c
undefined8 main(void)
{
  int iVar1;
  char local_28 [32];

  fwrite("Password: ",1,10,stdout);
  __isoc99_scanf("DoYouEven%sCTF",local_28);
  iVar1 = strcmp(local_28,"__dso_handle");
  if ((-1 < iVar1) && (iVar1 = strcmp(local_28,"__dso_handle"), iVar1 < 1)) {
    printf("Try again!");
    return 0;
  }
  iVar1 = strcmp(local_28,"_init");
  if (iVar1 == 0) {
    printf("Correct!");
  }
  else {
    printf("Try again!");
  }
  return 0;
}
```

- let's break down what is going on here :

- `scanf("DoYouEven%sCTF", local_28)` — our input is read with a format string of `DoYouEven%sCTF` , so the program expects the literal text `DoYouEven` , then grabs our actual string into `local_28` .
- it then does a first `strcmp` against `__dso_handle` . if the input equals `__dso_handle` it prints `Try again!` — so that string is a trap , it looks tempting but it is explicitly rejected .
- finally it compares our input against `_init` , and only if that matches does it print `Correct!` .

- so the password the binary actually wants in `local_28` is `_init` , and because of the `DoYouEven%s` format the full thing we type becomes `DoYouEven_init` .

## <span style="color: DarkSalmon;"><b># Solving</b></span>
---------
- armed with that , i just ran the binary again and fed it the crafted password .

```bash
./Compiled-1688545393558.Compiled
Password: DoYouEven_init
Correct!
```

- and that's Compiled solved . the whole room comes down to reading a single decompiled function carefully , spotting the decoy `__dso_handle` string and realising the scanf format prefix is baked into the expected answer .

## <span style="color: DarkSalmon;"><b># Final Thoughts</b></span>
--------
I hope this blog continues to be helpful in your learning journey!. If you find this blog helpful, I’d love to hear your thoughts ; my inbox is always open for feedback. Please excuse any typos, and feel free to point them out so I can correct them. Thanks for understanding and happy learning!. You can contact me on Linkedin and Twitter <br>
[linkdin](https://www.linkedin.com/in/hitesh-sharma-413862245/) <br>
[Twitter](https://x.com/Archtrmntor)<br>
