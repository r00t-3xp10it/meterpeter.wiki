<br />

### Description
Project **[`meterpeter C2`](https://github.com/r00t-3xp10it/meterpeter)** comes equipped with **[`PS2EXE`](https://github.com/r00t-3xp10it/meterpeter/tree/master/PS2EXE)** (By: Ingo Karstein|MScholtes) that allows the attacker to '**compile**' the Client.ps1 created by the meterpeter C2 into an executable (.exe). But it will **not** try for any means to 'deliver' it. That task must be manually performed by the attacker. This WIKI also explains how to **auto-compile** the Client created by meterpeter C2 into one standalone executable, how to **manually** compile the Client.ps1, how to migrate from binary.exe process to a stable connection, etc ..<br /><br />



### Why 'convert' the Client.ps1 to standalone executable?
From the perspective of pentesting, it is difficult to convince the target user to execute any type of script [.ps1 | .bat .py | etc ]<br />
on your machines without looking suspicious, that's the reason why we tend to compile this kind of scripts to standalone executables. **[`PS2EXE`](https://github.com/r00t-3xp10it/meterpeter/tree/master/PS2EXE)** its not perfect .. Because it does not 'really compile' the powershell script, but ratter creates one **`C++`** program that's going to be 'compiled' with the help of **`.NET`** framework, Thats triggers all kind of issues working remotelly. 

<br /><br />

**Remark**<br />
- GetBrowsers.ps1 can be executed **`Local`** or **`Remotely`** (user choice)<br />
- GetBrowsers.ps1 can be executed outside meterpreter C2 Framework Project.<br /> But it depends of two binary.exe files to fully work. **`Get-Help ./GetBrowsers.ps1 -full`** can be used to access the cmdlet Comment_Based_Help to list all dependencies (Mandatory|Optional), Parameters (arguments available) and mutch more.  <br />
- GetBrowsers.ps1 **[dependencies](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#getbrowsersps1-optional-dependencies)** (the two binarys.exe) requires to be uploaded to **`$env:TMP`** for GetBrowsers to use them.<br />
- ALL the Modules Used in this article does not require the Client to be executed with Admin Privs (**`UserLand`**)<br /><br />

**Article Quick Jump List**<br />
- [GetBrowsers.ps1 - Optional Dependencies](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#getbrowsersps1-optional-dependencies)<br />

---

<br />