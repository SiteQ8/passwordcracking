<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="about/logo-dark.svg">
    <img src="about/logo.svg" height="84" alt="Password Cracking">
  </picture>
</p>
<!-- /logo -->

# Password Cracking

Notes on `hydra`, a program that takes names and passwords from a list and tries them on a login until one is let in. They hold thirteen commands for ten kinds of service: SNMP, FTP, SSH, POP3, SMTP, a page behind a browser login, Remote Desktop, SMB, a WordPress form and LDAP.

They are for learning, and for systems you own or have written permission to test. Testing a system without permission is a crime in Kuwait and across the Gulf, whatever the intention.

## What is in it

| File | What it holds | How it is used |
|---|---|---|
| [Hydra](Hydra) | Thirteen commands, each with a few words on what it tries | Open it, copy a line, and put the address of your own test machine in place of `$ip` |

Hydra and the lists of names and passwords are not in this repository. The `rockyou.txt` list that three of the lines name comes with Kali.

Three lines are not complete. The SSH line on port 22 has no user name after `-l`, and the POP3 and SMTP lines name a list at `/usr/share/wordlistsnmap.lst`, a path that has lost a slash after `wordlists`.

## What stops it

On your own servers, three things stop this kind of guessing: a delay or a lock after a few failures, a second factor, and keys instead of passwords for SSH.

<!-- about -->
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

Password Cracking is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). When one of these services stops taking a password alone, that is written next to its line, and the example in the book is brought up to date. It adds:

- Ten services where passwords get guessed, from SSH to Remote Desktop (chapter 6, Identity, Access and National Digital Identity)
- An exercise on a server of your own: guess a password with account lockout off, then on, and compare what the log shows (chapter 20, Offensive Security and Assurance)

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

&rlm;Password Cracking ورقة ملاحظات عن Hydra، وهو برنامج يجرب كلمات المرور واحدة بعد أخرى على خدمة تطلب الدخول، وفيها 13 أمرا لعشر خدمات.

أعدها [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

حين تتوقف خدمة من هذه الخدمات عن قبول كلمة المرور وحدها يكتب ذلك عند أمرها، ثم يحدث مثالها في الكتاب.

- الخدمات العشر التي يجرب عليها تخمين كلمات المرور، من SSH إلى سطح المكتب البعيد (الفصل 2، التهديدات والمهاجمون)
- تمرين على خادم تملكه، تخمن فيه كلمة المرور قبل تفعيل قفل الحساب ثم بعده، وتقارن ما يظهر في السجل (الفصل 6، الهوية والمصادقة وإدارة الصلاحيات)

<br clear="both">

</div>
<!-- /about -->

## License

MIT, see [LICENSE](LICENSE).
