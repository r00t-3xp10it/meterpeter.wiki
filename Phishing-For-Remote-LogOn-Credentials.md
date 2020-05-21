<br />

### Description
This Module allows attackers to<br />  **[url] [Fileless UAC Bypass in Windows Store Binary](https://www.activecyber.us/activelabs/windows-uac-bypass)**<br /><br />


**Remark**<br />
- **'`C:\Windows\System32\WSReset.exe`'** binary its only available in Windows **'`8|8.1|10`'** versions.<br />
- Privilege Escalation Module Changes the **'Client'** working directory to **'`$env:windir\system32`'**<br />
- Its Recommended to **'`Delete`'** the priv escal **'`registry keys`'** after reciving the connection.<br />
- ALL the Modules Used in this article does not require the Client to be executed with Admin Privs<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Phish for Credentials](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1)#elevate-client-privileges)
- [meterpeter - Read remote logfile](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1)#delete-old-priv-escal-configurations)
)

---

<br />

### Phish for Credentials

4º - Sellect meterpeter **'`PostExploit`'** Module
![4](https://user-images.githubusercontent.com/23490060/76691822-02912800-6647-11ea-9f2e-ac554ecbe740.png)

5º - Sellect meterpeter **'`CredPhi`'** Module
![2](https://user-images.githubusercontent.com/23490060/82126263-8f6d7480-97a3-11ea-9bb4-d2c695a4b998.png)

6º - Sellect meterpeter **'`exploit`'** Module<br />
This Module Uploads **'`meterpeter\mimiRatz\trigger.vbs`'** to Target **'$env:tmp'** and Hijacks WSReset.exe HKCU Registry Key **[DelegateExecute](https://user-images.githubusercontent.com/23490060/76660015-dbb3f280-656f-11ea-9718-ac8847997c22.png)** to Exec our Client as **'`NT AUTHORITY/SYSTEM`'**.<br />
**This Module will ask attacker to input the **'`Delay Time`'** (in seconds) to exec the vulnerable binary**.<br />
![6](https://user-images.githubusercontent.com/23490060/76691841-2f453f80-6647-11ea-8641-b92fba940a1f.png)

<br />

blabla bla<br />

![7](https://user-images.githubusercontent.com/23490060/76691852-5bf95700-6647-11ea-9f75-7f6ba34f8218.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1)#description)**<br />
---

<br />

### Delete Old Priv Escal Configurations

1º - Sellect meterpeter **'`PostExploit`'** Module
![4](https://user-images.githubusercontent.com/23490060/76691822-02912800-6647-11ea-9f2e-ac554ecbe740.png)

2º - Sellect meterpeter **'`Escalate`'** Module
![2](https://user-images.githubusercontent.com/23490060/82126263-8f6d7480-97a3-11ea-9bb4-d2c695a4b998.png)

3º - Sellect meterpeter **'`Delete`'** Module<br />
This Module allow attacker to Delete Old privilege escalation **'`configurations|files`'** left behind.
![12](https://user-images.githubusercontent.com/23490060/76665315-3274f880-657f-11ea-8ba9-d8de7cfa9765.png)

- **Remark:**<br />
  - Deleting old priv escal confs, will **'not'** downgrade our session (Client still runs as Admin)<br />
  - Running **Del** the **'`2º time`'** will reveal us if the registry keys have been correct deleted.<br />
![9](https://user-images.githubusercontent.com/23490060/76691946-1ee19480-6648-11ea-91d9-a3f762d47c16.png)

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1)#description)**<br />
---