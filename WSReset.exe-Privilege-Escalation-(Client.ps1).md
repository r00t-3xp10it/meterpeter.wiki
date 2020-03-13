<br />

### Description
This Module allows attackers to Elevate **'Client'** Privileges from **'User-Land'** to **'SYSTEM'**.<br />**[url] [UAC Bypass in Windows 10 Store Binary](https://0x1.gitlab.io/exploit/UAC-Bypass-in-Windows-10-Store-Binary/)**<br /><br />

**'CommandCam'** is a simple and easy to use command line webcam image grabber for Windows. It captures a single image from a webcam and stores it in a bitmap file (bmp). CommandCam uses Microsoft’s DirectShow API to access webcams, so it should work with most USB cameras. CommandCam.exe (meterpeter) have been modified **[(digital signed)](https://user-images.githubusercontent.com/23490060/76265926-bf594280-625d-11ea-804b-b49bae2414f4.png)** to evade signature detection.<br /><br />


**Remark**<br />
- Privilege Escalation Module Changes the **'Client'** working directory to **'`$env:windir\system32`'**<br />
- ALL the Modules Used in this article does not require the Client to be executed with Admin Privs<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Elevate Client Privileges](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1)#elevate-client-privileges)
- [meterpeter - Delete Old Priv Escal Configurations](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-WebCam-(CommandCam.exe)#use-target-webcam-to-take-a-screenshot
)

---

<br />

### Elevate Client Privileges

1º - Edit **'`meterpeter\mimiRatz\trigger.bat`'** to set the **'Delay'** Time (Optional).
![delay](https://user-images.githubusercontent.com/23490060/76658357-de144d80-656b-11ea-8c33-04c9e48f098a.png)

2º - Sellect meterpeter **'`AdvInfo`'** Module
![2](https://user-images.githubusercontent.com/23490060/76658650-7f030880-656c-11ea-9019-18882b643a81.png)

3º - Sellect meterpeter **'`ListAdm`'** Module<br />
Using this module we can 'review' Remote Client Shell Current Running Privileges.
![3](https://user-images.githubusercontent.com/23490060/76658792-c2f60d80-656c-11ea-948a-851fd50d693d.png)

4º - Sellect meterpeter **'`PostExploit`'** Module
![4](https://user-images.githubusercontent.com/23490060/76659023-50d1f880-656d-11ea-8139-59577c6b8588.png)

5º - Sellect meterpeter **'`Escalate`'** Module
![5](https://user-images.githubusercontent.com/23490060/76659162-91ca0d00-656d-11ea-8da0-5736f44bc883.png)

6º - Sellect meterpeter **'`Escal`'** Module<br />
This Module Uploads **'`meterpeter\mimiRatz\trigger.bat`'** to Target **'$env:tmp'** and Hijacks WSReset.exe HKCU Registry Key **[DelegateExecute](https://user-images.githubusercontent.com/23490060/76660015-dbb3f280-656f-11ea-9718-ac8847997c22.png)** to Exec our Client as **'NT AUTHORITY/SYSTEM'**.
![6](https://user-images.githubusercontent.com/23490060/76660136-203f8e00-6570-11ea-9a4d-3614c70e3a8b.png)

7º - Exit|Restart **'meterpeter'** (use the same IP|port|Obfuscation) to recive connection.<br />
Attacker needs to Abort meterpeter execution (CTRL+C) and start meterpeter again.
![7](https://user-images.githubusercontent.com/23490060/76660372-ad82e280-6570-11ea-829f-6927f4bb2ac1.png)
**After 2 minutes of waiting..**
![10](https://user-images.githubusercontent.com/23490060/76660426-d1462880-6570-11ea-9a46-f82d5309edaa.png)

<br />

8º - Sellect meterpeter **'`AdvInfo`'** -> **'`ListAdm`'** Module<br />
Using this Module we can 'review' if we current Are running as NT AUTHORITY/SYSTEM.
![11](https://user-images.githubusercontent.com/23490060/76660470-eae77000-6570-11ea-9ae2-a83d4e62477d.png)
- **Remark:**<br />
  - Privilege Escalation Module Changes the **'Client'** working directory to **'`$env:windir\System32`'**<br />


