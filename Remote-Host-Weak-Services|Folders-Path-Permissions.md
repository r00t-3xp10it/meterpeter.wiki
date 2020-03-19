<br />

### Description
This Module allows attackers to Remote search for weak **'`Service|Folder`'** Path Permissions [ Everyone:(F)(M) OR Unquoted service path vulns ]. And Also **'`Rotten Potato`'** vulnerable settings. This type of vulnerability's in windows file system allows attackers to hijack an original binary execution to be abble to **'`Elevate Privileges|Bypass Uac`'** or to simple run our malicious binary everytime the **'service its started'** (Achieving persistence).  [url] [File System Permissions Weakness - Mitre ATT&CK T1044](https://attack.mitre.org/techniques/T1044/)<br /><br />


**Remark**<br />
- ALL the Modules Used in this article does not require the Client to be executed with Admin Privs<br />
- Some Modules uses **'[icacls.exe](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)'** windows native binary to retrieve **'`Folder|Files`'** permissions<br />
- This Module Helps attackers to Identify **'`Privilege Escalation or UAC bypasses`'** vulnerability's<br />
- None of the Modules described in this article will **'`exploit`'** any vulnerability found (only report).<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Retrieve User Sellected Folder Permissions](https://github.com/r00t-3xp10it/meterpeter/wiki/Remote-Host-Weak-Services%7CFolders-Path-Permissions#retrieve-user-sellected-folder-permissions)
- [meterpeter - Search for weak Folder Permissions recursive](https://github.com/r00t-3xp10it/meterpeter/wiki/Remote-Host-Weak-Services%7CFolders-Path-Permissions#search-for-weak-folder-permissions-recursive)
- [meterpeter - Search for Unquoted Service Folder Paths](https://github.com/r00t-3xp10it/meterpeter/wiki/Remote-Host-Weak-Services%7CFolders-Path-Permissions#search-for-unquoted-service-folder-paths)
- [meterpeter - Search for Rotten Potato Vulnerability](https://github.com/r00t-3xp10it/meterpeter/wiki/Remote-Host-Weak-Services%7CFolders-Path-Permissions#search-for-rotten-potato-vulnerability)
- [meterpeter - search in registry for Weak Service permissions](https://github.com/r00t-3xp10it/meterpeter/wiki/Remote-Host-Weak-Services%7CFolders-Path-Permissions#search-in-registry-for-weak-services-permissions)

---

<br />

### Retrieve User Sellected Folder Permissions

1º - Sellect meterpeter **'`AdvInfo`'** Module
![adv](https://user-images.githubusercontent.com/23490060/75204680-6ff91980-5769-11ea-93c0-7b2da7c2bde9.png)

2º - Sellect meterpeter **'`ListPriv`'** Module
![priv1](https://user-images.githubusercontent.com/23490060/75508251-624aca80-59db-11ea-9496-9300b1c41b47.png)

3º - Sellect meterpeter **'`Check`'** Module<br />
This Module allows attacker to **manualy** input one directory to be scaned for **'`Mitre T1044`'**.
![priv2](https://user-images.githubusercontent.com/23490060/75508694-e2256480-59dc-11ea-89ba-efd81b697c41.png)

- [Jump To the Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Remote-Host-Weak-Services%7CFolders-Path-Permissions#description)
---

<br />

### Search for weak Folder Permissions recursive

1º - Sellect meterpeter **'`AdvInfo`'** Module
![adv](https://user-images.githubusercontent.com/23490060/75204680-6ff91980-5769-11ea-93c0-7b2da7c2bde9.png)

2º - Sellect meterpeter **'`ListPriv`'** Module
![priv1](https://user-images.githubusercontent.com/23490060/75508251-624aca80-59db-11ea-9496-9300b1c41b47.png)

3º - Sellect meterpeter **'`WeakDir`'** Module<br />
This Module will start scanning from the User Input directory recursive for **'Everyone (F) (M)'** Weak Permissions in Folders|Files Paths and presents a list of found directorys (IF any) .. Those Directorys can then be used to **'Elevate Privileges'** like described in the follow Article: ['greyhathacker.net'](https://www.greyhathacker.net/?p=738) or to Execute your Binary|Application with **'SYSTEM'** Privileges..
![priv3](https://user-images.githubusercontent.com/23490060/75509246-d63aa200-59de-11ea-8b2a-2794a1125b59.png)

- [Jump To the Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Remote-Host-Weak-Services%7CFolders-Path-Permissions#description)
---

<br />

### Search for Unquoted Service Folder Paths 

1º - Sellect meterpeter **'`AdvInfo`'** Module
![adv](https://user-images.githubusercontent.com/23490060/75204680-6ff91980-5769-11ea-93c0-7b2da7c2bde9.png)

2º - Sellect meterpeter **'`ListPriv`'** Module
![priv1](https://user-images.githubusercontent.com/23490060/75508251-624aca80-59db-11ea-9496-9300b1c41b47.png)

3º - Sellect meterpeter **'`Service`'** Module<br />
This Module will Search in **'`Services`'** for any binary paths containing empty spaces in folder name and Unquoted.) This Directorys can then be used to **'Elevate Privileges'** like described in the follow Article: ['ired.team'](https://ired.team/offensive-security/privilege-escalation/unquoted-service-paths) or to Execute your Binary|Application with **'SYSTEM'** Privileges or even **'persiste'** your Client at service Start|StartUp..
![priv4](https://user-images.githubusercontent.com/23490060/75509767-a8565d00-59e0-11ea-9ec3-295ae02966f3.png)

- **[Further Reading](https://medium.com/@orhan_yildirim/windows-privilege-escalation-unquoted-service-paths-61d19a9a1a6a)**<br />
- [Jump To the Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Remote-Host-Weak-Services%7CFolders-Path-Permissions#description)
---

<br />

### Search for Rotten Potato Vulnerability

1º - Sellect meterpeter **'`AdvInfo`'** Module
![adv](https://user-images.githubusercontent.com/23490060/75925636-eb8d5180-5e60-11ea-9cba-1c2ab781cc35.png)

2º - Sellect meterpeter **'`ListPriv`'** Module
![fd](https://user-images.githubusercontent.com/23490060/75925434-994c3080-5e60-11ea-970d-fab0fbcb94d1.png)

- **Remark**<br />
```
Client must be executed without ADMINISTRATOR privileges for correct report Information.
```
3º - Sellect meterpeter **'`RottenP`'** Module<br />
In the 1º screenshot we have executed the **'Client with Admin privileges'** = meterpeter reports that one vulnerable setting has found (**'`SeImpersonatePrivilege`'**), but this setting its normal under one elevated process (elevated console = elevated privileges = Normal behavior) ..

![rotten](https://user-images.githubusercontent.com/23490060/75945571-88b4ae00-5e92-11ea-8f1d-a3e099dfac21.png)

In the 2º screenshot we have executed the **'Client without Admin Privileges'** = meterpeter reports that none vulnerable settings as found (Normal behavior for a **'`NON VULN`'** target system. The presence of any settings under **'USER'** privs reveal us that in fact we are in the presence of one vulnerable system)
![rotten2](https://user-images.githubusercontent.com/23490060/75945590-9a965100-5e92-11ea-8a1b-2b83a160f574.png)

- **Remark:**<br />
The vuln its trigger when under **'`USER-Level`'** privileges (For attacker to be able to elevate session)

- **[Further Reading](https://areyou1or0.blogspot.com/2019/06/rotten-potato-privilege-escalation-by.html)**<br />
- [Jump To the Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Remote-Host-Weak-Services%7CFolders-Path-Permissions#description)
---

<br />

### Search in registry for Weak Services permissions

1º - Sellect meterpeter **'`AdvInfo`'** Module
![adv](https://user-images.githubusercontent.com/23490060/75925636-eb8d5180-5e60-11ea-9cba-1c2ab781cc35.png)

2º - Sellect meterpeter **'`ListPriv`'** Module
![listpriv](https://user-images.githubusercontent.com/23490060/77021587-0c849500-697f-11ea-9eb4-2cd5593f14cb.png)

3º - Sellect meterpeter **'`RegACL`'** Module<br />
This Module will ask attacker to input the User\Group (**'Owner of the process'**) and List all HKLM Insecure Registry service permitions that contains the flag **'`FullControl`'** Active (if found any) ..
![2](https://user-images.githubusercontent.com/23490060/77021638-2e7e1780-697f-11ea-9d20-74801ddadf13.png)

Example searching in **'`NT AUTHORITY\SYSTEM`'** User\Group<br />
![3](https://user-images.githubusercontent.com/23490060/77021895-fa572680-697f-11ea-8b29-543b30421908.png)

Example searching in **'`BUILTIN\Users`'** User\Group<br />
![4](https://user-images.githubusercontent.com/23490060/77022182-d8aa6f00-6980-11ea-806f-c35ee5f56582.png)


- [Jump To the Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Remote-Host-Weak-Services%7CFolders-Path-Permissions#description)
---

- [ ] TODO:
  - **rOTTEN pOTATO**: ask User if he wants to downgrade session { SYSTEM -> USERLAND } to scan for vuln ????
![2](https://user-images.githubusercontent.com/23490060/77033121-47e28c00-699e-11ea-9a0b-e6ebbd852c82.png)