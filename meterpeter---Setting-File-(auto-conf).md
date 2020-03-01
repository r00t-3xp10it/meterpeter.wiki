<br />

### Description
This Wiki explains How To Use **'`SettingsZZZ.txt`'** meterpeter Configuration File (under meterpeter Working Dir). To automate the creation of **'`Client|Attack-Vector`'** tasks on meterpeter startup. This Module allows attackers to **'`bypass meterpeter User input`'** functions such as: **'Input LHOST'**, **'Input LPORT'**, **'Sellect Obfuscation Technic'** (Windows: **'python http.server port'**) and builds everything automated by reading the **'`Setting.txt`'** File.<br /><br />

**Remark**<br />
- To Automate the **Creation|Deliver** of payloads, rename  **'`SettingsZZZ.txt`'** to **'`Settings.txt`'**.<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - How To Enable Settings File](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---Setting-File-(auto-conf)#how-enable-settings-file)<br />
- [meterpeter - How to Disable Settings File](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---Setting-File-(auto-conf)#how-to-disable-settings-file)<br />

---

<br />

### How `Enable` Settings File

![set1](https://user-images.githubusercontent.com/23490060/75512221-9c6e9900-59e8-11ea-9144-fbe5cf9433db.png)

|Value|Default|Description|Remark|
|---|---|---|---|
|HTTPSERVER|8087|Python http.server Number Port|Only Available in windows Distros|
|IP|192.168.1.72|Local Ip Address to use in Handler\|Client Reverse Shell|Only LAN accepted|
|PORT|666|Local Port Number to use in Handler\|Client Reverse Shell|Any range accepted|
|OBFUS|2 (BXOR)|Obfuscation Sellection to use in Client (1=ANCII \| 2=BXOR)|1 or 2 options available|

<br />

**Step-By-Step**<br />
```
1º - Edit SettingZZZ.txt Conf File using your fav text editor
2º - Change the Values To Suite your needs
3º - Save file (rename it from SettingsZZZ.txt to Settings.txt)
4º - Run meterpeter Script (powershell -File meterpeter.ps1)
```

<br />

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---Setting-File-(auto-conf)#description)**<br />
---

<br />

### How to `Disable` Settings File

```
1º - Rename Settings.txt to SettingsZZZ.txt
```

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---Setting-File-(auto-conf)#description)**<br />
---