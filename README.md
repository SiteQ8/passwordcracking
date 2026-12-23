# <img src="about/mark.svg" width="36" height="36" alt="" align="center"> Password Cracking

<!-- film -->
![Ten seconds of the notes at work: seven words are tried on a login in the lab and the seventh gets in, then a lock is added and even the right word is refused](about/flow.gif)

Hydra commands for ten services in your lab, and what stops the guessing on each.

**[How it works](https://github.3li.info/passwordcracking/)** | [بالعربية](#بالعربية)
<!-- /film -->

Notes on `hydra`, a program that takes names and passwords from a list and tries them on a login until one is let in. They hold thirteen commands for ten kinds of service: SNMP, FTP, SSH, POP3, SMTP, a page behind a browser login, Remote Desktop, SMB, a WordPress form and LDAP.

They are for learning, and for systems you own or have written permission to test. Testing a system without permission is a crime in Kuwait and across the Gulf, whatever the intention.

## What is in it

| File | What it holds | How it is used |
|---|---|---|
| [Hydra](Hydra) | Thirteen commands, each with a few words on what it tries | Open it, copy a line, and put the address of your own test machine in place of `$ip` |

Hydra and the lists of names and passwords are not in this repository. Five of the lines name a list that comes with Kali in `/usr/share/wordlists`, either `rockyou.txt`, which has to be unpacked first, or `nmap.lst`.

`USERNAME`, in three of the lines, stands for an account on your test machine.

## What stops it

On your own servers, three things stop this kind of guessing: a delay or a lock after a few failures, a second factor, and keys instead of passwords for SSH.

<!-- about -->
## In my textbook

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="280" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

Chapter 6 of my textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/), goes through the ten services where passwords get guessed. Chapter 20 has the exercise: guess on a server of your own with the lock off, then on, and compare what the log shows.

Password Cracking is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. [My other tools](https://github.3li.info/)

<br clear="both">

<div dir="rtl">

## بالعربية

<!-- film-ar -->
أوامر Hydra لعشر خدمات في مختبرك، وما يوقف التخمين على كل منها.

**[شرحها](https://github.3li.info/passwordcracking/ar/)**
<!-- /film-ar -->

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="280" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

يمر الفصل الثاني من كتابي [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/) على الخدمات العشر التي تخمن فيها كلمات المرور، وفي الفصل السادس تمرين على خادم تملكه، تخمن فيه والقفل معطل ثم تخمن وهو يعمل، وتقارن ما يظهر في السجل.

&rlm;Password Cracking من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت، و[هذه بقية أدواتي](https://github.3li.info/ar/).

<br clear="both">

</div>
<!-- /about -->

## License

MIT, see [LICENSE](LICENSE).
