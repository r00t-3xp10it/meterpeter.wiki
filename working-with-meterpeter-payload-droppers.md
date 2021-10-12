<br />

## :octocat: Description
**[`meterpeter C2`](https://github.com/r00t-3xp10it/meterpeter)** auto-creates client (payload) <b><i>dropper(s)</i></b> in three diferent file formats (` BAT | HTA | EXE `), all of the droppers are capable of auto-change-PS-ExecutionPolicy to 'Unrestricted' to be abble to silent run PS1 scripts, all droppers will also spawn a messagebox (dialogbox) or any type of Social Engineering technic to better trick target user into executing our payload.
<br /><br />

## :octocat: Remark<br />
- **`$env:TMP:`** its the client (payload) default Working Directory (remote)<br />

<br />

## :octocat: Article Quick Jump List<br />
- [meterpeter - Manual edit KB5005101.bat for faster execution](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-payload-droppers#manual-edit-update-kb5005101bat-and-delete-the-follow-lines-for-faster-execution)<br />
- [meterpeter - Manual edit KB5005101.hta to supress Social Engineering msgboxs](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-payload-droppers/_edit#manual-edit-updatehta-and-delete-the-follow-lines-to-supress-mgsbos)<br />
- [meterpeter - Manual edit KB5005101.exe to supress Social Engineering msgboxs](https://github.com/r00t-3xp10it/meterpeter/wiki/working-with-meterpeter-payload-droppers#manual-edit-updateps1-to-supress-dropper-msgboxs)<br /><br />

---

|Id|Dropper file name|Format|Detection|Execution|
|---|---|---|---|---|
|1|Update-KB5005101.bat|BAT|Undetected|PS ExecutionPolicy bypass + Social Engineering (**`Get-HotFix`**).<br />Spawns a mimimized cmd prompt for a few seconds while downloading\executing the client in a background process|

#### <b><i>Manual edit [Update-KB5005101.bat](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/Update-KB5005101) and delete the follow lines for faster batch execution:</i><b/><br />
![ggg2](https://user-images.githubusercontent.com/23490060/137038219-7c5e6f70-8502-479e-935e-e4a6bcf4e98a.png)
<br /><br />

---

|Id|Dropper file name|Format|Detection|Execution|
|---|---|---|---|---|
|2|Update-KB5005101.hta|HTA|Undetected|PS ExecutionPolicy bypass + Social Engineering msgbox.<br />downloads\execute the client in a background process|

#### <b><i>Manual edit [Update.hta](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/Update.ps1) and delete the follow lines to supress mgsbox displays:</i><b/><br />
![ggg](https://user-images.githubusercontent.com/23490060/137035402-75cf5149-41ae-43d8-8d75-f571ac2b3b5a.png)<br /><br />

---

|Id|Dropper file name|Format|Detection|Execution|
|---|---|---|---|---|
|3|Update-KB5005101.exe|EXE|[Suspicious](https://github.com/r00t-3xp10it/meterpeter/blob/master/README.md#remark-about-windows-defender)|uac (admin) \ nouac (user) + Social Engineering msgbox.<br />downloads\execute the client in a background process|

#### <b><i>Manual edit [update.ps1](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/update.ps1) to supress dropper msgbox displays:</i><b/><br />
![ggg3](https://user-images.githubusercontent.com/23490060/137038096-23cb7bf4-a533-4c14-9583-0cfd5be3c63c.png)
<br /><br />

---
