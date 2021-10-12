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