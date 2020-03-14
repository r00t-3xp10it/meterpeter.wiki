<br />

### Description
This Module allows attackers to Elevate **'Client'** Privs from **'User-Land'** to **'NT AUTHORITY/SYSTEM'**.<br />
This exploits a flaw in the **'WSReset.exe'** file associated with the Windows Store. This binary has **'`autoelevate`'** privs, and it will run a binary file contained in a **'`low-privilege`'** registry location. By placing a link to the binary in the registry location, WSReset.exe will launch the binary|script as a privileged user (**'`NT AUTHORITY/SYSTEM`'**).  **[url] [Fileless UAC Bypass in Windows Store Binary](https://www.activecyber.us/activelabs/windows-uac-bypass)**<br /><br />


**Remark**<br />
- Privilege Escalation Module Changes the **'Client'** working directory to **'`$env:windir\system32`'**<br />
- ALL the Modules Used in this article does not require the Client to be executed with Admin Privs<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Elevate Client Privileges](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1)#elevate-client-privileges)
- [meterpeter - Delete Old Priv Escal Configurations](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1)#delete-old-priv-escal-configurations)
)

---

<br />

### Elevate Client Privileges

1º - Edit **'`meterpeter\mimiRatz\trigger.vbs`'** to set the **'Delay'** Time (Optional).
![ee](https://user-images.githubusercontent.com/23490060/76664836-8c74be80-657d-11ea-8deb-b33ca810a485.png)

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
This Module Uploads **'`meterpeter\mimiRatz\trigger.vbs`'** to Target **'$env:tmp'** and Hijacks WSReset.exe HKCU Registry Key **[DelegateExecute](https://user-images.githubusercontent.com/23490060/76660015-dbb3f280-656f-11ea-9718-ac8847997c22.png)** to Exec our Client as **'NT AUTHORITY/SYSTEM'**.
![6](https://user-images.githubusercontent.com/23490060/76660136-203f8e00-6570-11ea-9a4d-3614c70e3a8b.png)

7º - Exit|Restart **'meterpeter'** (use the same IP|port|Obfuscation) to recive the connection.<br />
Attacker needs to Exit meterpeter Console Prompt and Restart meterpeter again before the 2 minutes end time (thats the time attacker have to start a new handler to recive the elevated session back).
![7](https://user-images.githubusercontent.com/23490060/76660372-ad82e280-6570-11ea-829f-6927f4bb2ac1.png)
**After 2 minutes of waiting..**
![10](https://user-images.githubusercontent.com/23490060/76660426-d1462880-6570-11ea-9a46-f82d5309edaa.png)

<br />

8º - Sellect meterpeter **'`AdvInfo`'** -> **'`ListAdm`'** Module<br />
Using this Module we can 'review' if we current Are running as **'`NT AUTHORITY/SYSTEM`'**.
![11](https://user-images.githubusercontent.com/23490060/76660470-eae77000-6570-11ea-9ae2-a83d4e62477d.png)
- **Remark:**<br />
  - Privilege Escalation Module Changes the **'Client'** working directory to **'`$env:windir\System32`'**<br />
  - Its Recomended to change Client working dir to **'`$env:tmp`'** for Server correct exec After escal<br />


- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1)#description)**<br />
---

<br />

### Delete Old Priv Escal Configurations

1º - Sellect meterpeter **'`PostExploit`'** Module
![4](https://user-images.githubusercontent.com/23490060/76659023-50d1f880-656d-11ea-8139-59577c6b8588.png)

2º - Sellect meterpeter **'`Escalate`'** Module
![5](https://user-images.githubusercontent.com/23490060/76659162-91ca0d00-656d-11ea-8da0-5736f44bc883.png)

3º - Sellect meterpeter **'`Delete`'** Module<br />
This Module allow attacker to Delete Old privilege escalation **'`configurations|files`'** left behind.
![12](https://user-images.githubusercontent.com/23490060/76665315-3274f880-657f-11ea-8ba9-d8de7cfa9765.png)

- **Remark:**<br />
  - Deleting old priv escal configurations, will **'not'** downgrade our session (Client still runs as Admin)<br />
  - Running this module one **'`2º time`'** will reveal us if the registry hive keys have been correct deleted.<br />

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1)#description)**<br />
---

#### TODO-List
- [ ] read delay time of trigger.vbs to correct display it on meterpeter prompt (GetSystem)
- [ ] delete trigger.vbs (Delete)