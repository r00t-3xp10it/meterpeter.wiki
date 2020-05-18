<br />

### Description
This Module allows attackers to Persiste (**'run on every StartUp'**) the meterpeter Client on remote machine by setting a Task that executes the Client with **'xx'** minutes of interval, Making the Client Beacons Home from **'xx'** to **'xx'** minutes Until the Task its manually Stoped (wscript.exe proccess) ..<br />[url] [Mitre ATT&CK technique T1053](https://attack.mitre.org/techniques/T1053/)<br />

**Remark**<br />
- All the Modules Used in this article does not require the Client to be executed with Admin Privs<br />
- **`C:\Windows\System32\wscript.exe`** (vbs) its the process used to trigger the Client (loop) execution.<br />
- **REMARK:** persistence by is own does **not** give us **`SYSTEM`** access. (use [meterpeter getsystem](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1))) <br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Persist Client using beacon technic](https://github.com/r00t-3xp10it/meterpeter/wiki/Persist-Remote-Client-script-Using-Beacon-(loop)#persist-client-using-beacon-technic)<br />
- [meterpeter - The 'loop' technic (beacon home)](https://github.com/r00t-3xp10it/meterpeter/wiki/Persist-Remote-Client-script-Using-Beacon-(loop)#the-loop-technic-beacon-home)
- [meterpeter - Stop Beacon Home Function](https://github.com/r00t-3xp10it/meterpeter/wiki/Persist-Remote-Client-script-Using-Beacon-(loop)#stop-beacon-home-script-wscriptexe-proccess)

---

<br />

### Persist Client using beacon technic

1º - Sellect meterpeter **'`PostExploit`'** Module
![two](https://user-images.githubusercontent.com/23490060/82079234-6a60ff00-96da-11ea-9f64-5ae4c915f68b.png)

2º - Sellect  meterpeter **'`Persist`'** Module
![1](https://user-images.githubusercontent.com/23490060/82126201-00605c80-97a3-11ea-9a14-f7991aac3c05.png)

3º - Sellect meterpeter **'`Beacon`'** Module<br />
In this Module attacker needs to Input the Interval in Seconds for the Client to Beacon Home (meterpeter Server). This Module will Create a Task that remote executes the Client in an Interval of **'xx'** Seconds defined by attacker after every 'target' startup.
![fr](https://user-images.githubusercontent.com/23490060/82079413-bc098980-96da-11ea-8ef0-2c5b73218730.png)

<br />

4º - To recibe the connection back when target user have **`restarted`** is machine (lets say 'the next day'). We just need to start meterpeter.ps1 in **`listening mode`** using the same configurations (ip addr|port number|obfuscation type). That our Client will **'`Beacon home`'** in an Interval of **'xx'** Seconds defined previous by the attacker Until the Task its manually Stoped (wscript.exe Process).
![4](https://user-images.githubusercontent.com/23490060/82080283-2c64da80-96dc-11ea-8f1a-d97d63e463e9.png)
- **Remark:** This behavior (beacon home at startup) will repeat itself (in infinite loop) unless...<br />
Update-KB4524147.vbs script its manually deleted from target **`startup`** folder, Or if Update-KB4524147.ps1 its manually deleted from target **`%TEMP%`** folder. Or if **`Wscript.exe`** Proccess its manually stoped in target machine.

After 1 minute of waiting (60.000 milseconds) we should recibe the connection back ..
![6](https://user-images.githubusercontent.com/23490060/82082515-0e997480-96e0-11ea-9efd-cd22f5074097.png)

**REMARK:** Revert Client working dir to **`$env:tmp`** to prevent **Server output errors** (Recommended).
![0](https://user-images.githubusercontent.com/23490060/82111709-f573e080-973e-11ea-9437-03d7c8507831.png)

---

<br />

### The 'loop' technic (beacon home)
**`Update-KB4524147.vbs`** Script will be created in target **`startup`** folder to execute our client from 'xx' to 'xx' minutes of interval until the task its stoped (wscript.exe proccess running).
![loop](https://user-images.githubusercontent.com/23490060/82101059-4cf45b00-9703-11ea-9682-d6a20d92a24e.png)

- [Jump to Description](https://github.com/r00t-3xp10it/meterpeter/wiki/Persist-Remote-Client-script-Using-Beacon-(loop)#description)

---

<br />

### Stop Beacon Home Script (Wscript.exe proccess)
This article explains how to stop **`Wscript.exe`** remote proccess from beacon home after having recibed the persistance connection back in meterpeter Server prompt.

1º - Sellect meterpeter **'`AdvInfo`'** Module
![1](https://user-images.githubusercontent.com/23490060/82111732-163c3600-973f-11ea-841d-89cb224e79af.png)

2º - Sellect meterpeter **'`ListProc`'** -> **`Check`** Module
![2](https://user-images.githubusercontent.com/23490060/82111814-8945ac80-973f-11ea-8c0c-ccebef42249e.png)
We can use this module to **check** what remote proccess(s) are running..
![3](https://user-images.githubusercontent.com/23490060/82111838-a67a7b00-973f-11ea-82f4-4512c3f3e455.png)

4º - Sellect meterpeter **'`KillProc`'** Module<br />
Use this module to stop the beacon home function from running (after having recived the connection).
![4](https://user-images.githubusercontent.com/23490060/82111874-dcb7fa80-973f-11ea-99e1-452bb285334b.png)

- **REMARK:** **'`KillProc`'** Module Requires **'`Client:Admin`'** privileges to run ..<br />
- **REMARK:** Use **[meterpeter getsystem](https://github.com/r00t-3xp10it/meterpeter/wiki/WSReset.exe-Privilege-Escalation-(Client.ps1))** to elevate Client privileges (**'`SYSTEM`'**) IF needed.<br />
- **REMARK:** killing Wscript.exe Process will Not stop the script from running again on next startup.<br />
it will only stop the current loop function that's working after the target startup ..<br />

---

- [Jump to Description](https://github.com/r00t-3xp10it/meterpeter/wiki/Persist-Remote-Client-script-Using-Beacon-(loop)#description)
---