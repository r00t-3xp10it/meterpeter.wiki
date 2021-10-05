<H2>meterpeter v2.10.10 - Manual settings (optional)</H2><br /><br />


### Setting
- Spawn a msgbox to sellect meterpeter working directory?<br /><br />

### Dependencies
- This setting only works under windows distros for now!<br /><br />

### Description
This setting allow users to sellect a diferent meterpeter working directory (attacker side).<br />
By default meterpeter server (attacker side) sellects the directory where it as been executed as server working directory.<br />
Changing this setting to `True` will Spawn a msgbox (`Under Windows Distros`) to sellect another meterpeter working directory.<br /><br />

## Requirements
- Edit meterpeter.ps1 (server) and change the `'$ManualWorkingDir'` value to `'True'`
  - save the changes made before running meterpeter server.
![os](https://user-images.githubusercontent.com/23490060/136012867-18c65001-f983-4d5d-844b-25632e37ec95.png)<br /><br />

---


### Setting
- Convert the client.ps1 script to standalone executable?<br /><br />

### Dependencies
- This setting only works under windows distros for now!<br />
- Remark: Client.exe migth malfunction when converted to PE<br /><br />

### Description
This setting allow users to convert client.ps1 to client.exe standalone executable.<br />
By default meterpeter server (attacker side) builds client.ps1 in powershell language.<br />
Changing this setting to `True` will convert client.ps1 to client.exe standalone executable.<br /><br />

## Requirements
- Edit meterpeter.ps1 (server) and change the `'$BatToExe'` value to `'True'`
  - save the changes made before running meterpeter server.
![os](https://user-images.githubusercontent.com/23490060/136012867-18c65001-f983-4d5d-844b-25632e37ec95.png)<br /><br />