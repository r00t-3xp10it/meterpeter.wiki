<br />

### Description
This Module allows attackers to Persiste (**'run on every StartUp'**) the meterpeter Client on remote machine by setting a Task that executes the Client with **'xx'** minutes of interval, Making the Client Beacons Home from **'xx'** to **'xx'** minutes Until the Task its manually Stoped|Deleted .. 'This Persistence mechanism its ussefull when the Client faces network connection issues (Remote Client frequently disconnects)'. [url] [Scheduled Task - Mitre ATT&CK technique T1053](https://attack.mitre.org/techniques/T1053/)<br />

This Article will also Teach Attackers how to Manipulate Remote-Host Tasks sutch as:<br />
**`retrieve task(s) Name(s), retrieve task(s) verbose information, delete remote task(s)`**<br /><br />

**Remark**<br />
- All the Modules Used in this article does not require the Client to be executed with Admin Privs<br />
- Attakers can Use all Modules described in this article even if the Client its executed in UserLand.<br /><br />

**Article Quick Jump List**<br />
- [Schtasks - Create Remote Task](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---persiste-client-%7B-Schtasks-%7D#schtasks---create-remote-task)
- [meterpeter - Manipulate Remote Tasks](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---persiste-client-%7B-Schtasks-%7D#meterpeter---manipulate-remote-tasks)
- [meterpeter - Delete Remote Tasks](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---persiste-client-%7B-Schtasks-%7D#meterpeter---delete-remote-tasks)

---

<br />

### Schtasks - Create Remote Task

1º - Start **'meterpeter'** to deliver **'Client'** to target (Update-KB4524147.zip)
![pythonserver](https://user-images.githubusercontent.com/23490060/74612205-1bb3c100-50fb-11ea-8138-a3c9649a8201.png)

2º - Sellect meterpeter **'`PostExploit`'** Module
![two](https://user-images.githubusercontent.com/23490060/75202956-c879e800-5764-11ea-9e03-c635d56dc821.png)

3º - Sellect  meterpeter **'`Persist`'** Module
![gf](https://user-images.githubusercontent.com/23490060/75204255-48558180-5768-11ea-95f9-6c88c6274c5e.png)

4º - Sellect meterpeter **'`Schtasks`'** Module<br />
In this Module attacker needs to Input the full path were the Client its remote stored and the Interval in minutes for the Client Beacons Home (meterpeter Server). This Module will Create a Task that remote executes the Client in an Interval of **'xx'** Minutes defined by attacker.
![fr](https://user-images.githubusercontent.com/23490060/75204561-1c86cb80-5769-11ea-9bd5-ea47c96fc038.png)


- [Jump to Description](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---persiste-client-%7B-Schtasks-%7D#description)
---

<br />

### meterpeter - Manipulate Remote Tasks

1º - Sellect meterpeter **'`AdvInfo`'** Module
![adv](https://user-images.githubusercontent.com/23490060/75204680-6ff91980-5769-11ea-93c0-7b2da7c2bde9.png)

2º - Sellect meterpeter **'`ListTask`'** Module
![adv12](https://user-images.githubusercontent.com/23490060/75204799-cebe9300-5769-11ea-8932-2b0823e0969f.png)

3º - Sellect meterpeter **'`Inform`'** Module<br />
In this Module we can Review the **'`created`'** Task (or any other tasks) verbose information.
![inform](https://user-images.githubusercontent.com/23490060/75204913-278e2b80-576a-11ea-9940-509411fe633a.png)

- [Jump to Description](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---persiste-client-%7B-Schtasks-%7D#description)
---

<br />

### meterpeter - Delete Remote Tasks

1º - Sellect meterpeter **'`AdvInfo`'** Module
![adv](https://user-images.githubusercontent.com/23490060/75204680-6ff91980-5769-11ea-93c0-7b2da7c2bde9.png)

2º - Sellect meterpeter **'`ListTask`'** Module
![adv12](https://user-images.githubusercontent.com/23490060/75204799-cebe9300-5769-11ea-8932-2b0823e0969f.png)

3º - Sellect meterpeter **'`check`'** Module<br />
In this Module attacker can retrieve remote **'`TaskName`'**, thats going to be needed further ahead.
![check](https://user-images.githubusercontent.com/23490060/75302076-aa7bb880-5834-11ea-918d-97177f63de4e.png)

4º - Sellect meterpeter **'`AdvInfo`'** -> **'`ListTask`'** -> **'`Delete`'** Module<br />
In this Module Attacker needs to Input the **'`TaskName`'** to be remote Deleted.
![del](https://user-images.githubusercontent.com/23490060/75205006-7e940080-576a-11ea-85ca-df7dbdddd80b.png)

- [Jump to Description](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---persiste-client-%7B-Schtasks-%7D#description)
---