<br />

### Description
This Wiki explains How To Display|Change meterpeter remote **'Client'** Working Directory.<br />
**Client** Remote Working directory its located in **`$env:tmp`** (IF the dropper.bat its executed), But meterpeter gives us access to one **'Interactive powershell console',** That means that all powershell commands executed in **`:meterpeter>`** prompt will be executed remotely sutch as: **`cd <DirName>`**<br /><br />

**Remark**<br />
- we can use **`cd`** Command or **`$env:`** (environment variables) to change the Client working dir ..<br />
- Client default working dir is: **`$env:tmp`** and meterpeter working dir depends of were its executed.<br />
- meterpeter.ps1 **must** be executed inside meterpeter directory because it depends of other scripts<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - How To Display|Change 'Client' Working Directory](https://github.com/r00t-3xp10it/meterpeter/wiki/How-To-Display%7CChange-'Client'-Working-Directory#how-to-displaychange-meterpeter-client-working-directory)<br />

---

<br />

#### How To Display|Change meterpeter 'Client' Working Directory
**`pwd`** or **`dir`** PowerShell Native Command(s) can help us to discover the **`Client`** working directory..
![dirs1](https://user-images.githubusercontent.com/23490060/75086920-d8f64c80-5531-11ea-9420-43f0ab947d0d.png)
Environment variables (or Absoluct Paths) can be used to change the **`Client`** remote working dir ..
![dirs2](https://user-images.githubusercontent.com/23490060/75086924-e01d5a80-5531-11ea-84a5-87fcc1aa6818.png)

- **[Quick Jump List](https://github.com/r00t-3xp10it/meterpeter/wiki/How-To-Display%7CChange-'Client'-Working-Directory#description)**<br />