<br />

### Description
This Module allows attackers to **`Lock Target WorkStation`** and request for a **`valid UserAccount password`** to UnLock it. While in background it **`stores`** the credentials captured to a logfile (remote) under **`$env:tmp`** folder for later review, only then it will UnLock target WorkStation ..<br />  **[url] [enigma0x3 - phishing for credentials](http://enigma0x3.net/2015/01/21/phishing-for-credentials-if-you-want-it-just-ask)**<br /><br />


**Remark**<br />
- **`NewPhish.ps1`** It keeps checking valid credentials againt the DC unless the **`process its stoped`**<br />
- **`CredsPhish.ps1`** will run (loop) when exec in a machine that does not have **`LogOn password set`**<br />
- ALL the Modules Used in this article does not require the Client to be executed with Admin Privs<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Phish for Credentials](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#phish-for-credentials)
- [meterpeter - Read remote logfile](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#read-remote-logfile)

---

<br />

### Phish for Credentials

1º - Sellect meterpeter **'`PostExploit`'** Module
![1](https://user-images.githubusercontent.com/23490060/82624209-e6c37880-9bd9-11ea-9469-b5bd619cb1de.png)

2º - Sellect meterpeter **'`CredPhi`'** Module
![2](https://user-images.githubusercontent.com/23490060/82614616-2a10ed80-9bc0-11ea-941e-95f8ec6e53bb.png)

3º - Sellect meterpeter **'`OldBox`'** OR **`NewBox`** Module<br />
![fg](https://user-images.githubusercontent.com/23490060/83397267-41887b80-a3f5-11ea-9f4b-d83269da8e1e.png)

<br />

This Module allow attacker to Lock Target WorkStation and request for a valid UserAccount password to UnLock it, While in background it stores the credentials captured to a logfile (remote) under **`$env:tmp`** folder for later review, only then it will UnLock target WorkStation ..<br /><br />
**[Old Credentials MsgBox (windows <7)](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/CredsPhish.ps1) - PostExploit -> CredPhi -> OldBox**<br />
![4](https://user-images.githubusercontent.com/23490060/82614682-588ec880-9bc0-11ea-9139-bca59cff8227.png)
**[New Credentials MsgBox (windows >7)](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/NewPhish.ps1) - PostExploit -> CredPhi -> NewBox**<br />
![new](https://user-images.githubusercontent.com/23490060/83390638-1f3d3080-a3ea-11ea-936b-57a334625470.png)

- **Remark:**<br />
  - The meterpeter (Server) remains **`frozen`** While a valid credential its not enter remotely **(???)**.<br />
  - The credentials enter will be validated (or not) against the **`DomainControler`** or **`LocalMachine`**.<br />
  - **[CredsPhish.ps1](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/CredsPhish.ps1)** will run in infinite loop when executed in a machine that does not have<br />
the logon password set by default. (its set to run 1000000000 times before exit execution).<br /><br />
![count](https://user-images.githubusercontent.com/23490060/82690667-89b8d880-9c54-11ea-9bb3-261968bcbb91.png)
  - **[NewPhish.ps1](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/NewPhish.ps1)** It keeps checking credentials (loop) againts the DC unless the process its stoped<br />

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#description)**<br />
---

<br />

### Read remote logfile

1º - Sellect meterpeter **'`ReadLog`'** Module<br />
![5](https://user-images.githubusercontent.com/23490060/82624233-f04ce080-9bd9-11ea-8e60-d41023ee9c7f.png)

- **Remark:**<br />
  - meterpeter will try to delete all **`related`** Scripts/Files left behind after **`ReadLog`** execution.<br />

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#description)**<br />
---
