<br />

### Description
**[GetBrowsers.ps1](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/GetBrowsers.ps1)** meterpreter post-exploitation module was developed in order to allow the attacker to list installed browsers settings sutch as: HomePage, Browsers Versions, Accepted Languages, Download Directorys, History, Bookmarks, Extentions, Start Page, Stored Credentials (Encrypted|PlainText), Clean browsers cached files, display browser process PID|Start-Time, etc.<br /><br />


**Remark**<br />
- GetBrowsers.ps1 can be executed **`Local`** or **`Remotely`** (user choice)<br />
- GetBrowsers.ps1 can be executed outside meterpreter C2 Framework Project.<br /> But it depends of two binary.exe files to fully work. **`Get-Help ./GetBrowsers.ps1 -full`** can be used to access the cmdlet Comment_Based_Help to list all dependencies (Mandatory|Optional), Parameters (arguments available) and mutch more.  <br />
- GetBrowsers.ps1 **[dependencies](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#getbrowsersps1-optional-dependencies)** (the two binarys.exe) requires to be uploaded to **`$env:TMP`** for GetBrowsers to use them.<br />
- ALL the Modules Used in this article does not require the Client to be executed with Admin Privs (**`UserLand`**)<br /><br />

**Article Quick Jump List**<br />
- [GetBrowsers.ps1 - Optional Dependencies](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#getbrowsersps1-optional-dependencies)<br />

---

<br />