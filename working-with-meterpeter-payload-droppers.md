![newbanner](https://user-images.githubusercontent.com/23490060/137229852-217afb85-9862-48ed-8d10-fb0a5b003af9.png)

<br />

## :octocat: Description
**[`meterpeter C2`](https://github.com/r00t-3xp10it/meterpeter)** auto-creates client (payload) <b><i>dropper(s)</i></b> in three diferent file formats (` BAT | HTA | EXE `), all of the droppers are capable of auto-change-PS-ExecutionPolicy to 'Unrestricted' to be abble to silent run PS1 scripts, all droppers will also spawn a messagebox (dialogbox) or any type of Social Engineering technic to better trick target user into executing our payload.
<br /><br />

**Why use dropper(s) insted of using the actual payload file?**<br />
- The dropper does not contain any malicious code that can be easy flagged by AV<br />
- The dropper performs PS execution Policy bypass before download\execute the real payload<br />
- The dropper performs manual UAC elevation (UAC dialogbox) before download\execute the real payload<br />
- The dropper will download\execute our payload in a background process detach from parent process (hidden)<br />
- The dropper can be safe deleted after execution, because our payload its running in a diferent process (orphan)<br />
- Normally people scans payloads on virustotal (or similar websites), this way they are scanning the dropper sourcecode (not malicious) and leave the payload sourcecode alone ;) ..
<br /><br />


## :octocat: Remark<br />
- **`$Env:TMP`** its the client (payload) default Working Directory (remote host)<br />
- **`Update-KB5005101.bat`** & **`Update-KB5005101.exe`** allow droppers to spawn UAC dialog box(s) to run elevated.<br />
- **`LanManServer`** 'running' on target is mandatory requirement <b><i>to trigger</i></b> UAC elevation on **`Update-KB5005101.bat`**<br />

<br />

## :octocat: Article Quick Jump List<br />
- [meterpeter - Manual edit KB5005101.bat for faster execution](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-payload-droppers#octocat-kb5005101bat)<br />
- [meterpeter - Manual edit KB5005101.hta to supress Social Engineering msgboxs](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-payload-droppers#octocat-kb5005101hta)<br />
- [meterpeter - Manual edit KB5005101.exe to supress Social Engineering msgboxs](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-payload-droppers#octocat-kb5005101exe)<br />
- [meterpeter - Manual edit KB5005101.vbs to supress Social Engineering msgboxs](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-payload-droppers#octocat-kb5005101vbs)<br /><br />

---
## :octocat: KB5005101.bat

|Id|Dropper file name|Format|Detection|Execution|
|---|---|---|---|---|
|1|Update-KB5005101.bat|BAT|Undetected|PS ExecutionPolicy bypass + Social Engineering(`Get-HotFix`)<br />Spawns a mimimized cmd prompt for a few seconds while downloading\executing the client in a background process|

#### <b><i>Manual edit [Update-KB5005101.bat](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/Update-KB5005101.bat) and delete the follow lines for faster batch execution:</i><br /><br />
![ggg2](https://user-images.githubusercontent.com/23490060/137038853-92c46560-3359-4290-9d1c-555c6670b090.png)<br />

The service **`LanManServer`** 'running' on target is a mandatory requirement <b><i>to trigger</i></b> UAC elevation on **`Update-KB5005101.bat`**. If sellected UAC elevation on Batch file and the service its stoped, then the dropper will enter in an infinite loop (not good). To prevent that a new function its added to Batch dropper that cheks for LanManServer service state before spawning the UAC dialogbox. If the service its stoped on target machine, then the dropper will be executed under <b><i>'UserLand'</i></b> privileges token.<br />
![poise](https://user-images.githubusercontent.com/23490060/137410148-cb62266a-6245-40e0-a36e-9a59e60e0f87.png)

The 2º line in the batch file makes the cmd prompt to start in 'minimized' state ..
![dropper](https://user-images.githubusercontent.com/23490060/150999241-769a7d9e-839a-4a5a-bf2f-ad84ffce1552.png)

- [Article Quick Jump List](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-payload-droppers#octocat-article-quick-jump-list)<br /><br />

---
## :octocat: KB5005101.hta

|Id|Dropper file name|Format|Detection|Execution|
|---|---|---|---|---|
|2|Update-KB5005101.hta|HTA|Undetected|PS ExecutionPolicy bypass + Social Engineering msgbox.<br />downloads\execute the client in a background process|

#### <b><i>Manual edit [Update.hta](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/Update.hta) and delete the follow lines to supress mgsbox displays:</i><b/><br />
![ggg](https://user-images.githubusercontent.com/23490060/137039041-8cd79488-7211-483a-8e97-7ec46e33d270.png)<br />


#### <b><i>Manual edit [Update.hta](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/Update.hta) and delete the follow line to supress auto-set-powershell-execution-policy-to-unrestricted:</i><b/><br />
![auto-set](https://user-images.githubusercontent.com/23490060/147389111-8d551953-790c-4b3e-9850-f6deddc01fbf.png)

- **Remark:** some meterpeter modules migth malfunction in displaying module <b><i>stdout</i></b> when using HTA droppers ..
- [Article Quick Jump List](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-payload-droppers#octocat-article-quick-jump-list)<br /><br />

---
## :octocat: KB5005101.exe

|Id|Dropper file name|Format|Detection|Execution|
|---|---|---|---|---|
|3|Update-KB5005101.exe|EXE|[Suspicious](https://github.com/r00t-3xp10it/meterpeter/blob/master/README.md#remark-about-windows-defender)|uac (admin) \ nouac (user) + Social Engineering msgbox.<br />downloads\execute the client in a background process|

#### <b><i>Manual edit [update.ps1](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/Update.ps1) and change the next value to supress dropper msgbox displays:</i><b/><br />
![ggg3](https://user-images.githubusercontent.com/23490060/137040465-b88d5d99-482d-402e-8ed1-1cbee63b7758.png)

#### <b><i>Manual edit [update.ps1](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/Update.ps1) and delete the follow cmdline to supress auto-set-powershell-execution-policy-to-unrestricted:</i><b/><br />
![dropperdois](https://user-images.githubusercontent.com/23490060/147389446-adbd718d-37ac-4df1-af7c-fe3fb9b0c621.png)

- [Article Quick Jump List](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-payload-droppers#octocat-article-quick-jump-list)<br /><br />

---
## :octocat: KB5005101.vbs

|Id|Dropper file name|Format|Detection|Execution|
|---|---|---|---|---|
|4|Update-KB5005101.vbs|VBS|Undetected|PS ExecutionPolicy bypass + Social Engineering msgbox +<br />UAC elevation dialogbox + vbscript auto-delete-in-the-end<br />+ downloads\execute the client in a background process|

#### <b><i>Manual edit [Download_Crandle.vbs](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/Download_Crandle.vbs) and delete the follow cmdline to supress dropper msgbox displays:</i><b/><br />
![msgbox](https://user-images.githubusercontent.com/23490060/151597513-7a1b0fc8-c419-414a-9532-a0483656eaaa.png)

#### <b><i>Edit [Download_Crandle.vbs](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/Download_Crandle.vbs) and delete the next cmdline to supress auto-set-powershell-execution-policy-to-unrestricted:</i><b/><br />
![unrestricted](https://user-images.githubusercontent.com/23490060/151597999-f9fd942f-d750-4cda-873a-39359ef0cc26.png)

#### <b><i>Edit [Download_Crandle.vbs](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/Download_Crandle.vbs) and delete the next cmdline to stop Download_Crandle.vbs from auto-delete-it-self:</i><b/><br />
![autodelete](https://user-images.githubusercontent.com/23490060/151598353-168b4265-8ca0-4783-8305-155380410a98.png)<br /><br />

#### <b><i>The sellected function checks if the current process (shell) its running under administrator pivileges...</i><b/>
- If not it spawns an UAC dialogbox to be abble to run in an elevated context (administrator privileges)<br />

![runas](https://user-images.githubusercontent.com/23490060/151640195-f9832bcb-8848-4a5a-9e91-44be3af7816a.png)

##### Final Notes:
- This vbs template will be heavily obfuscated with the help of [vbs_obfuscator.vbs from @DoctorLai](https://github.com/r00t-3xp10it/VBScript_Obfuscator/blob/master/vbs_obfuscator.vbs)

![exec](https://user-images.githubusercontent.com/23490060/151601367-a89736f4-3352-448d-aa0c-dd05d3a5761d.jpg)

- [Article Quick Jump List](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-payload-droppers#octocat-article-quick-jump-list)<br /><br />

---

## :octocat: Easter Egg - Program.cs(EXE) 'FileLess' Payload Dropper

|Id|Dropper file name|Format|Detection|Execution|
|---|---|---|---|---|
|Not Available|User Input|EXE|UnDetected|FileLess exec of client.ps1 in RAM (does not touch disk)|

#### The follow [Program.cs](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/CScrandle_fileless.cs) (not implemented in @Meterpeter yet) can be `Manually` compiled to standalone executable to download\execute our client.ps1 in ram ( FileLess ), for that just change the `'Program.StartInfo.Arguments()'` API to point to our client.ps1, Then download [CsOnTheFly.ps1](https://github.com/r00t-3xp10it/redpill/blob/main/bin/CsOnTheFly.ps1) cmdlet to compile the Program.cs into standalone executable.
![CsOnTheFly2](https://user-images.githubusercontent.com/23490060/150617459-be5b615f-9e60-4c0b-be6f-4e840d2214ab.png)<br />
- [https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/CScrandle_fileless.cs](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/CScrandle_fileless.cs)
- [https://gist.github.com/r00t-3xp10it/434fea2e7247fe8d27ccf44107dcc14d#gistcomment-4036392](https://gist.github.com/r00t-3xp10it/434fea2e7247fe8d27ccf44107dcc14d#gistcomment-4036392)
- [https://docs.microsoft.com/en-us/windows/security/threat-protection/intelligence/fileless-threats](https://docs.microsoft.com/en-us/windows/security/threat-protection/intelligence/fileless-threats?fbclid=IwAR32zlJtX6L_ayiKcjZf7JD5h2EjcYcca-5PDTdgCfFo9_CYgPsZuKVBVWg)

- [Article Quick Jump List](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-payload-droppers#octocat-article-quick-jump-list)<br /><br />

---
