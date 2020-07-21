<br />

### Description
**[GetBrowsers.ps1](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/GetBrowsers.ps1)** meterpreter post-exploitation module was developed in order to allow the attacker to list installed browsers settings sutch as: HomePage, Browsers Versions, Accepted Languages, Download Directorys, History, Bookmarks, Extentions, Start Page, Stored Credentials (Encrypted|PlainText), Clean browsers cached files, display browser process PID|Start-Time, etc.<br /><br />


**Remark**<br />
- GetBrowsers.ps1 can be executed **`Local`** or **`Remotely`** (user choice)<br />
- GetBrowsers.ps1 can be executed outside meterpreter C2 Framework Project.<br /> But it depends of two binary.exe files to fully work. **`Get-Help ./GetBrowsers.ps1 -full`** can be used to access the cmdlet Comment_Based_Help to list all dependencies (Mandatory|Optional), Parameters (arguments available) and mutch more.  <br />
- GetBrowsers.ps1 **[dependencies](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#getbrowsersps1-optional-dependencies)** (the two binarys.exe) requires to be uploaded to **`$env:TMP`** for GetBrowsers to use them.<br />
- ALL the Modules Used in this article does not require the Client to be executed with Admin Privs (**`UserLand`**)<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - GetBrowsers under meterpeter](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#getbrowsers-under-meterpeter-c2)<br />
- [meterpeter - GetBrowsers Fast Recon](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#fast-recon-browsers-versions-and-interfaces)<br />
- [meterpeter - Enumerate IE|MsEdge Settings](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#enumerate-iemsedge-settings)<br />
- [meterpeter - Enumerate Firefox Settings](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#enumerate-firefox-settings)<br />
- [meterpeter - Enumerate Chrome Settings](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#enumerate-chrome-settings)<br />
- [meterpeter - Enumerate ALL Browsers Addons](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#enumerate-all-browsers-addons)<br />
- [meterpeter - Leak ALL Browsers Credentials](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#leak-all-browsers-credentials)<br />
- [meterpeter - Other Modules Available](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#other-modules-available)<br />
- [GetBrowsers.ps1 - Optional Dependencies](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#getbrowsersps1-optional-dependencies)<br />

---

<br />

### GetBrowsers under meterpeter C2

1º - Sellect meterpeter **'`PostExploit`'** Module
![1](https://user-images.githubusercontent.com/23490060/87965934-6e334800-cab4-11ea-930a-f54553800524.png)

2º - Sellect meterpeter **'`browser`'** Module<br />
This Module will upload **`GetBrowsers.ps1`** and **`mozlz4-win32.exe`** to remote system (**`$env:TMP`**).
![2](https://user-images.githubusercontent.com/23490060/87965963-7b503700-cab4-11ea-8f46-83c9f85bd0e0.png)

3º - Access GetBrowsers.ps1 cmdlet Comment_Based_Help
![3](https://user-images.githubusercontent.com/23490060/87966001-899e5300-cab4-11ea-8a29-0f8543455bf3.png)
![5](https://user-images.githubusercontent.com/23490060/87966834-c1f26100-cab5-11ea-9aa9-0477f7de7ce8.png)
![6](https://user-images.githubusercontent.com/23490060/87967114-447b2080-cab6-11ea-8af9-a093261feec5.png)

4º - List ALL GetBrowsers.ps1 cmdlet Parameters available (arguments)
![4](https://user-images.githubusercontent.com/23490060/87966024-94f17e80-cab4-11ea-91db-b1583e0ed8cd.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#description)**<br />
---


<br />

### Fast Recon (browsers, versions and interfaces)

1º - ./GetBrowsers.ps1 -RECON<br />
![7](https://user-images.githubusercontent.com/23490060/87968610-9ae95e80-cab8-11ea-9b47-1d5a024c5fbb.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#description)**<br />
---

<br />

### Enumerate IE|MsEdge Settings

1º - ./GetBrowsers.ps1 -IE<br />
![8](https://user-images.githubusercontent.com/23490060/87978809-f15e9900-cac8-11ea-9492-55d1c4c0979d.png)
![9](https://user-images.githubusercontent.com/23490060/87978900-20750a80-cac9-11ea-8719-eba103b39d22.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#description)**<br />
---

<br />

### Enumerate Firefox Settings

1º - ./GetBrowsers.ps1 -FIREFOX<br />
![10](https://user-images.githubusercontent.com/23490060/87979184-924d5400-cac9-11ea-84a5-101a0d52eed9.png)
![11](https://user-images.githubusercontent.com/23490060/87979273-b1e47c80-cac9-11ea-8ae8-5110adfc7d06.png)
![12](https://user-images.githubusercontent.com/23490060/87979501-10a9f600-caca-11ea-8c7e-7ed264fb24b8.png)
![13](https://user-images.githubusercontent.com/23490060/87979718-65e60780-caca-11ea-856c-6fce0595721d.png)


- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#description)**<br />
---

<br />

### Enumerate Chrome Settings

1º - ./GetBrowsers.ps1 -CHROME<br />
![14](https://user-images.githubusercontent.com/23490060/87979944-c117fa00-caca-11ea-884d-4ea8c6d29347.png)
![15](https://user-images.githubusercontent.com/23490060/87980133-fd4b5a80-caca-11ea-88f2-069e6e0dfec0.png)
![16](https://user-images.githubusercontent.com/23490060/87980205-1d7b1980-cacb-11ea-9b19-f14c722911b5.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#description)**<br />
---

<br />

### Enumerate ALL Browsers Addons

1º - ./GetBrowsers.ps1 -ADDONS<br />
![17](https://user-images.githubusercontent.com/23490060/87980887-33d5a500-cacc-11ea-866f-c9412d830369.png)
![18](https://user-images.githubusercontent.com/23490060/87980933-4ea81980-cacc-11ea-9888-1f70571945f0.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#description)**<br />
---

<br />

### Leak ALL Browsers Credentials

1º - ./GetBrowsers.ps1 -CREDS<br />
![19](https://user-images.githubusercontent.com/23490060/87981347-076e5880-cacd-11ea-93b4-8b929c599d2b.png)
![20](https://user-images.githubusercontent.com/23490060/87981417-22d96380-cacd-11ea-8b8f-991ff21d683d.png)<br /><br />

In order to Leak Plaintext credentials **[DarkRCovery.exe](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/DarkRCovery.exe)** (by 0xyg3n) must be uploaded to target **`$env:TMP`** Local|Remote folder ..<br /> meterpeter will **NOT** auto-upload the binary, but **`:meterpeter>`** Prompt can be used to upload the required binary.
![non](https://user-images.githubusercontent.com/23490060/88004687-6fd62d80-caff-11ea-857a-e1c1ebe71c1e.png)<br /><br />

**Remark:** Use **`:meterpeter> pwd`** to check **Client** working directory (client working directory is were the upload ends)..<br />
```
:meterpeter> upload
 - Upload Local File: mimiRatz\DarkRCovery.exe
:meterpeter> ./GetBrowsers.ps1 -CREDS

OR => if we wish to store the logfile <=
:meterpeter> ./GetBrowsers.ps1 -CREDS $env:USERPROFILE\Desktop
```

<br /><br />
![21](https://user-images.githubusercontent.com/23490060/87981578-60d68780-cacd-11ea-9a9d-c71309ea879e.png)
![22](https://user-images.githubusercontent.com/23490060/87981744-a09d6f00-cacd-11ea-96cb-801ff3d5a1f2.png)
![23](https://user-images.githubusercontent.com/23490060/87981871-d8a4b200-cacd-11ea-9211-d92af8d3edbe.png)


- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#description)**<br />
---

### Other Modules Available

1º - ./GetBrowsers.ps1 -IE $env:USERPROFILE\Desktop<br />
**Remark:** This function will store the logfile on target sellected directory (write privileges required on output directory) 
![24](https://user-images.githubusercontent.com/23490060/87985226-240d8f00-cad3-11ea-948c-175ed5d6a77e.png)

2º - ./GetBrowsers.ps1 -SCAN 135,137,445<br />
![25](https://user-images.githubusercontent.com/23490060/87985486-9c745000-cad3-11ea-880e-5f7bec360b4c.png)

**If none value its inputed after the -SCAN parameter, then the most commonly hacked ports will be scanned**
![26](https://user-images.githubusercontent.com/23490060/87985853-33410c80-cad4-11ea-9e0f-42822f1469f3.png)

3º - ./GetBrowsers.ps1 -CLEAN<br />
This Function will delete all temporary browser files (IE|MsEdge|Firefox|Chrome) to clean our tracks.
![27](https://user-images.githubusercontent.com/23490060/87986509-1c4eea00-cad5-11ea-9b5b-506cc675cf3f.png)
![28](https://user-images.githubusercontent.com/23490060/87986593-3c7ea900-cad5-11ea-9320-87187f4157be.png)


- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#description)**<br />
---

<br />

### GetBrowsers.ps1 Optional Dependencies

**[mozlz4-win32.exe](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/mozlz4-win32.exe)** => Used to convert firefox bookmarks files from: .jsonlz4 To: .json<br />
**[DarkRCovery.exe](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/DarkRCovery.exe)** => Used to decrypt firefox|chrome browser stored credentials to plain text<br />

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Enumerate-Browsers-Settings-(IE%7CFirefox%7CChrome)#description)**<br />
---