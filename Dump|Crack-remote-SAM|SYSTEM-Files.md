<br />

### Description
This Module allows attackers to Dump Remote-Host **'`SAM|SYSTEM`'** registry entrys to a text file ($env:tmp\sam | $env:tmp\system) to be then manualy downloaded (using meterpeter download module) and Cracked using **'`samdump2`'** and **'`John the Ripper`'** kali native applications.<br />[url] [Credential Dumping  - Mitre ATT&CK T1044](https://attack.mitre.org/techniques/T1003/)<br /><br />


**Remark**<br />
- The Module Used in this article requires the Client to be executed with Administrator Privs<br />
- Instructions how to Install **'meterpeter'** under new windows terminal can be review **[`<here>`](https://github.com/r00t-3xp10it/meterpeter/wiki#new-windows-terminal-m-personalization-optional)**<br /><br />


**Article Quick Jump List**<br />
- [meterpeter - Dump SAM|SYSTEM reg Files](https://github.com/r00t-3xp10it/meterpeter/wiki/Dump%7CCrack-remote-SAM%7CSYSTEM-Files#dump-samsystem-reg-files)
- [meterpeter - Download SAM|SYSTEM backup files](https://github.com/r00t-3xp10it/meterpeter/wiki/Dump%7CCrack-remote-SAM%7CSYSTEM-Files#download-samsystem-backup-files)
- [meterpeter - Crack hashes using samdump2 and John the Ripper](https://github.com/r00t-3xp10it/meterpeter/wiki/Dump%7CCrack-remote-SAM%7CSYSTEM-Files#crack-hashes-using-samdump2-and-john-the-ripper-linux-distros)

---

<br />

### Dump SAM|SYSTEM reg Files

1º - Sellect meterpeter **'`PostExploit`'** Module
![post1](https://user-images.githubusercontent.com/23490060/75635172-ca7ff300-5c0b-11ea-938e-c62b989d5fce.png)

2º - Sellect meterpeter **'`DumpSAM`'** Module<br />
This Module will Retrieve target machine regedit **'sam'** and **'system'** keys into **'`$env:tmp`'** dir.
![work1](https://user-images.githubusercontent.com/23490060/75636806-cbb81c80-5c19-11ea-9628-1db714f08772.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Dump%7CCrack-remote-SAM%7CSYSTEM-Files#description)**<br />
---

<br />

### Download SAM|SYSTEM backup files

1º - Use meterpeter **'`Download`'** module to download **'sam'** file to meterpeter working dir.<br />
![work2](https://user-images.githubusercontent.com/23490060/75636876-78929980-5c1a-11ea-81f8-22c42440eb45.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Dump%7CCrack-remote-SAM%7CSYSTEM-Files#description)**<br />
---

<br />

### Crack hashes using samdump2 and John the Ripper (**'`Linux Distros`'**)

- **[Use this article to crack sam and system reg backup files downloaded from remote-host](https://computersecuritystudent.com/SECURITY_TOOLS/PASSWORD_CRACKING/lesson2/index.html)**<br />

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Dump%7CCrack-remote-SAM%7CSYSTEM-Files#description)**<br />
---
