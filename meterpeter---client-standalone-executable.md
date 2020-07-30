<br />

### Description
Project **[`meterpeter`](https://github.com/r00t-3xp10it/meterpeter)** comes equipped with **[`PS2EXE`](https://github.com/r00t-3xp10it/meterpeter/tree/master/PS2EXE)** (by Ingo Karstein | MScholtes) that allows the attacker to '**compile**' the Client.ps1 created by the meterpeter C2 into an standalone executable (.exe), But it will **not** try for any means to 'deliver' it.<br />That task must be manualy performed by the attacker.<br /><br />



### Why 'convert' the Client.ps1 to standalone executable?
From an pentesting perspective its hard to convice the target user to execute any kind of scripts [ .ps1 | .bat | .py | etc ] on there machines without sounding suspicious,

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