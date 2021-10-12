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
- [meterpeter - Manual edit KB5005101.exe to supress Social Engineering msgboxs](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---client-standalone-executable#meterpeter---migrate-from-clientexe-to-a-stable-connection)<br /><br />

---

|Id|Dropper file name|Format|Detection|Execution|
|---|---|---|---|---|
|1|Update-KB5005101.bat|BAT|Undetected|PS ExecutionPolicy bypass + Social Engineering command.<br />Spawns a mimimized cmd prompt for a few seconds while downloading\executing the client in a background process|

<br />

#### <b><i>Manual edit [Update-KB5005101.bat](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/Update-KB5005101) and delete the follow lines for faster execution:</i><b/><br />

- 1 - The line 3 displays terminal windows **TITLE** and security updates installed **(Get-Hotfix)**
  - Get-hotfix will take aprox 2-3 seconds to present the security updates list 
```
,Col%ls%or 0E && (,(@tIt%&1%lE ^Cumu%_UUID_%l^ati%#1%v^e Sec%#1%u^ri%_i_%ty Up^dat%'%e KB%Buffer_%4524147 && @Pow%#1%E^rsH^el%Socket():%l Ge^t-Hot%vibes%Fi^x),)
```
- 2 - The Line 4 sets powershell execution policy to **UnRestricted**
  - Setting target powershell execution policy will take aprox 1-2 seconds to execute  
```
@cm%Buff#1%d ^/R Ec^h%i0%O A|Pow^er%_GUID_%sh^elL Set-Exec^UtI%'B%onPo^lI%send(i)%cY Unr%db%e^stric^t%OFF%ed -Sc%_i0%o^pe Cur%_%r^ent%LANG%Us^er
```
<H4>REMARK: "If those 2 lines are deleted, then the bat execution will be faster"..</H4><br />

---

|Id|Dropper file name|Format|Detection|Execution|
|---|---|---|---|---|
|2|Update-KB5005101.hta|HTA|Undetected|PS ExecutionPolicy bypass + Social Engineering msgbox.<br />downloads\execute the client in a background process|

<br />

#### <b><i>Manual edit [Update.hta](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/Update.ps1) and delete the follow lines to supress mgsbos:</i><b/><br />
![ggg](https://user-images.githubusercontent.com/23490060/137035402-75cf5149-41ae-43d8-8d75-f571ac2b3b5a.png)

---

|Id|Dropper file name|Format|Detection|Execution|
|---|---|---|---|---|
|3|Update-KB5005101.ps1|EXE|Undetected|PS ExecutionPolicy bypass + Social Engineering msgbox.<br />downloads\execute the client in a background process|

<br />

#### <b><i>Manual edit [update.ps1](https://github.com/r00t-3xp10it/meterpeter/blob/master/mimiRatz/update.ps1) to supress dropper msgboxs:</i><b/><br />
![rot13](https://user-images.githubusercontent.com/23490060/136720890-102177e0-a02d-492d-be60-08bf6aadac0e.png)

---
