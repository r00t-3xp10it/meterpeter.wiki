<br />

### Description
This Module allows attackers to Hijack Remote-Host hosts File DNS entrys to be abble to ReDirect target browsing . [url] [Credential pharming - Mitre T1374](https://attack.mitre.org/techniques/T1374/)<br /><br />

**Remark**<br />
- Its **'not'** recomended to use the **'`Spoof`'** Module twice before **'Defaulting'** the hosts file ..<br />
- To run **'`Spoof`'** or **'`Default`'** Modules of this article, its required **'`Client:Administrator`'** Privs<br />
- For this attack to work the **'Domain Name'** to be Redirected must **not be** in the browser cache.<br />
  'Or target browser cache must be clean before this tecnic have any change of success'.<br /><br />

**Article Quick Jump List**<br />
- [Manipulate DNS entrys in hosts File](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---Dnspoof-%7B-Hijacking-DNS-entrys-in-hosts-File-%7D#manipulate-dns-entrys-in-hosts-file)<br />
- [Retrieve remote-host hosts File Information](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---Dnspoof-%7B-Hijacking-DNS-entrys-in-hosts-File-%7D#retrieve-remote-host-hosts-file-information)<br />
- [Revert Remote hosts File to Default Settings](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---Dnspoof-%7B-Hijacking-DNS-entrys-in-hosts-File-%7D#revert-remote-hosts-file-to-default-settings)<br />

---

<br />

### Manipulate DNS entrys in hosts File

1º - Start **'meterpeter'** to deliver **'Client'** to target (Update-KB4524147.zip)
![pythonserver](https://user-images.githubusercontent.com/23490060/74612205-1bb3c100-50fb-11ea-8138-a3c9649a8201.png)

2º - Sellect meterpeter **'`PostExploit`'** Module
![two](https://user-images.githubusercontent.com/23490060/75202956-c879e800-5764-11ea-9e03-c635d56dc821.png)

3º - Sellect meterpeter **'`Dnspoof`'** Module
![dns1](https://user-images.githubusercontent.com/23490060/75305372-cdf73100-583d-11ea-8247-f9e2e9dbd64a.png)

4º - Sellect meterpeter **'`Spoof`'** Module<br />
In this Module attacker needs to Input **'`Ip Addr to Redirect`'** and **'`Domain name to be Redirected`'**..<br />
Now everytime target access **'`www.facebook.com`'** on is default browser, it will be redirected to attacker apache2 in **'`192.168.1.71`'** were we can serve payloads|Phishing WebPages|etc..<br />
![dns2](https://user-images.githubusercontent.com/23490060/75305966-8a052b80-583f-11ea-817f-c3c624412c30.png)

- [Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---Dnspoof-%7B-Hijacking-DNS-entrys-in-hosts-File-%7D#description)

---

<br />


### Retrieve remote Host hosts File Information

1º - Sellect meterpeter **'`PostExploit`'** Module
![two](https://user-images.githubusercontent.com/23490060/75202956-c879e800-5764-11ea-9e03-c635d56dc821.png)

2º - Sellect meterpeter **'`Dnspoof`'** Module
![dns1](https://user-images.githubusercontent.com/23490060/75305372-cdf73100-583d-11ea-8247-f9e2e9dbd64a.png)

3º - Sellect meterpeter - **'`Check`'** Module<br />
In this Module attacker can retrieve remote-host **'`hosts`'** file contents or to check if **'`Spoof`'** Module has successfuly added our dns entry to remote hosts file (Its Not required Client:admin privs to run this module)..
![dns3](https://user-images.githubusercontent.com/23490060/75306433-f6ccf580-5840-11ea-86d0-f7fe1530c626.png)

- [Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---Dnspoof-%7B-Hijacking-DNS-entrys-in-hosts-File-%7D#description)
---

<br />

### Revert Remote hosts File to Default Settings

1º - Sellect meterpeter **'`PostExploit`'** Module
![two](https://user-images.githubusercontent.com/23490060/75202956-c879e800-5764-11ea-9e03-c635d56dc821.png)

2º - Sellect meterpeter **'`Dnspoof`'** Module
![dns1](https://user-images.githubusercontent.com/23490060/75305372-cdf73100-583d-11ea-8247-f9e2e9dbd64a.png)

3º - Sellect meterpeter **'`Default`'** Module<br />
When Using **'`Spoof`'** Module, meterpeter will backup the original **'`hosts`'** file that this function uses.
![dns4](https://user-images.githubusercontent.com/23490060/75306799-fb45de00-5841-11ea-9313-c1f349e61164.png)
- Its **'not'** recomended to use **'`Spoof`'** Module twice before **'Defaulting'** hosts file ..<br /><br />

- [Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/meterpeter---Dnspoof-%7B-Hijacking-DNS-entrys-in-hosts-File-%7D#description)
---