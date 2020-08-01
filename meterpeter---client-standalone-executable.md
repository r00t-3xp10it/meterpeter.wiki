<br />

### Description
Project **[`meterpeter C2`](https://github.com/r00t-3xp10it/meterpeter)** comes equipped with **[`PS2EXE`](https://github.com/r00t-3xp10it/meterpeter/tree/master/PS2EXE)** (By: Ingo Karstein|MScholtes) that allows the attacker to '**compile**' the Client.ps1 created by the meterpeter C2 into an executable (.exe). This WIKI explains how to **auto-compile** the Client.ps1 created by meterpeter C2, how to **manually** compile the Client.ps1 (or any other Powershell scripts), how to migrate from binary.exe process to a stable connection (To prevent binary.exe malfunctions), etc ..<br /><br />

### Why 'convert' the Client.ps1 to standalone executable?
From the perspective of pentesting, it is difficult to convince the target user to execute any type of script [ .ps1 | .bat | .py ]<br />
on your machines without looking suspicious, that's the reason why we tend to compile this kind of scripts into standalone executables. **[`PS2EXE`](https://github.com/r00t-3xp10it/meterpeter/tree/master/PS2EXE)** its not perfect .. Because it does not 'really compile' the powershell script, but ratter creates one **`C++`** program that's going to be 'compiled' with the help of **`.NET`** framework, This triggers all kind of issues working remotelly.<br /><br />

**Remark**<br />
- **`$env:TMP`** its the Client Default Working Directory (remote|local)<br />
- **[`PS2EXE`](https://github.com/r00t-3xp10it/meterpeter/tree/master/PS2EXE)** created standalone executable migth trigger malfunctions when working remotelly.<br />
- **[`meterpeter C2`](https://github.com/r00t-3xp10it/meterpeter)** **'Auto-Compile'** function its **'only'** available for Windows flavors (The attacker system)<br />
- Its advice to **[`migrate`](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#meterpeter---migrate-from-clientexe-to-a-stable-connection)** from **`Client.exe`** process as soon as possible, to prevent Client.exe possible malfunctions.<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Manually Compile Client](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#ps2exe---manually-compile-client)<br />
- [meterpeter - The Auto-Compile Function](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#meterpeter---the-auto-compile-function)<br />
- [meterpeter - Migrate to a stable connection](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#meterpeter---migrate-from-clientexe-to-a-stable-connection)<br />
- [meterpeter - Delete remote Task](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#meterpeter---delete-remote-task)<br /><br />

---

### PS2EXE - Manually Compile Client

  - **Description:** This section will explain how to use **`PS2EXE`** (By: Ingo Karstein|MScholtes) to 'convert' the Client.ps1 created by meterpeter C2 (or any other powershell scripts that you wish to test) into an standalone executable (For social engineering).<br /><br />

1º - Use meterpeter C2 to create the **`Client.ps1`** reverse tcp shell.
![1](https://user-images.githubusercontent.com/23490060/88958012-bf52f100-d297-11ea-8f2a-ea8a4dba0d5e.png)<br /><br />

2º - Copy the created Client.ps1 (Update-KB4524147.ps1) into **`PS2EXE`** Directory (Local).
![2](https://user-images.githubusercontent.com/23490060/88957024-28396980-d296-11ea-8bab-529c6ac08b10.png)<br /><br />

3º - Open Powershell terminal in **`PS2EXE`** directory (None Administrator Privileges Required for this operation) .<br />
![3](https://user-images.githubusercontent.com/23490060/88957534-e3620280-d296-11ea-8527-92500a383b77.png)<br /><br />

4º - Use **`ps2exe.ps1`** to compile the Client.ps1 to Client.exe (Set binary icon, set binary description tab, set binary title, etc ..)<br />
```
.\ps2exe.ps1 -inputFile 'Update-KB4524147.ps1' -outputFile 'Update-KB4524147.exe' -iconFile 'meterpeter.ico' -title 'meterpeter binary file' -version '2.10.6' -description 'meterpeter binary file' -product 'meterpeter C2 Client' -company 'Microsoft Corporation' -copyright '©Microsoft Corporation. All Rights Reserved' -noConsole -noVisualStyles -noError
```
![4](https://user-images.githubusercontent.com/23490060/88957901-8dda2580-d297-11ea-8a61-ee7f941a3bad.png)<br /><br />

5º - Now this standalone executable can be **`manually`** deliver to target host.<br />
![two](https://user-images.githubusercontent.com/23490060/88995498-bc312280-d2e2-11ea-8517-1fef0715f1b0.png)<br /><br />

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#description)**<br />

---

<br />

### meterpeter - The Auto-Compile function

  - **Description:** meterpreter users can use this function to **'automatically'** compile the client created by meterpeter C2 into a standalone executable (**.exe**), meterpeter will create **`Client.ps1`** and **`Client.exe`**, Them 'Converts' the Client.ps1 into an **standalone executable**, and finally uses winrar application to **`ZIP`** the binary.exe, and port it to attacker **webroot** directory.<br />

  - **Remark:** The **'Auto-Compile'** function its **'only'** available for Windows flavors (The attacker system)
  - **Remark:** This function will delete the **`dropper.bat`** and the correspondent **`zip`** archive from attacker **webroot**, replacing it by the generated standalone executable ziped. (This function will **skip** dropper function to bypass the PS ExecutionPolicy).<br />
**Byapss Used by dropper.bat** `cmd /R echo A|powershell Set-ExecutionPolicy UnRestricted -Scope Currentuser`(UserLand)<br /><br />

1º - edit **`meterpeter.ps1`** and change the next value to **`$True`**. (Dont forget to **save** the script after)
![one](https://user-images.githubusercontent.com/23490060/88992917-72ddd480-d2dc-11ea-8db2-96d2ccdf6ccb.png)<br /><br />

2º - execute **`meterpeter.ps1`** to create both files (Client.ps1 and Client.exe)
![3](https://user-images.githubusercontent.com/23490060/88975948-15815d80-d2b3-11ea-86f5-6c579c39ec5e.png)<br /><br />

3º - meterpeter **'Auto-Compile'** function will **`zip`** the standalone executable and place it on **`webroot`** directory for you.<br />
![att](https://user-images.githubusercontent.com/23490060/89054769-47e19800-d351-11ea-8298-d3545f490e89.png)<br /><br />

4º - Deliver Update-KB4524147.zip => `http://192.168.1.72:8083/Update-KB4524147.zip` <= (The Update-KB4524147.exe Ziped)<br />
![att2](https://user-images.githubusercontent.com/23490060/89055564-7c098880-d352-11ea-9db0-fbd3271f5ef4.png)<br /><br />

5º - UnZip/Execute Update-KB4524147.exe (**`remote`**) to recive the connection back on meterpeter C2 server.<br />
![7](https://user-images.githubusercontent.com/23490060/88976928-da802980-d2b4-11ea-98db-26a6b61e17f5.png)<br /><br />

- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#description)**<br />

---

<br />

### meterpeter - Migrate from Client.exe to a stable connection<br />

  - **Description:** As explained at the **[`beginning`](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#description)** of this wiki the executable created by **`PS2EXE`** is prone to malfunctions. To prevent this kind of issues this section explains how to **'migrate'** from Client.exe process to a more stable connection.<br /><br />
  - **Remark:** The next screenshot shows some of the things that can go wrong using the 'converted' standalone executable. "One of his default behaviors its to replace all **`echo`** calls by **`msgBox's`**" (not good under attacker perspective).<br /> 
![binerror](https://user-images.githubusercontent.com/23490060/89090010-2657cf00-d398-11ea-9a68-f562d3b43df8.png)<br /><br />
  - **Remark:** **[`Schtasks.exe`](https://docs.microsoft.com/en-us/windows/win32/taskschd/schtasks)** in some systems its configurated to **NOT** run tasks under battery Mode.<br />
![err](https://user-images.githubusercontent.com/23490060/88999706-3070c380-d2ed-11ea-88af-2567ef85967d.png)<br /><br /><br />

1º - Use **`:meterpeter> upload`** to upload the Client.ps1 to remote **`$env:TMP`** directory.<br />
![1](https://user-images.githubusercontent.com/23490060/89056063-54ff8680-d353-11ea-9899-2bfedaf03ea4.png)<br /><br />

2º - Use **`:meterpeter:Adv:Task> create`** to create a task to exec our Client.ps1<br />
**Syntax:** `powershell -exec bypass -w 1 -file C:\Users\pedro\AppData\Local\Temp\Update-KB4524147.ps1`<br />
![2](https://user-images.githubusercontent.com/23490060/89056372-d3f4bf00-d353-11ea-8241-36d20e24cc15.png)<br /><br />

3º - **`:meterpeter> exit`** <= Exit meterpeter C2 and put it on Listenner Mode again. (use the same **`IP|Port|Obfuscation`**)<br />
![done](https://user-images.githubusercontent.com/23490060/89058164-c0972300-d356-11ea-91be-5b2c037fc54d.png)<br /><br />

4º - After **'One minute'** of waiting ... we get the Client.ps1 connection back (stable connection - none malfuctions).<br />
![7](https://user-images.githubusercontent.com/23490060/88976928-da802980-d2b4-11ea-98db-26a6b61e17f5.png)<br /><br />


- **More Information about working with tasks [HERE](https://github.com/r00t-3xp10it/meterpeter/wiki/Working-with-Remote-Tasks---Using-Schtasks-Native-Appl)**<br />
- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#description)**<br />

---


<br />

### meterpeter - Delete remote Task<br />

  - **Description:** This section explain how to delete the task used to **[`migrate`](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#meterpeter---migrate-from-clientexe-to-a-stable-connection)** to a stable connection.<br /><br />

1º - Use **`:meterpeter:Adv:Task> check`** to check Task Name.<br />
![rel1](https://user-images.githubusercontent.com/23490060/89077193-88eda280-d379-11ea-9a2b-59dbda5e1c42.png)<br /><br />

2º - Use **`:meterpeter:Adv:Task> inform`** to retrieve remote task **detailed** information.<br />
![edr](https://user-images.githubusercontent.com/23490060/89089724-9402fb80-d396-11ea-8ef5-d103ea4ed4b1.png)

3º - Use **`:meterpeter:Adv:Task> delete`** to delete the remote Task by is **display name**.<br />
![rel2](https://user-images.githubusercontent.com/23490060/89077208-93a83780-d379-11ea-8f8d-1b92870ee0eb.png)<br /><br />

- **More Information about working with tasks [HERE](https://github.com/r00t-3xp10it/meterpeter/wiki/Working-with-Remote-Tasks---Using-Schtasks-Native-Appl)**<br />
- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#description)**<br />

---
