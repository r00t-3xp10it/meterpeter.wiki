<br />

### Description
This Module allows attackers to Remote Manipulate Files|Applications TimeStomp Maces<br />
by changing **`created`** **`accessed`** and **`modified`** time fields in Files|Application Properties tab.<br />
[url] [TimeStomp - Host forensic analysis bypass - Mitre T1099](https://attack.mitre.org/techniques/T1099/)<br /><br />

**Remark:**<br />
- The Module Used in this article does not require the Client to be executed with Admin Privileges<br />
- This technic sometimes **'Fails'** if used more than once againts the same File|Appl under a short time..<br />
- This technic its mostely used to Trick **`forensic`** investigators that relays on TimeStomps<br /><br />

**Article Quick Jump List:**<br />
- [Remote Set Mace - TimeStomp](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---SetMace-%7B-TimeStomp-%7D#remote-set-mace---timestomp)

---

<br />

### Remote Set Mace - TimeStomp

1º - Start **'meterpeter'** to deliver **'Client'** to target
![pythonserver](https://user-images.githubusercontent.com/23490060/74612205-1bb3c100-50fb-11ea-8138-a3c9649a8201.png)

2º - Sellect meterpeter **`PostExploit`** Module
![two](https://user-images.githubusercontent.com/23490060/75202956-c879e800-5764-11ea-9e03-c635d56dc821.png)

3º - Sellect  meterpeter **`SetMace`** Module<br />
This Module will ask attacker to Input **`Remote File Absoluct Path`** and **`Day/Month/year hh:mm:ss`**
![tree](https://user-images.githubusercontent.com/23490060/75203291-adf43e80-5765-11ea-8558-945103362cdd.png)

- [Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---SetMace-%7B-TimeStomp-%7D#description)
---