<br />

### Description
Project **[`meterpeter C2`](https://github.com/r00t-3xp10it/meterpeter)** comes equipped with **[`PS2EXE`](https://github.com/r00t-3xp10it/meterpeter/tree/master/PS2EXE)** (By: Ingo Karstein|MScholtes) that allows the attacker to '**compile**' the Client.ps1 created by the meterpeter C2 into an executable (.exe). But it will **not** try for any means to 'deliver' it. That task must be manually performed by the attacker. This WIKI also explains how to **auto-compile** the Client created by meterpeter C2 into one standalone executable, how to **manually** compile the Client.ps1, how to migrate from binary.exe process to a stable connection, etc ..<br /><br />


### Why 'convert' the Client.ps1 to standalone executable?
From the perspective of pentesting, it is difficult to convince the target user to execute any type of script [ .ps1 | .bat | .py ]<br />
on your machines without looking suspicious, that's the reason why we tend to compile this kind of scripts to standalone executables. **[`PS2EXE`](https://github.com/r00t-3xp10it/meterpeter/tree/master/PS2EXE)** its not perfect .. Because it does not 'really compile' the powershell script, but ratter creates one **`C++`** program that's going to be 'compiled' with the help of **`.NET`** framework, Thats triggers all kind of issues working remotelly. 

<br /><br />

**Remark**<br />
- **[`meterpeter C2`](https://github.com/r00t-3xp10it/meterpeter)** **auto-compile** function only works on Windows flavors.<br />
- **[`PS2EXE`](https://github.com/r00t-3xp10it/meterpeter/tree/master/PS2EXE)** created standalone executable triggers issues working remotelly
<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Manually Compile Client](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#ps2exe---manually-compile-client)<br />
- [meterpeter - Auto-Compile Function](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#meterpeter---auto-compile-function)<br />
- [meterpeter - Migrate to a stable connection](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#meterpeter---migrate-from-clientexe-to-a-stable-connection)<br /><br />

---

### PS2EXE - Manually Compile Client

- 1º - Use meterpeter C2 to create the **Client.ps1** reverse shell
![1](https://user-images.githubusercontent.com/23490060/88956470-510d2f00-d295-11ea-980c-d1a9d04328cb.png)

- 2º - 

---

<br />

### meterpeter - Auto-Compile function

---

<br />

### meterpeter - Migrate from Client.exe to a stable connection

---