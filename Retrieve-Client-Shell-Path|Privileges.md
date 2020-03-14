<br />

### Description
This Module allows attackers to retrieve Client **'running privileges'**, **'working directory'**<br />and if **'Powershell -version 2 downgrade attack'** its available in remote target machine.. This Module its super usseful because sometimes attacker dosent know if target have executed the dropper with Administrator privileges or if we are running in User-Land, It also shows current Client Working Directory<br /><br />


**Remark**<br />
- All the Modules Used in this article does not require the Client to be executed with Admin Privs<br />
- Powershell Downgrade attack check requires **'`Client:Admin`'** Privileges to be abble to retrieve info<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Retrieve Client Shell Path|Privileges](https://github.com/r00t-3xp10it/meterpeter/wiki/Retrieve-Client-Shell-Path%7CPrivileges#retrieve-client-shell-pathprivileges)

---

<br />

### Retrieve Client Shell Path|Privileges

1º - Sellect meterpeter **'`AdvInfo`'** Module
![adv](https://user-images.githubusercontent.com/23490060/75204680-6ff91980-5769-11ea-93c0-7b2da7c2bde9.png)

2º - Sellect meterpeter **'`ListAdm`'** Module<br />
This Module allows attackers to retrieve Client **'running privileges'**, **'working directory'** and if **'Powershell -version 2 downgrade attack'** its available in remote target machine..

**Administrator Privileges Output (with PSv2 available)**
![adm](https://user-images.githubusercontent.com/23490060/75578256-6a4a4f00-5a5b-11ea-9aa7-c1b3a9674248.png)

**UserLand Privileges Output**
![adm](https://user-images.githubusercontent.com/23490060/75615272-93d9a800-5b39-11ea-91b6-720f1488eba9.png)


- [Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Retrieve-Client-Shell-Path%7CPrivileges#description)
---