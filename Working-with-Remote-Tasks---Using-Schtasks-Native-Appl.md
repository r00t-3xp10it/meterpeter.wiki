<br />

### Description
Task Scheduler is an essential part of Microsoft Windows that is designed to schedule the launch of scripts or programs at specific time intervals or predefined times. This Windows service was first known as System Agent, but was renamed to Task Scheduler in Internet Explorer 4.0 and Windows 98. SchTasks.exe allows administrators to create, delete, query, change, run, and end scheduled tasks on a local or remote computer. [url] [Scheduled Task - https://docs.microsoft.com](https://docs.microsoft.com/en-us/windows/win32/taskschd/schtasks)<br />

This Article will also Teachs Attackers how to Manipulate Remote-Host Tasks such as:<br />
**`Create tasks, Retrieve active tasks, Retrieve task verbose information, Delete remote task`**<br /><br />

**Remark**<br />
- All the Modules Used in this article does not require the Client to be executed with Admin Privs<br />
- Remote Tasks only execute if target its connected to the **'plug'** it does **'not'** run under baterie mode<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Create Remote Task](https://github.com/r00t-3xp10it/meterpeter/wiki/Working-with-Remote-Tasks---Using-Schtasks-Native-Appl#schtasks---create-remote-task)
- [meterpeter - Retrieve Remote Task Verbose Information](https://github.com/r00t-3xp10it/meterpeter/wiki/Working-with-Remote-Tasks---Using-Schtasks-Native-Appl#meterpeter---retrieve-remote-task-verbose-information)
- [meterpeter - Delete Remote Tasks](https://github.com/r00t-3xp10it/meterpeter/wiki/Working-with-Remote-Tasks---Using-Schtasks-Native-Appl#meterpeter---delete-remote-tasks)

---

<br />

### Schtasks - Create Remote Task

1º - Sellect meterpeter **'`AdvInfo`'** Module
![adv](https://user-images.githubusercontent.com/23490060/75204680-6ff91980-5769-11ea-93c0-7b2da7c2bde9.png)

2º - Sellect meterpeter **'`ListTask`'** Module
![adv12](https://user-images.githubusercontent.com/23490060/75204799-cebe9300-5769-11ea-8932-2b0823e0969f.png)

3º - Sellect meterpeter **'`Create`'** Module<br />
![task1](https://user-images.githubusercontent.com/23490060/75597550-f83f2d80-5a8d-11ea-91bf-14c2a695ef1a.png)

**Remark**<br />
- This application (schtasks) allows attackers to execute **'`Binarys|Commands`'** in diferent ways.
  meterpeter will ask attacker to input the **'`TaskName`'** to be created, the execution **'`Interval`'**<br />(in minutes), the Task **'`Max Duration`'** Time (in Hours) and the **'`Binary Absoluct Path`'** or the **'`Command to be executed`'**.<br /><br />

- Executing **'`notepad`'** with **'`2 minutes`'** of Interval and **'`Task Duration`'** of **'`4 Hours`'**.
![task2](https://user-images.githubusercontent.com/23490060/75597891-f24a4c00-5a8f-11ea-830d-7b95d7a39db8.png)
- Retrieving Remote **'`created`'** Task Verbose Information..
![task3](https://user-images.githubusercontent.com/23490060/75597900-fe360e00-5a8f-11ea-8c8f-ec1a275cf5c4.png)

<br />

- Executing **'`powershell command`'** with **'`3 minutes`'** of Interval and **'`Task Duration`'** of **'`1 Hour`'**.
![task4](https://user-images.githubusercontent.com/23490060/75598236-245cad80-5a92-11ea-82d1-2039386878ef.png)
- Retrieving Remote **'`created`'** Task Verbose Information..
![task5](https://user-images.githubusercontent.com/23490060/75598247-34748d00-5a92-11ea-88ee-e619d6b1c29a.png)
![task6](https://user-images.githubusercontent.com/23490060/75598275-7a315580-5a92-11ea-90a0-dd07c6a5b321.png)

<br />


- Executing **'`powershell script`'** with **'`30 minutes`'** of Interval and **'`Task Duration`'** of **'`8 Hours`'**.
![task7](https://user-images.githubusercontent.com/23490060/75598571-861e1700-5a94-11ea-941b-4a017ee4fa90.png)
- Retrieving Remote **'`created`'** Task Verbose Information..
![task8](https://user-images.githubusercontent.com/23490060/75598576-946c3300-5a94-11ea-997c-8f7d696eea9c.png)

<br /><br />

- [Jump to Description](https://github.com/r00t-3xp10it/meterpeter/wiki/Working-with-Remote-Tasks---Using-Schtasks-Native-Appl#description)
---

<br />

### meterpeter - Retrieve Remote Task Verbose Information

1º - Sellect meterpeter **'`AdvInfo`'** Module
![adv](https://user-images.githubusercontent.com/23490060/75204680-6ff91980-5769-11ea-93c0-7b2da7c2bde9.png)

2º - Sellect meterpeter **'`ListTask`'** Module
![adv12](https://user-images.githubusercontent.com/23490060/75204799-cebe9300-5769-11ea-8932-2b0823e0969f.png)

3º - Sellect meterpeter **'`Inform`'** Module<br />
In this Module we can Review the **'`created`'** Task (or any other tasks) verbose information.
![inform](https://user-images.githubusercontent.com/23490060/75204913-278e2b80-576a-11ea-9940-509411fe633a.png)

- [Jump to Description](https://github.com/r00t-3xp10it/meterpeter/wiki/Working-with-Remote-Tasks---Using-Schtasks-Native-Appl#description)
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
![task9](https://user-images.githubusercontent.com/23490060/75598586-a057f500-5a94-11ea-9d08-a642d30b3ad1.png)

- [Jump to Description](https://github.com/r00t-3xp10it/meterpeter/wiki/Working-with-Remote-Tasks---Using-Schtasks-Native-Appl#description)
---