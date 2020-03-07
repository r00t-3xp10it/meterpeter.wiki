<br />

### Description
This Module allows attackers to **'`capture remote keystrokes`'** beeing online (connected to Client)<br />
or offline (disconnected from Client) because this keylogger will work on **'`ram`'** until reboot or if is **'`child proccess`'** (PSv2) its stoped (using meterpeter to stop keylogger). The keylogger will record<br />all keystrokes into remote-host **'`$env:tmp\KBlogger.txt`'** folder for later review ..<br /><br />

**Remark**<br />
- For keylogger perfect working its necessary to execute Client in **'`$env:tmp`'** Remote-Host folder<br />
- IF the Client its executed with administrator privs, then **'`PS -v2`'** will be used to trigger exec.<br />
- This keylogger will **'not'** send the LogFile to any **'online services'** because its for demos only<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Install remote keylogger](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-Builtin-keylogger#install-remote-keylogger)
- [meterpeter - Start remote keylogger](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-Builtin-keylogger#Start-remote-keylogger)
- [meterpeter - Read keylogger logfile](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-Builtin-keylogger#read-keylogger-logfile)
- [meterpeter - Stop keylogger proccesses](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-Builtin-keylogger#stop-keylogger-proccesses)

---

<br />

### Install remote keylogger

1º - Sellect meterpeter **'`keylogger`'** Module
![key1](https://user-images.githubusercontent.com/23490060/75616716-b0cba680-5b4c-11ea-8851-3caac30ada48.png)

2º - Sellect meterpeter **'`Install`'** Module<br />
This Module will **'`Upload keylooger.ps1`'** from **'`meterpeter\mimiRatz`'** Local Folder to target machine **'`$env:tmp`'** trusted location, with the intent of evading Windows Defender Exploit Guard, It also Builds in **'`$env:tmp`'** the script **'`KB4524147.vbs`'** thats going to silent execute keylooger.ps1 in background.
![key2](https://user-images.githubusercontent.com/23490060/75616738-1750c480-5b4d-11ea-9cf0-63b38507e850.png)

**Remark**<br />
- Its **'recomended'** to exec the **'`Client`'** as Admin to trigger **'`amsistream bypass`'** (if available).<br />
- AmsiStream Bypass its written inside **'`$env:tmp\KB4524147.vbs`'** if Available on target machine.<br />

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-Builtin-keylogger#description)**<br />
---

<br />

### Start remote keylogger

1º - Sellect meterpeter **'`keylogger`'** Module
![key1](https://user-images.githubusercontent.com/23490060/75616716-b0cba680-5b4c-11ea-8851-3caac30ada48.png)

2º - Sellect meterpeter **'`StartK`'** Module<br />
This Module will execute Remote-Host **'`$env:tmp\KB4524147.vbs`'** thats going to silent execute our keylogger in background child proccess (PSv2 if available) to start recording remote keystrokes.
![key3](https://user-images.githubusercontent.com/23490060/75617115-91d01300-5b52-11ea-87b7-432bd1489cd0.png)

- **[Remark About Windows Defender AmsiStream M$ suspicious](https://github.com/r00t-3xp10it/meterpeter#remark-about-windows-defender)**<br />
- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-Builtin-keylogger#description)**<br />
---

<br />

### Read keylogger logfile

1º - Sellect meterpeter **'`keylogger`'** Module
![key1](https://user-images.githubusercontent.com/23490060/75616716-b0cba680-5b4c-11ea-8851-3caac30ada48.png)

2º - Sellect meterpeter **'`ReadLog`'** Module<br />
This Module will Read the contents of Remote-Host **'`$env:tmp\KBLogger.txt`'** (keystrokes).
![key4](https://user-images.githubusercontent.com/23490060/75617118-9a284e00-5b52-11ea-9681-37788e26b788.png)

**Remark**<br />
- If keylogger its **'stoped'** or we **'lose the connection'** the logfile still remains and it can be review in any point in time (another day, another week, another month).
- If the contents of remote **'`$env:tmp`'** folder are deleted, keylogger will build a new LogFile with **'recent'** captures (while working).

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-Builtin-keylogger#description)**<br />
---

<br />

### Stop keylogger proccesses

1º - Sellect meterpeter **'`keylogger`'** Module
![key1](https://user-images.githubusercontent.com/23490060/75616716-b0cba680-5b4c-11ea-8851-3caac30ada48.png)

2º - Sellect meterpeter **'`StopKp`'** Module<br />
This Module will Restart **'ALL'** PowerShell Processes (and child) of Remote-Host (**'`Stoping keylogger and Client processes`'**). But it will **not** delete the keylogger logfile for obvious reasons ...
![key5](https://user-images.githubusercontent.com/23490060/75617120-a3191f80-5b52-11ea-9c73-0937bcd1e2b5.png)

**Remark**<br />
- This Module will **'not'** Delete from Remote-Host the follow files: **'`$env:tmp\keylooger.ps1`'**,**'`$env:tmp\KBlogger.txt`'**,**'`$env:tmp\KB4524147.vbs`'** keylogger related scripts .. so.. If we want to be paranoic (clean tracks) we need to manualy delete them..
- The Client **'`$env:tmp working dir`'** its not an inocent choise, its to prevent things from becaming 'very persistence' because system cleaners tend to clean this locations.
- Recent Windows Defender update flags **'stopkp'** attempt to stop powershell process as malicious code.

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-Builtin-keylogger#description)**<br />
---