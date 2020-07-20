<br />

### Description
**[GetBrowsers.ps1](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/GetBrowsers.ps1)** meterpreter post-exploitation module was developed in order to allow the attacker to list installed browsers settings sutch as: HomePage, Browsers Versions, Accepted Languages, Download Directorys, History, Bookmarks, Extentions, Start Page, Stored Credentials, etc ..<br /><br />


**Remark**<br />
- **[GetBrowsers.ps1](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/GetBrowsers.ps1)** can be used **`Local`** or **`Remotely`**<br />
- **[GetBrowsers.ps1](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/GetBrowsers.ps1)** can be used outside meterpreter C2 Framework Project.<br /> But it depends of two binary.exe files to fully work. **`Get-Help ./GetBrowsers.ps1 -full`** can be used to access the cmdlet Comment_Based_Help to list all dependencies (Mandatory|Optional), Parameters (arguments available) and mutch more.  <br />
- ALL the Modules Used in this article does not require the Client to be executed with Admin Privs<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Phish for Credentials](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#phish-for-credentials)

---

<br />

### Phish for Credentials

1º - Sellect meterpeter **'`PostExploit`'** Module
![1](https://user-images.githubusercontent.com/23490060/82624209-e6c37880-9bd9-11ea-9469-b5bd619cb1de.png)

2º - Sellect meterpeter **'`browser`'** Module
![fg](https://user-images.githubusercontent.com/23490060/83397267-41887b80-a3f5-11ea-9f4b-d83269da8e1e.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#description)**<br />
---

<br />

### Read remote logfile

1º - Sellect meterpeter **'`ReadLog`'** Module<br />
![5](https://user-images.githubusercontent.com/23490060/82624233-f04ce080-9bd9-11ea-8e60-d41023ee9c7f.png)


- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#description)**<br />
---
