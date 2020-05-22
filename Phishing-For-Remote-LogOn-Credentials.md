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
![1](https://user-images.githubusercontent.com/23490060/82624209-e6c37880-9bd9-11ea-9469-b5bd619cb1de.png)

2º - Sellect meterpeter **'`CredPhi`'** Module
![2](https://user-images.githubusercontent.com/23490060/82614616-2a10ed80-9bc0-11ea-941e-95f8ec6e53bb.png)

3º - Sellect meterpeter **'`exploit`'** Module<br />
This Module <br />
![3](https://user-images.githubusercontent.com/23490060/82624202-e1662e00-9bd9-11ea-9fa3-bef761166f5e.png)

<br />

blabla bla<br />

![4](https://user-images.githubusercontent.com/23490060/82614682-588ec880-9bc0-11ea-9139-bca59cff8227.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#description)**<br />
---

<br />

### Read remote logfile

1º - Sellect meterpeter **'`ReadLog`'** Module<br />
This Module allow attacker to Delete Old privilege escalation **'`configurations|files`'** left behind.
![5](https://user-images.githubusercontent.com/23490060/82624233-f04ce080-9bd9-11ea-8e60-d41023ee9c7f.png)

- **Remark:**<br />
  - Deleting old priv escal confs, will **'not'** downgrade our session (Client still runs as Admin)<br />
  - Running **Del** the **'`2º time`'** will reveal us if the registry keys have been correct deleted.<br />

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Phishing-For-Remote-LogOn-Credentials#description)**<br />
---