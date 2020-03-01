<br />

### Description
This Module allows attackers to Remote Search in **'`Text|LogFiles`'** for password strings (**pass, passwd, password**) starting in User Input Directory recursive (sub-directorys are also scanned for creds.<br />[url] [Credential Dumping  - Mitre ATT&CK T1044](https://attack.mitre.org/techniques/T1003/)<br /><br />


**Remark**<br />
- The Module Used in this article requires the Client to be executed with Administrator Privs<br />
- This article its written using **'[new windows terminal](https://github.com/microsoft/terminal)'**, Skip **'`step 1`'** if your not planning to use it.<br />
- Instructions how to Install meterpeter under new terminal can be review **[here](https://github.com/r00t-3xp10it/meterpeter/wiki#new-windows-terminal-m-personalization-optional)**<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Config new terminal windows to use meterpeter](https://github.com/r00t-3xp10it/meterpeter/wiki/Search-for-Remote-passwords-in-Text%7CLogFiles-Recursive#config-new-terminal-windows-to-use-meterpeter-step-1)
- [meterpeter - Search for password strings in text|logfiles](https://github.com/r00t-3xp10it/meterpeter/wiki/Search-for-Remote-passwords-in-Text%7CLogFiles-Recursive#search-for-password-strings-in-textlogfiles)

---

<br />

### Config new terminal windows to use meterpeter (**'`step 1`'**)

1º - Press **'`Settings`'** in new terminal console
![sd](https://user-images.githubusercontent.com/23490060/75634924-c94dc680-5c09-11ea-97ac-90f01a2a4d1b.png)

2º - add the follow line to your **'`profiles.json`'** file
![shortcut](https://user-images.githubusercontent.com/23490060/75634872-593f4080-5c09-11ea-8809-4627e5cc399b.png)

- Instructions how to Install meterpeter under new terminal can be review **[here](https://github.com/r00t-3xp10it/meterpeter/wiki#new-windows-terminal-m-personalization-optional)**
- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Search-for-Remote-passwords-in-Text%7CLogFiles-Recursive#description)**<br />
---

<br />

### Search for password strings in text|logfiles

1º - Sellect meterpeter **'`PostExploit`'** Module
![two](https://user-images.githubusercontent.com/23490060/75202956-c879e800-5764-11ea-9e03-c635d56dc821.png)

2º - Sellect meterpeter **'`DumpSAM`'** Module<br />


- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Search-for-Remote-passwords-in-Text%7CLogFiles-Recursive#description)**<br />
---