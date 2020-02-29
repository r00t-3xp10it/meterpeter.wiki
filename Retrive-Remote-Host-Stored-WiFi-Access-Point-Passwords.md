<br />

### Description
This Module allows attackers to Retrieve Remote-Host **'`SSID`'** remote entrys List and retrieves Stored<br />Wifi (SSID) Passwords in clear text. (This Module will **not** Crack passwords, it will **Dump** them).<br />[url] [How To Reveal your saved wifi passwords](https://lifehacker.com/how-to-reveal-your-saved-wifi-passwords-in-windows-or-m-1838220756)<br /><br />


**Remark**<br />
- This Module will **Only** retrieve passwords allready stored in target machine database.<br />
- All the Modules Used in this article does not require the Client to be executed with Admin Privs<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Retrieve remote Wifi Profile Information](https://github.com/r00t-3xp10it/meterpeter/wiki/Retrive-Remote-Host-Stored-WiFi-Access-Point-Passwords#retrieve-remote-wifi-profile-information)
- [meterpeter - Retrive Remote Host Stored WiFi Acess Point Passwords](https://github.com/r00t-3xp10it/meterpeter/wiki/Retrive-Remote-Host-Stored-WiFi-Access-Point-Passwords#retrive-remote-host-stored-wifi-access-point-passwords)

---

<br />

### Retrieve remote Wifi Profile Information


1º - Sellect meterpeter **'`AdvInfo`'** Module
![adv](https://user-images.githubusercontent.com/23490060/75204680-6ff91980-5769-11ea-93c0-7b2da7c2bde9.png)

2º - Sellect meterpeter **'`ListWifi`'** Module
![WIFI1](https://user-images.githubusercontent.com/23490060/75573884-aa0e3800-5a55-11ea-80d7-4f02b0d0f7b3.png)

3º - Sellect meterpeter **'`ListProf`'** Module<br />
This Module Retrieves Remote-Host wifi **'`profile`'** information.
![wifi4](https://user-images.githubusercontent.com/23490060/75576627-3de10380-5a58-11ea-8b6e-b909cb4bf944.png)

- [Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Retrive-Remote-Host-Stored-WiFi-Access-Point-Passwords#description)
---



<br />

### Retrive Remote Host Stored WiFi Access Point Passwords

1º - Sellect meterpeter **'`AdvInfo`'** Module
![adv](https://user-images.githubusercontent.com/23490060/75204680-6ff91980-5769-11ea-93c0-7b2da7c2bde9.png)

2º - Sellect meterpeter **'`ListWifi`'** Module
![WIFI1](https://user-images.githubusercontent.com/23490060/75573884-aa0e3800-5a55-11ea-80d7-4f02b0d0f7b3.png)

3º - Sellect meterpeter **'`ListSSID`'** Module<br />
This Module allows attackers to List all stored **'`SSID Profiles`'**.
![wifi2](https://user-images.githubusercontent.com/23490060/75574416-2739ad00-5a56-11ea-9404-ca3c5f002eb6.png)

4º - Sellect meterpeter **'`AdvInfo`'** -> **'`ListWifi`'** -> **'`SSIDPass`'** Module<br />
This Module allows attackers to Retrieve the **'`Sellected SSID'`** profile access point password.
![wifi3](https://user-images.githubusercontent.com/23490060/75574850-eee69e80-5a56-11ea-9e7d-85a4ce8079b5.png)

- [Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Retrive-Remote-Host-Stored-WiFi-Access-Point-Passwords#description)
---