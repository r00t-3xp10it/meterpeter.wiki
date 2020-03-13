<br />

### Description
This Module allows attackers to Elevate **'Client'** Privileges from **'UserLand'** to **'NT AUTHORITY/SYSTEM'**.<br />**[url] [UAC Bypass in Windows 10 Store Binary](https://0x1.gitlab.io/exploit/UAC-Bypass-in-Windows-10-Store-Binary/)**<br /><br />

**'CommandCam'** is a simple and easy to use command line webcam image grabber for Windows. It captures a single image from a webcam and stores it in a bitmap file (bmp). CommandCam uses Microsoft’s DirectShow API to access webcams, so it should work with most USB cameras. CommandCam.exe (meterpeter) have been modified **[(digital signed)](https://user-images.githubusercontent.com/23490060/76265926-bf594280-625d-11ea-804b-b49bae2414f4.png)** to evade signature detection.<br /><br />


**Remark**<br />
- ALL the Modules Used in this article does not require the Client to be executed with Admin Privs<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - Elevate Client Privileges](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-WebCam-(CommandCam.exe)#list-all-remote-host-webcams-devices-available)
- [meterpeter - Delete Old Priv Escal Configurations](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-WebCam-(CommandCam.exe)#use-target-webcam-to-take-a-screenshot
)

---

<br />

### Elevate Client Privileges

1º - Sellect meterpeter **'`PostExploit`'** Module
![1](https://user-images.githubusercontent.com/23490060/76253234-38e33780-6242-11ea-930c-590c5bf86487.png)