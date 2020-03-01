<br />

### Description
Windows event logs are a record of a computer's alerts and notifications. Microsoft defines an event as "any significant occurrence in the system or in a program that requires users to be notified or an entry added to a log." There are three system-defined sources of Events: System, Application, and Security.<br />

Adversaries performing actions related to account management, account logon and directory service access, etc. may choose to clear the events in order to hide their activities.. [url] [Clear Windows Event Logs - Mitre ATT&CK technique T1070](https://attack.mitre.org/techniques/T1070/)<br /><br />

**Remark**<br />
- All the Modules Used in this article require the Client to be executed with Admin privileges<br />
- Warning: Only use **'`DelFull`'** Module if neccessary because it interferes with windows search<br />

**Article Quick Jump List**<br />
- [meterpeter - Review most recent EventLogs](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-EventLogs%7CLogFiles#review-most-recent-eventlogs)
- [meterpeter - Delete All EventLogs from eventvwr](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-EventLogs%7CLogFiles#delete-all-eventlogs-from-eventvwr)
- [meterpeter - Delete All Log Files From Disk](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-EventLogs%7CLogFiles#delete-all-log-files-from-disk)

---

<br />

### Review most recent EventLogs

1º - Sellect meterpeter **'`PostExploit`'** Module
![two](https://user-images.githubusercontent.com/23490060/75202956-c879e800-5764-11ea-9e03-c635d56dc821.png)

2º - Sellect meterpeter **'`LitsLog`'** Module
![work1](https://user-images.githubusercontent.com/23490060/75613901-a0a2cf80-5b2a-11ea-9021-5a97c049e5ff.png)

3º - Sellect meterpeter **'`Check`'** Module<br />
This Module allows attackers to review the most recent EventLogs of Eventvwr..
![work2](https://user-images.githubusercontent.com/23490060/75613941-042cfd00-5b2b-11ea-9af2-fe787a7fd570.png)


- **[JUmp To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-EventLogs%7CLogFiles#description)**<br />
---

<br />

###  Delete All EventLogs from eventvwr

1º - Sellect meterpeter **'`PostExploit`'** Module
![two](https://user-images.githubusercontent.com/23490060/75202956-c879e800-5764-11ea-9e03-c635d56dc821.png)

2º - Sellect meterpeter **'`LitsLog`'** Module
![work1](https://user-images.githubusercontent.com/23490060/75613901-a0a2cf80-5b2a-11ea-9021-5a97c049e5ff.png)

3º - Sellect meterpeter **'`DelLogs`'** Module<br />
This Module allows attackers to Delete **'`ALL`'** EventLogs from Eventvwr.exe and from **'`ConsoleHost_history.txt`'** that contains all Powershell commands executed using console (powershell console history file).
![work3](https://user-images.githubusercontent.com/23490060/75614122-625adf80-5b2d-11ea-9391-d6a497e57175.png)

**Review EventLogs**
![work4](https://user-images.githubusercontent.com/23490060/75614169-e3b27200-5b2d-11ea-946e-1e6a0e4125a2.png)


- **[JUmp To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-EventLogs%7CLogFiles#description)**<br />
---

<br />

### Delete All Log Files From Disk

1º - Sellect meterpeter **'`PostExploit`'** Module
![two](https://user-images.githubusercontent.com/23490060/75202956-c879e800-5764-11ea-9e03-c635d56dc821.png)

2º - Sellect meterpeter **'`LitsLog`'** Module
![work1](https://user-images.githubusercontent.com/23490060/75613901-a0a2cf80-5b2a-11ea-9021-5a97c049e5ff.png)

3º - Sellect meterpeter **'`DelFull`'** Module<br />
This Module Deletes all **'`log|tmp`'** Files Recursive (Dangerouse Function for windows search appl)
![work5](https://user-images.githubusercontent.com/23490060/75614361-d0a0a180-5b2f-11ea-997d-c0d82558952d.png)


- **[JUmp To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-EventLogs%7CLogFiles#description)**<br />
---