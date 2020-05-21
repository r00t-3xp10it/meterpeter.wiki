<br />

### Description
This Module allows attackers to<br />  **[url] [Fileless UAC Bypass in Windows Store Binary](https://www.activecyber.us/activelabs/windows-uac-bypass)**<br /><br />


**Remark**<br />
- **'`C:\Windows\System32\WSReset.exe`'** binary its only available in Windows **'`8|8.1|10`'** versions.<br />
- Privilege Escalation Module Changes the **'Client'** working directory to **'`$env:windir\system32`'**<br />
- Its Recommended to **'`Delete`'** the priv escal **'`registry keys`'** after reciving the connection.<br />
- ALL the Modules Used in this article does not require the Client to be executed with Admin Privs<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Phish for Credentials](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#phish-for-credentials)
- [meterpeter - Read remote logfile](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#read-remote-logfile)
)

---

<br />

### Phish for Credentials

1º - Sellect meterpeter **'`PostExploit`'** Module
![1](https://user-images.githubusercontent.com/23490060/82614571-14032d00-9bc0-11ea-8ccc-033f08f92028.png)

2º - Sellect meterpeter **'`CredPhi`'** Module
![2](https://user-images.githubusercontent.com/23490060/82614616-2a10ed80-9bc0-11ea-941e-95f8ec6e53bb.png)

3º - Sellect meterpeter **'`exploit`'** Module<br />
This Module Uploads **'`meterpeter\mimiRatz\trigger.vbs`'** to Target **'$env:tmp'** and Hijacks WSReset.exe HKCU Registry Key **[DelegateExecute](https://user-images.githubusercontent.com/23490060/76660015-dbb3f280-656f-11ea-9718-ac8847997c22.png)** to Exec our Client as **'`NT AUTHORITY/SYSTEM`'**.<br />
**This Module will ask attacker to input the **'`Delay Time`'** (in seconds) to exec the vulnerable binary**.<br />
![3](https://user-images.githubusercontent.com/23490060/82614648-43199e80-9bc0-11ea-8885-46ca4109e1dc.png)

<br />

blabla bla<br />

![4](https://user-images.githubusercontent.com/23490060/82614682-588ec880-9bc0-11ea-9139-bca59cff8227.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#description)**<br />
---

<br />

### Read remote logfile

1º - Sellect meterpeter **'`ReadLog`'** Module<br />
This Module allow attacker to Delete Old privilege escalation **'`configurations|files`'** left behind.
![5](https://user-images.githubusercontent.com/23490060/82614787-92f86580-9bc0-11ea-9209-c1de95d43b50.png)

- **Remark:**<br />
  - Deleting old priv escal confs, will **'not'** downgrade our session (Client still runs as Admin)<br />
  - Running **Del** the **'`2º time`'** will reveal us if the registry keys have been correct deleted.<br />
![9](https://user-images.githubusercontent.com/23490060/76691946-1ee19480-6648-11ea-91d9-a3f762d47c16.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#description)**<br />
---