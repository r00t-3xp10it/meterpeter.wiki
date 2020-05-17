<br />

### Description
This Module allows attackers to Elevate **'Client'** Privs from **'User-Land'** to **'NT AUTHORITY/SYSTEM'**.<br />
This exploits a flaw in the **'WSReset.exe'** file associated with the Windows Store. This binary has **'`autoelevate`'** privs, and it will run a binary file contained in a **'`low-privilege`'** registry location. By placing a link to the binary in the registry location, WSReset.exe will launch the binary|script as a privileged user (**'`NT AUTHORITY/SYSTEM`'**).  **[url] [Fileless UAC Bypass in Windows Store Binary](https://www.activecyber.us/activelabs/windows-uac-bypass)**<br /><br />


**Remark**<br />
- **'`C:\Windows\System32\WSReset.exe`'** binary its only available in Windows **'`8|8.1|10`'** versions.<br />
- Privilege Escalation Module Changes the **'Client'** working directory to **'`$env:windir\system32`'**<br />
- Its Recommended to **'`Delete`'** the priv escal **'`registry keys`'** after reciving the connection.<br />
- ALL the Modules Used in this article does not require the Client to be executed with Admin Privs<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Elevate Client Privileges](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1)#elevate-client-privileges)
- [meterpeter - Delete Old Priv Escal Configurations](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1)#delete-old-priv-escal-configurations)
)

---

<br />

### Elevate Client Privileges

1º - Send Client to target user (execute the Client as User-Level - non-admin)
![1](https://user-images.githubusercontent.com/23490060/76691759-6ebf5c00-6646-11ea-9756-c8e36943db17.png)

2º - Sellect meterpeter **'`AdvInfo`'** Module
![2](https://user-images.githubusercontent.com/23490060/76691807-d1185c80-6646-11ea-9ec2-d1d65064db52.png)

3º - Sellect meterpeter **'`ListAdm`'** Module<br />
Using this module we can 'review' Remote Client Shell Running Privileges.
![3](https://user-images.githubusercontent.com/23490060/76691810-e1c8d280-6646-11ea-9ac5-c66396e748af.png)

4º - Sellect meterpeter **'`PostExploit`'** Module
![4](https://user-images.githubusercontent.com/23490060/76691822-02912800-6647-11ea-9f2e-ac554ecbe740.png)

5º - Sellect meterpeter **'`Escalate`'** Module
![2](https://user-images.githubusercontent.com/23490060/82126263-8f6d7480-97a3-11ea-9bb4-d2c695a4b998.png)

6º - Sellect meterpeter **'`getsystem`'** Module<br />
This Module Uploads **'`meterpeter\mimiRatz\trigger.vbs`'** to Target **'$env:tmp'** and Hijacks WSReset.exe HKCU Registry Key **[DelegateExecute](https://user-images.githubusercontent.com/23490060/76660015-dbb3f280-656f-11ea-9718-ac8847997c22.png)** to Exec our Client as **'`NT AUTHORITY/SYSTEM`'**.<br />
**This Module will ask attacker to input the **'`Delay Time`'** (in seconds) to exec the vulnerable binary**.<br />
![6](https://user-images.githubusercontent.com/23490060/76691841-2f453f80-6647-11ea-8641-b92fba940a1f.png)

<br />

7º - Exit|Restart **'meterpeter'** (use the same IP|port|Obfuscation) to recive the connection back.<br />
Attacker needs to Exit meterpeter Console Prompt and Restart meterpeter again before the 2 minutes end time (thats the time attacker have to start a new handler to recive the elevated session back).<br />
```
:meterpeter> exit
PS C:\Users\pedro\Desktop\meterpeter> powershell -File meterpeter.ps1
(Use the same IP|Port|Obfuscation) for stored Client to be abble to connect back again.
```
![7](https://user-images.githubusercontent.com/23490060/76691852-5bf95700-6647-11ea-9f75-7f6ba34f8218.png)
**After 2 minutes of waiting..**
![1](https://user-images.githubusercontent.com/23490060/76691759-6ebf5c00-6646-11ea-9756-c8e36943db17.png)

8º - Sellect meterpeter **'`AdvInfo`'** -> **'`ListAdm`'** Module<br />
Using this Module we can 'review' if we current Are running as **'`NT AUTHORITY/SYSTEM`'**.
![8](https://user-images.githubusercontent.com/23490060/76691876-8ea34f80-6647-11ea-8669-4b8f75acbc21.png)
- **Remark:**<br />
  - Privilege Escalation Module Changes the **'Client'** working directory to **'`$env:windir\System32`'**<br />
  - Its Recomended to change Client working dir to **'`$env:tmp`'** for Server correct exec After escal<br />
  - Its Recommended to **'`Delete`'** the priv escal **'`registry keys`'** after reciving the connection.<br />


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